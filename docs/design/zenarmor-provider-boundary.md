# Zenarmor Provider Boundary

## Decision

Zenarmor management is split across two Terraform provider responsibilities.

The existing `opnsense` provider owns configuration that belongs to the OPNsense appliance and can be performed through the OPNsense API or OPNsense package/service subsystem:

1. Suricata IDS/IPS configuration and lifecycle.
2. Zenarmor plugin/package deployment.
3. Zenarmor plugin enablement and local service lifecycle where OPNsense exposes supported automation surfaces.

A separate future Zenarmor Terraform provider owns Zenarmor's Layer 7 policy API. The OPNsense provider must not embed Zenarmor policy CRUD behind an optional second client.

This boundary is intentional. OPNsense and Zenarmor expose separate APIs, authentication models, lifecycles, and product ownership. Keeping them as separate providers prevents one provider from becoming responsible for unrelated authentication planes and makes each provider independently testable.

---

# 1. Existing OPNsense provider scope

## 1.1 Suricata

Implement the Suricata resources specified by `ngfw-api-contracts.md`:

- `opnsense_ids_settings`
- `opnsense_ids_policy`
- `opnsense_ids_policy_rule`
- `opnsense_ids_ruleset`
- `opnsense_ids_user_rule`

These resources are first-class OPNsense resources and should use the existing OPNsense API client and service-package architecture under `internal/service/ids`.

## 1.2 Zenarmor deployment and enablement

The OPNsense provider should manage only the appliance-local lifecycle necessary to make Zenarmor available.

Target user contract:

```hcl
resource "opnsense_plugin" "zenarmor" {
  name    = "os-sensei"
  enabled = true
}
```

If the provider already has or introduces a generic plugin/package resource, Zenarmor should use that generic capability rather than a product-specific installation resource.

If OPNsense exposes Zenarmor service enablement separately from package installation, model it using the narrowest native abstraction possible. For example:

```hcl
resource "opnsense_plugin" "zenarmor" {
  name = "os-sensei"
}

resource "opnsense_service" "zenarmor" {
  name    = "sensei"
  enabled = true

  depends_on = [opnsense_plugin.zenarmor]
}
```

The exact package and service identifiers MUST be verified against a current OPNsense installation and supported OPNsense API/package endpoints before implementation. Do not hard-code speculative identifiers solely from historical Zenarmor naming.

### Lifecycle requirements

The OPNsense provider must be able to prove the following behaviour without GUI interaction:

1. Starting from an appliance without Zenarmor installed, Terraform can request installation using an API/automation surface exposed by OPNsense.
2. A successful apply results in the Zenarmor package/plugin being present.
3. Where enablement/startup is a separate operation, Terraform can enable/start it without UI interaction.
4. Refresh reports actual installation and enablement state.
5. A second plan after apply is empty.
6. Out-of-band package/service disablement is detected as drift.
7. Apply restores the declared state.
8. Destroy/uninstall semantics are explicit and safe.

If current OPNsense does not expose supported package installation or service enablement endpoints for a required step, that gap must be documented as a blocker rather than worked around through browser automation.

---

# 2. Separate Zenarmor provider scope

A future provider should be published independently, conceptually as:

```hcl
terraform {
  required_providers {
    opnsense = {
      source = "browningluke/opnsense"
    }

    zenarmor = {
      source = "<publisher>/zenarmor"
    }
  }
}
```

The Zenarmor provider connects directly to the supported Zenarmor REST API and owns Layer 7 policy configuration.

Example provider contract:

```hcl
provider "zenarmor" {
  uri     = var.zenarmor_uri
  api_key = var.zenarmor_api_key
}
```

Credential acquisition/storage is outside the stateful Zenarmor policy resource contract. The provider must support sourcing credentials from environment variables so Vault-backed CI/CD can inject them without writing secrets into Terraform configuration.

Recommended environment variables:

- `ZENARMOR_URI`
- `ZENARMOR_API_KEY`
- any additional identity field proven mandatory by the supported API
- `ZENARMOR_ALLOW_INSECURE` only for development/test appliances if necessary

---

# 3. Zenarmor Layer 7 resource model

The first implementation should model the remote API according to actual ownership boundaries rather than forcing aesthetically convenient Terraform resources onto a whole-document API.

The documented Zenarmor API exposes a whole-policy mutation endpoint. Therefore the initial authoritative resource should be:

- `zenarmor_policy`

Web control, application control, TLS control, direction and assignments should initially be nested attributes of that policy unless Zenarmor exposes independently CRUD-able objects with stable identifiers.

Example:

```hcl
resource "zenarmor_policy" "automation_vlan" {
  name    = "Automation VLAN"
  enabled = true

  assignment = {
    interfaces = ["vtnet1"]
    networks   = ["10.21.0.0/24"]
  }

  direction = {
    inbound  = false
    outbound = true
  }

  application_control = {
    enabled = true
    controls = [
      10013,
    ]
  }

  web_control = {
    enabled       = true
    category_mode = "permissive"
    controls      = [103]
  }

  tls_control = {
    enabled = false
  }
}
```

Additional independently managed resources may be introduced later only where the Zenarmor API proves independent identity and CRUD lifecycle. Separate Terraform resources must not all call `setwholepolicy` and overwrite one another's fields.

---

# 4. End-to-end desired workflow

The intended operational workflow is:

```text
OPNsense API credentials
        |
        v
terraform-provider-opnsense
        |
        +-- configure Suricata
        |
        +-- install Zenarmor plugin
        |
        +-- enable/start Zenarmor locally
        |
        v
Zenarmor REST API reachable
        |
        v
Zenarmor API credential supplied from secret store
        |
        v
terraform-provider-zenarmor
        |
        +-- L7 application controls
        +-- web/domain/category controls
        +-- TLS controls
        +-- policy assignments
        +-- exclusions / security controls supported by API
```

There must be no browser/UI automation in this workflow.

A manual bootstrap requirement for obtaining a Zenarmor API credential may exist because of Zenarmor product/API licensing or Zenconsole registration. That is a Zenarmor API bootstrap concern, not a reason to couple Zenarmor policy management into the OPNsense provider. The future Zenarmor provider documentation must state any such prerequisite explicitly.

---

# 5. Deterministic testing contract: OPNsense side

Zenarmor installation/enablement tests in the OPNsense provider must be behavioural contracts, not API smoke tests.

## Protocol-level tests

Use a deterministic fake OPNsense HTTP server to assert:

- exact method and endpoint;
- exact authentication behaviour;
- request body/query parameters;
- successful, validation-error and server-error responses;
- expected package/service state flattening;
- absence handling;
- retry behaviour only where the provider intentionally implements retries.

No external package mirrors are allowed in ordinary protocol unit tests.

## Live appliance acceptance contract

Run against a disposable OPNsense VM/image with a fixed supported version.

For Zenarmor deployment:

```text
PRECONDITION
Zenarmor not installed

APPLY
Declare plugin/package installed + enabled

ASSERT
Package is actually installed on appliance
Service/process is actually available/running where applicable
Terraform refresh matches remote state
terraform plan => zero changes

DRIFT
Disable service or remove/disable managed state out-of-band

PLAN
Terraform detects exact drift

APPLY
Terraform restores declared state

PLAN
zero changes
```

Destroy tests must verify the declared destroy contract. If uninstalling Zenarmor is destructive or unsupported, the resource must define safer semantics rather than pretending deletion succeeded.

---

# 6. Deterministic testing contract: future Zenarmor provider

The independent Zenarmor provider must use the same testing philosophy.

## Golden/API contract tests

For every resource and data source:

- fixed request fixture;
- exact canonical JSON request comparison;
- fixed API response fixture;
- deterministic flatten/expand golden tests;
- unknown/null/default handling;
- API validation error mapping;
- missing-policy handling;
- import parsing;
- preservation of stable remote IDs.

## Stateful behavioural tests

Every mutable resource must satisfy:

```text
Create
 -> Read
 -> Refresh
 -> zero plan
 -> Update
 -> same identity
 -> Read
 -> zero plan
 -> mutate remote state out-of-band
 -> plan detects drift
 -> apply remediates drift
 -> zero plan
 -> destroy
 -> remote object is absent or returned to documented unmanaged state
```

## Layer 7 enforcement tests

Configuration persistence alone is insufficient for NGFW features.

Where a policy declares that a deterministic local HTTP/TLS destination or application should be denied:

1. Generate traffic that is permitted before the policy change.
2. Apply the Terraform policy.
3. Generate the same traffic again.
4. Assert the configured control changes the observable network outcome as documented.
5. Remove/change the policy.
6. Assert connectivity returns to the expected state.

Tests MUST use locally controlled deterministic endpoints and fixtures. Public websites, external classification APIs, changing category databases, or SaaS dependencies must not be required for the normal acceptance suite.

External classification/update integration may have a separate explicitly gated test suite.

---

# 7. Implementation order

Implement in this order:

1. OPNsense Suricata API client support and resources.
2. Deterministic Suricata schema/protocol tests.
3. Live Suricata acceptance and enforcement tests.
4. Verify current OPNsense package/plugin and service APIs for Zenarmor installation and enablement.
5. Add generic OPNsense plugin/package/service capability where required rather than product-specific hacks.
6. Add deterministic installation/enablement tests for Zenarmor.
7. Upstream/contribute the OPNsense provider changes.
8. Create the independent Zenarmor provider repository.
9. Implement Zenarmor API client and `zenarmor_policy` whole-policy CRUD.
10. Add deterministic Zenarmor behavioural and L7 enforcement tests.

The OPNsense provider contribution is complete when a user can declaratively configure Suricata and deploy/enable Zenarmor on an appliance without interacting with the OPNsense GUI. Layer 7 Zenarmor policy management belongs to the separate provider.