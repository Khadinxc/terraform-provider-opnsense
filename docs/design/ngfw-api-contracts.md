# NGFW Terraform Resource API Contracts

## Purpose

This document defines the implementation contract for extending the OPNsense Terraform provider with Suricata IDS/IPS and Zenarmor NGFW resources. It is intended to be sufficiently explicit for implementation by Codex or another contributor without re-discovering the upstream API surface.

The provider must preserve the repository's existing architecture: service-specific packages under `internal/service`, Terraform Plugin Framework resources, schema/model conversion helpers, the existing OPNsense API client path, acceptance tests, and import support where a stable remote identifier exists.

## Source of truth and verification levels

### Verified: OPNsense IDS/Suricata

Primary sources:

- OPNsense API reference: `https://docs.opnsense.org/development/api/core/ids.html`
- OPNsense IDS model: `src/opnsense/mvc/app/models/OPNsense/IDS/IDS.xml`
- OPNsense IDS API controller: `src/opnsense/mvc/app/controllers/OPNsense/IDS/Api/SettingsController.php`
- OPNsense IPS documentation: `https://docs.opnsense.org/manual/ips.html`

These are first-party sources. The request/response field contract below is derived from the current OPNsense IDS model version `1.1.2` and controller behaviour.

### Verified: Zenarmor policy API

Primary source:

- Zenarmor REST API documentation: `https://www.zenarmor.com/docs/developers/zenarmor-restful-api`

Zenarmor exposes a separate API plane from OPNsense. It commonly listens on `https://<node>:8090`, uses a Zenarmor API key, and requires the node to be registered with Zenconsole with API access enabled.

The public API exposes policy objects as whole records. It does **not** document independent CRUD endpoints for web-control, application-control, or TLS-control subobjects. Those controls are fields on the policy object and should therefore initially be modelled as nested policy configuration rather than separate Terraform resources.

---

# 1. Provider architecture impact

## 1.1 Existing provider pattern

The repository currently:

- registers service packages from `internal/provider/provider.go`;
- keeps each service under `internal/service/<service>`;
- implements Terraform Plugin Framework Create/Read/Update/Delete and import methods per resource;
- uses `github.com/browningluke/opnsense-go/pkg/api` and `opnsense.NewClient(apiClient)` for OPNsense calls;
- has acceptance-test helpers under `internal/acctest` using `OPNSENSE_URI`, `OPNSENSE_API_KEY`, and `OPNSENSE_API_SECRET`.

New Suricata support should follow this pattern under `internal/service/ids`.

## 1.2 Zenarmor requires a second client

Zenarmor authentication is not the OPNsense API key/secret pair. Add optional provider configuration:

```hcl
provider "opnsense" {
  uri        = "https://opnsense.example"
  api_key    = var.opnsense_api_key
  api_secret = var.opnsense_api_secret

  zenarmor = {
    uri     = "https://opnsense.example:8090"
    api_key = var.zenarmor_api_key
    user    = "terraform"
  }
}
```

Recommended environment equivalents:

- `ZENARMOR_URI`
- `ZENARMOR_API_KEY`
- `ZENARMOR_USER`
- optionally reuse `OPNSENSE_ALLOW_INSECURE` only if explicitly documented as affecting both clients, otherwise add `ZENARMOR_ALLOW_INSECURE`.

Do not require Zenarmor configuration for users who only manage native OPNsense resources.

---

# 2. OPNsense Suricata resources

OPNsense API URL format:

```text
https://<host>/api/<module>/<controller>/<command>/[parameters]
```

Authentication: HTTP Basic using the OPNsense API key as username and API secret as password.

POST request and response bodies are JSON.

## 2.1 `opnsense_ids_settings`

### Purpose

Manage the singleton IDS/IPS `general` configuration.

### API

| Operation | Method | Endpoint | Notes |
|---|---|---|---|
| Read | GET | `/api/ids/settings/get` | Returns model nodes including `general`. |
| Create | N/A | singleton | Terraform Create is implemented as Set. |
| Update | POST | `/api/ids/settings/set` | Writes general model settings. |
| Delete | semantic reset | `/api/ids/settings/set` | Singleton cannot be deleted remotely; Delete should restore documented defaults or disable management depending on project convention. |
| Apply | POST | `/api/ids/service/reconfigure` | Required after mutations that should become active. |
| Service status | GET | `/api/ids/service/status` | Behavioural verification only. |

### Request envelope

The controller is bound to model name `ids`; model settings use `general`. Expected request shape:

```json
{
  "general": {
    "enabled": "1",
    "mode": "netmap",
    "interfaces": "wan",
    "homenet": "192.168.0.0/16,10.0.0.0/8,172.16.0.0/12"
  }
}
```

Exact serialisation must be confirmed against the generic mutable-model controller used by the existing client. The Terraform implementation must convert booleans and collections deterministically into the form expected by OPNsense.

### Fields from `IDS.xml`

Required/defaulted fields:

- `enabled`: boolean, default `false`.
- `mode`: enum `pcap`, `netmap`, `divert`; default `pcap`.
- `divert_listeners`: integer 1..256; default `1`.
- `promisc`: boolean, default `false`.
- `interfaces`: multi interface relation; default `wan`.
- `homenet`: list/network field; default `192.168.0.0/16,10.0.0.0/8,172.16.0.0/12`.
- `defaultPacketSize`: integer 82..65535, optional.
- `UpdateCron`: relation to IDS-origin cron job, optional.
- `AlertLogrotate`: enum `W0D23` (weekly), `D0` (daily); default weekly.
- `AlertSaveLogs`: integer 1..1000; default `4`.
- `MPMAlgo`: enum blank/default, `ac`, `ac-ks`, `hs`.
- `detect.Profile`: enum blank/default, `low`, `medium`, `high`, `custom`.
- `detect.toclient_groups`: integer 0..65535.
- `detect.toserver_groups`: integer 0..65535.
- `syslog`: boolean, default false.
- `syslog_eve`: boolean, default false.
- `LogPayload`: boolean, default false.
- `verbosity`: blank/default or `v`, `vv`, `vvv`, `vvvv`.
- `eveLog.http.enable`: boolean.
- `eveLog.http.extended`: boolean.
- `eveLog.http.dumpAllHeaders`: optional enum `request`, `response`, `both`.
- `eveLog.tls.enable`: boolean.
- `eveLog.tls.extended`: boolean.
- `eveLog.tls.sessionResumption`: boolean.
- `eveLog.tls.custom`: multi enum: `subject`, `issuer`, `session_resumed`, `serial`, `fingerprint`, `sni`, `version`, `not_before`, `not_after`, `certificate`, `chain`, `ja3`, `ja3s`, `ja4`.

### Terraform lifecycle contract

- Create/Update must call `set`, check `result == saved` or equivalent success, then call `service/reconfigure`.
- Read must flatten the current remote general settings into state.
- Delete must not issue a destructive operation against the IDS model. Preferred contract: set `enabled=false` and leave other unmanaged remote values untouched where possible.
- Re-apply with no config changes must produce an empty Terraform plan.
- Import should use a fixed singleton ID, recommended `ids-settings`.

---

## 2.2 `opnsense_ids_policy`

### Purpose

Manage policy records used to change effective rule behaviour based on rule action, ruleset and rule metadata.

OPNsense evaluates overlapping policies by priority; lower priority number wins first.

### API

| Operation | Method | Endpoint |
|---|---|---|
| Create | POST | `/api/ids/settings/add_policy` |
| Read | GET | `/api/ids/settings/get_policy/<uuid>` |
| Search | GET/POST | `/api/ids/settings/search_policy` |
| Update | POST | `/api/ids/settings/set_policy/<uuid>` |
| Delete | POST | `/api/ids/settings/del_policy/<uuid>` |
| Toggle | POST | `/api/ids/settings/toggle_policy/<uuid>/<enabled?>` |
| Apply | POST | `/api/ids/service/reconfigure` or `/api/ids/service/reload_rules` as required by actual controller/UI behaviour |

### Request object

Expected model object is `policy`:

```json
{
  "policy": {
    "enabled": "1",
    "prio": "0",
    "action": "alert",
    "rulesets": "emerging-user_agents.rules",
    "content": "deployment/perimeter",
    "new_action": "drop",
    "description": "Drop selected perimeter alerts"
  }
}
```

Multi-value fields should use the representation emitted/accepted by the OPNsense generic model API. Do not guess delimiter rules in the provider; encode/decode using the upstream client/model conventions and verify with acceptance fixtures.

### Fields

- `enabled`: boolean, required, default true.
- `priority`: maps to `prio`, integer, required, default 0.
- `action`: multi enum: `disable`, `alert`, `drop`. This matches the current action of candidate rules.
- `rulesets`: multi relation to enabled IDS rule files.
- `content`: multi metadata selector (`PolicyContentField`); valid values originate from `list_rule_metadata`.
- `new_action`: required enum `default`, `alert`, `drop`, `disable`; default `alert`.
- `description`: description string.
- computed `id`: OPNsense UUID.

### Terraform lifecycle contract

- Create must persist returned UUID as Terraform ID.
- Read 404/not-found equivalent must remove the resource from state.
- Update must preserve UUID.
- Delete must be idempotent if the policy no longer exists.
- Mutations must be followed by the appropriate IDS reload/reconfigure action.
- Import by UUID must populate all configurable fields.
- Policy ordering must be represented by the explicit `priority` field, not Terraform resource ordering.

---

## 2.3 `opnsense_ids_policy_rule`

### Purpose

Manage the `PolicyRulesField` records that override an installed Suricata rule by SID.

This is a direct rule override and is distinct from metadata-based policy matching.

### API

| Operation | Method | Endpoint |
|---|---|---|
| Create | POST | `/api/ids/settings/add_policy_rule` |
| Read | GET | `/api/ids/settings/get_policy_rule/<uuid>` |
| Validate/check | GET | `/api/ids/settings/check_policy_rule` |
| Search | GET/POST | `/api/ids/settings/search_policy_rule` |
| Update | POST | `/api/ids/settings/set_policy_rule/<uuid>` |
| Delete | POST | `/api/ids/settings/del_policy_rule/<uuid>` |
| Toggle | POST | `/api/ids/settings/toggle_policy_rule/<uuid>/<enabled?>` |
| Rule info | GET | `/api/ids/settings/get_rule_info/<sid>` |
| Reload | POST | `/api/ids/service/reload_rules` |

### Request object

```json
{
  "rule": {
    "sid": "2100498",
    "enabled": "1",
    "action": "drop"
  }
}
```

### Fields

- `sid`: integer, required.
- `enabled`: boolean, required, default true.
- `action`: required enum `alert`, `drop`; default `alert`.
- `msg`: computed/volatile from installed rule metadata.
- `source`: computed/volatile from installed rule metadata.
- computed `id`: UUID.

### Terraform lifecycle contract

- SID should normally be `RequiresReplace` if upstream cannot reliably mutate the identity of a rule override; verify whether `set_policy_rule` accepts changing `sid`. Prefer stable semantics over convenience.
- `check_policy_rule` should be used in Create validation if it identifies duplicates or invalid installed SIDs.
- Read must refresh computed `msg` and `source` without causing plan drift.
- Apply must reload installed rules.

---

## 2.4 `opnsense_ids_ruleset`

### Purpose

Manage whether an installable Suricata ruleset file is enabled.

Unlike policy/user-rule records, rulesets are keyed by filename rather than a generated UUID.

### API

| Operation | Method | Endpoint |
|---|---|---|
| List | GET | `/api/ids/settings/list_rulesets` |
| Read | GET | `/api/ids/settings/get_ruleset/<filename>` |
| Update | POST | `/api/ids/settings/set_ruleset/<filename>` |
| Toggle | POST | `/api/ids/settings/toggle_ruleset/<filename>/<enabled?>` |
| Download/update rules | POST | `/api/ids/service/update_rules/<wait?>` |
| Reload rules | POST | `/api/ids/service/reload_rules` |

There is no create/delete of the upstream vendor ruleset itself. Terraform manages the enabled state of an already installable filename.

### Read response fields

`get_ruleset` is constructed by `SettingsController::listInstallableRules()` and returns at least:

- `filename`
- `description`
- `documentation_url`
- `documentation`
- `modified_local`
- `enabled`

### Request object

`set_ruleset/<filename>` calls `setNodes($_POST)` on the matching file model node. Minimal expected body:

```json
{
  "enabled": "1"
}
```

### Terraform fields

- `filename`: string, required, immutable identity.
- `enabled`: bool, required/default false.
- `description`: computed.
- `documentation_url`: computed.
- `modified_local`: computed nullable string.

### Terraform lifecycle contract

- Terraform ID = filename.
- Create = verify filename exists, then set desired state.
- Update = set desired state.
- Delete = disable ruleset, not remove the vendor file definition.
- Read missing filename should remove from state because an upstream package/version change can remove a ruleset.
- Optional `download_on_change` is discouraged on the resource itself because provider lifecycle should remain deterministic. Prefer a separate explicit action/resource later if needed.

---

## 2.5 `opnsense_ids_user_rule`

### Purpose

Manage OPNsense user-defined IDS rules for network endpoints and TLS certificate fingerprints.

### API

| Operation | Method | Endpoint |
|---|---|---|
| Create | POST | `/api/ids/settings/add_user_rule` |
| Read | GET | `/api/ids/settings/get_user_rule/<uuid>` |
| Search | GET/POST | `/api/ids/settings/search_user_rule` |
| Update | POST | `/api/ids/settings/set_user_rule/<uuid>` |
| Delete | POST | `/api/ids/settings/del_user_rule/<uuid>` |
| Toggle | POST | `/api/ids/settings/toggle_user_rule/<uuid>/<enabled?>` |
| Reload | POST | `/api/ids/service/reload_rules` |

### Request object

```json
{
  "rule": {
    "enabled": "1",
    "source": "192.0.2.10",
    "destination": "any",
    "fingerprint": "AA:BB:CC:DD:EE:FF:00:11:22:33:44:55:66:77:88:99:AA:BB:CC:DD",
    "description": "Example TLS certificate rule",
    "action": "drop",
    "bypass": "0"
  }
}
```

### Fields

- `enabled`: boolean, required, default true.
- `source`: network field, optional.
- `destination`: network field, optional.
- `fingerprint`: optional text constrained by OPNsense to exactly 59 characters made from hexadecimal characters and colons.
- `description`: required description.
- `action`: required enum `alert`, `drop`, `pass`; default `alert`.
- `bypass`: boolean, required, default false.
- computed `id`: UUID.

### Terraform lifecycle contract

- Provider-side validators should match upstream validation where practical, especially fingerprint length/character validation.
- Create/Update/Delete must reload rules after successful mutation.
- Import by UUID.
- Read remote absence removes state.

---

# 3. OPNsense IDS resources intentionally not included in v1

The API also exposes:

- manual installed-rule operations by SID: `set_rule`, `toggle_rule`;
- ruleset global properties: `get_rulesetproperties`, `set_rulesetproperties`;
- service control: start/stop/restart/status/update/reload;
- alert querying and log deletion.

These may become data sources or separate resources/actions later. They are not required for the first NGFW contribution unless implementation uncovers a dependency.

---

# 4. Zenarmor resource model

## 4.1 Critical design constraint

The published Zenarmor API exposes a **whole policy** object. It does not document independent CRUD resources for:

- Web Control
- Application Control
- TLS Control
- Policy Assignment

Those are fields of the policy payload. Creating Terraform resources that each call `setwholepolicy` would create multiple Terraform resources fighting over the same remote object and would cause last-writer-wins drift.

Therefore the first implementation should use one authoritative resource:

```text
opnsense_zenarmor_policy
```

with nested control and assignment attributes.

The initially proposed names can later be introduced only if Zenarmor publishes stable granular endpoints or if they are implemented as non-owning data/config abstractions with explicit state-merge semantics.

## 4.2 `opnsense_zenarmor_policy`

### API/auth

Zenarmor uses its own HTTPS REST endpoint and API key. The documentation states HTTP Basic authentication with the API key as the username and no password, plus an API-key authorization mechanism. Implementation must be verified against a live node because the published wording mentions both Basic Auth and an `apikey` header/parameter.

### CRUD endpoints

| Operation | Method | Endpoint | Parameters/body |
|---|---|---|---|
| List | GET | `/policies` | query `user=<user>` |
| Read | GET | `/policy` | `user`, `policy_id`, `policy_name` |
| Create | POST | `/setwholepolicy?user=<user>` | whole JSON policy with `id: null` |
| Update | POST | `/setwholepolicy?user=<user>` | whole JSON policy with existing `id` |
| Delete | POST | `/removepolicy` | `user`, `policy_id` |
| Enable/disable | POST | `/setpolicystatus` | documented policy status endpoint |
| Incremental assignment | POST | `/updatepolicy` | `user`, `policy_id`, `policy_name`, `action=add|remove`, `item_type=ip|mac`, `value` |
| Exclusions | POST | `/updateexclusion` | separate blacklist/whitelist mutation |

### Whole-policy request body

Published example:

```json
{
  "id": null,
  "checksum": "27d6f73bb1a7de518c5888dfcbf30c9d",
  "local_id": null,
  "is_active": true,
  "is_centralized": false,
  "is_default": false,
  "name": "example",
  "decision_is_block": false,
  "groups": [],
  "usernames": [],
  "interfaces": [],
  "vlans": [],
  "mac_addresses": [],
  "networks": [],
  "directions": {
    "inbound": true,
    "outbound": true
  },
  "webcategory_type": "permissive",
  "sort_number": 99,
  "security": true,
  "app": true,
  "web": true,
  "tls": false,
  "advanced_security": [],
  "essential_security": [],
  "app_controls": [],
  "web_controls": [],
  "schedules": [],
  "exclusion_blacklist": [],
  "exclusion_whitelist": [],
  "exclusion_blacklist_global": [],
  "exclusion_whitelist_global": []
}
```

Creation requires `id = null`; update requires the existing numeric policy `id`.

### Read response model

Published responses include:

- `advanced_security`: list
- `app`: boolean
- `app_controls`: list of IDs
- `cloud_id`
- `decision_is_block`
- `delete_status`
- `directions.inbound`, `directions.outbound`
- `essential_security`
- `exclusion_blacklist`
- `exclusion_blacklist_global`
- `exclusion_whitelist`
- `exclusion_whitelist_global`
- `groups`
- `id`
- `interfaces`
- `is_centralized`
- `is_cloud`
- `is_sync`
- `mac_addresses`
- `name`
- `networks`
- `schedules`
- `security`
- `sort_number`
- `status`
- `tls`
- `usernames`
- `uuid`
- `vlans`
- `web`
- `web_controls`
- `webcategory_type`

### Recommended Terraform schema

```hcl
resource "opnsense_zenarmor_policy" "example" {
  name    = "restricted-egress"
  enabled = true

  direction = {
    inbound  = false
    outbound = true
  }

  assignment = {
    interfaces    = ["vtnet1"]
    vlans         = ["21"]
    networks      = ["10.21.0.0/24"]
    mac_addresses = []
    users         = []
    groups        = []
    schedules     = []
  }

  decision_is_block = false
  sort_number       = 10

  security = {
    enabled            = true
    essential_controls = []
    advanced_controls  = []
  }

  application_control = {
    enabled = true
    controls = [1, 2, 10013]
  }

  web_control = {
    enabled       = true
    category_mode = "permissive"
    controls      = [103]
  }

  tls_control = {
    enabled = false
  }

  exclusions = {
    blacklist        = []
    whitelist        = []
    global_blacklist = []
    global_whitelist = []
  }
}
```

Flatten nested Terraform fields to the published whole-policy JSON.

### Default policy caveat

Zenarmor documentation states that the Default policy cannot be deleted and its base configuration cannot be edited, although its security/application/web control rules and exclusions can be customised. The provider should initially either:

1. disallow import/update of policy `id=0`, or
2. implement a distinct `opnsense_zenarmor_default_policy_controls` resource.

Do not let a normal policy Delete attempt remove ID 0.

### Licensing caveat

Zenarmor Premium is required for creating multiple policies and several assignment/advanced capabilities. API errors caused by unavailable edition features must surface as clear diagnostics, not be treated as transient errors.

---

# 5. Why separate Zenarmor control resources are deferred

The originally proposed resources were:

- `opnsense_zenarmor_policy`
- `opnsense_zenarmor_web_control`
- `opnsense_zenarmor_application_control`
- `opnsense_zenarmor_tls_control`
- `opnsense_zenarmor_policy_assignment`

The current public API contract represents all of those values in one whole-policy document. Multiple Terraform resources independently managing the same document would violate Terraform ownership semantics.

A future split is acceptable only if one of these becomes true:

- Zenarmor publishes granular endpoints for each control domain;
- the provider implements a server-side patch endpoint with field-level ownership; or
- Terraform Plugin Framework state is deliberately coordinated through a single parent resource and child resources are purely declarative aliases, which is significantly more complex and should not be the first implementation.

---

# 6. Deterministic behavioural testing contract

Smoke tests are insufficient. Every resource must have behavioural acceptance contracts proving convergence, remote effects, drift handling, update behaviour, deletion semantics, and import.

## 6.1 Test layers

### Layer A: schema/unit tests

Pure Go tests, no appliance required.

For every resource:

- required/optional/computed flags;
- validators and enum boundaries;
- defaults;
- plan modifiers such as `RequiresReplace`;
- model -> API payload conversion golden tests;
- API response -> Terraform model conversion golden tests;
- null/unknown/empty-list normalisation;
- deterministic ordering for set-like fields;
- sensitive fields never present in diagnostics/log output.

Use golden JSON fixtures for request/response mappings.

### Layer B: protocol contract tests with `httptest.Server`

Run the real Terraform resource implementation against a deterministic fake HTTP server.

The server must assert:

- exact HTTP method;
- exact URL path;
- query parameters;
- required auth headers;
- content type;
- canonical JSON request body;
- required apply/reload call ordering.

The test should fail if the provider calls an unexpected endpoint.

Contract scenarios per resource:

1. Create: planned object produces correct API request and returned remote ID is saved.
2. Read: current remote object fully refreshes state.
3. Update: only documented mutation endpoint is used; stable ID is preserved.
4. Delete: correct semantic deletion/disable operation occurs.
5. Not found: Read removes Terraform state.
6. API validation failure: provider returns a Terraform diagnostic and does not write false-success state.
7. Apply/reload failure: mutation is reported as failed; where remote ID exists it may be retained to prevent orphan duplication, following existing provider convention.
8. Retry behaviour: retryable statuses honour configured retry policy; validation 4xx responses are not blindly retried.

### Layer C: real OPNsense/Zenarmor acceptance tests

Use a disposable OPNsense VM snapshot or dedicated test appliance. Tests must be serialised where they manipulate global IDS settings.

Do not use a production firewall.

Environment:

- existing OPNsense variables from `internal/acctest`;
- `TF_ACC=1`;
- add `OPNSENSE_TEST_IDS=1` feature gate;
- for Zenarmor add `ZENARMOR_URI`, `ZENARMOR_API_KEY`, `ZENARMOR_USER`, and `OPNSENSE_TEST_ZENARMOR=1`.

## 6.2 Required behavioural contracts: Suricata

### IDS settings

1. Capture baseline remote settings.
2. Apply Terraform configuration with IDS disabled and deterministic non-service-impacting values where possible.
3. Query `/api/ids/settings/get`; assert each managed field equals Terraform desired state.
4. Run a second `terraform plan`; assert zero diff.
5. Mutate at least one remote managed field directly through API.
6. Run `terraform plan`; assert drift is detected.
7. Apply; assert remote field is restored.
8. Update mode/interface only in a disposable appliance capable of safely supporting it; assert service reconfigure succeeds.
9. Destroy; assert IDS is disabled according to singleton Delete semantics.
10. Restore captured baseline in test cleanup even if assertions fail.

### IDS policy

1. Ensure a known ruleset is enabled.
2. Create a policy with unique test description and explicit priority.
3. Read API and assert enabled/priority/actions/ruleset/content/new_action.
4. Plan again: zero diff.
5. Change priority and new action; assert same UUID and changed remote fields.
6. Toggle remotely; plan must detect drift.
7. Import UUID into a fresh Terraform address; zero diff after refresh/config alignment.
8. Destroy; search must no longer return UUID.

Where a deterministic Suricata test signature is available, add an end-to-end packet behaviour assertion:

- configure rule/policy to `alert`, generate known matching traffic, assert alert recorded;
- update to `drop`, reload, generate the same traffic, assert the flow is blocked and Suricata records the drop.

This behavioural test is especially important because policy persistence alone does not prove effective rule action. OPNsense has had policy/effective-action regressions, so the test must verify outcome, not merely configuration.

### IDS policy rule

1. Choose a deterministic installed test SID.
2. Create override to alert; assert `get_rule_info/<sid>` effective state.
3. Update to drop; reload; assert effective action changed.
4. Generate deterministic matching traffic where possible and verify drop.
5. Disable/toggle and verify effective enabled state.
6. Delete and verify upstream/default action returns.

### IDS ruleset

1. Select a known installable ruleset fixture.
2. Enable through Terraform.
3. `get_ruleset/<filename>` must report enabled.
4. Second plan zero diff.
5. Disable remotely; plan detects drift.
6. Re-apply restores enabled.
7. Destroy disables it.
8. Missing/uninstalled ruleset must produce a stable diagnostic or state removal according to lifecycle stage.

Do not make acceptance success depend on Internet rule-feed availability. If download/update behaviour is tested, provide a separately gated integration test because external rule feeds make normal acceptance nondeterministic.

### IDS user rule

1. Create a unique rule with a deterministic source/destination or TLS fingerprint.
2. Assert all API fields.
3. Update action and description while retaining UUID.
4. Toggle remote enabled state; plan detects drift.
5. Import UUID and verify state.
6. Destroy and assert absence.
7. Invalid fingerprint fixture must fail at Terraform validation before sending an API request.

## 6.3 Required behavioural contracts: Zenarmor

### Policy CRUD

1. Feature-gate on a licensed disposable Zenarmor node.
2. Create a uniquely named non-default policy via `setwholepolicy` with `id=null`.
3. Save returned numeric `id` as Terraform ID; optionally expose UUID as computed.
4. GET `/policy` and assert every Terraform-managed property, including nested controls and assignment lists.
5. Second plan must be zero diff.
6. Update name, status, sort/order, assignment, app controls and web controls in separate test steps; same remote policy ID must remain.
7. Directly mutate one managed value via API; plan must detect drift.
8. Re-apply must restore desired value.
9. Import by policy ID; refresh must match.
10. Destroy must call `/removepolicy`; subsequent read/list must show absence.

### Control semantics

A test must prove that nested Terraform configuration maps to real policy behaviour, not merely JSON storage. Examples:

- application control: choose a deterministic locally testable application classification and verify expected block/allow result;
- web control: block a dedicated test FQDN/category and verify traffic result;
- TLS control: only add behavioural tests when the exact Zenarmor TLS API fields are documented and a safe deterministic TLS target is available.

External cloud classification can make tests flaky. Such tests should use a controlled domain/application fixture where possible and remain separately gated from pure CRUD acceptance tests.

## 6.4 Convergence invariant

Every acceptance test that performs a successful Apply must run a subsequent Plan and require no changes. This is the primary provider behavioural invariant:

```text
Apply(desired) -> Refresh(remote) -> Plan(desired, refreshed) == empty
```

## 6.5 Mutation invariant

For mutable resources:

```text
Create -> Update -> same remote identity
```

unless a field is intentionally `RequiresReplace` and documented as such.

## 6.6 Drift invariant

For every remotely mutable managed field:

```text
Terraform apply desired
remote out-of-band mutation
Terraform plan => non-empty diff
Terraform apply => remote restored
Terraform plan => empty diff
```

## 6.7 Destroy invariant

Destroy must prove the intended remote semantics:

- record resources: remote object absent;
- enablement resources (`ids_ruleset`): remote object remains available but disabled;
- singleton settings: IDS disabled / management safely relinquished according to documented Delete contract.

## 6.8 Test isolation

- Give every record a randomized-but-reproducible prefix derived from the Go test name.
- Never select arbitrary existing user policies by description alone.
- Capture IDs returned by Create and clean them explicitly.
- Use `t.Cleanup` for API-level cleanup in addition to Terraform Destroy.
- Serialise global IDS settings tests.
- Never rely on ordering returned by unordered APIs; canonicalize sets before assertions.
- Avoid sleeps. Poll a specific observable condition with a bounded timeout when OPNsense/Suricata reload is asynchronous.

---

# 7. Implementation sequence

1. Add native `ids` client methods to `opnsense-go` if the dependency does not already expose them. Prefer contributing upstream rather than bypassing the library throughout this provider.
2. Add `internal/service/ids` exports, schemas, models, conversion helpers and resources.
3. Register IDS resources in `internal/provider/provider.go`.
4. Add deterministic unit/golden and HTTP contract tests.
5. Add gated OPNsense acceptance tests.
6. Add optional Zenarmor provider client configuration.
7. Add `internal/service/zenarmor` with the single authoritative `opnsense_zenarmor_policy` resource.
8. Add Zenarmor HTTP contract tests.
9. Add gated live Zenarmor acceptance tests.
10. Only after granular upstream endpoints are verified, reconsider child resources for web/application/TLS/assignment.

---

# 8. Definition of done

The NGFW contribution is complete when:

- all documented fields are represented or explicitly documented as unsupported;
- every remote mutation has a matching Read implementation;
- import works for record resources;
- Apply followed by Plan is convergent;
- out-of-band drift is detected and remediated;
- Delete semantics are behaviourally verified;
- API request/response mapping is covered by deterministic local contract tests;
- live acceptance tests prove CRUD against disposable OPNsense and, when enabled, Zenarmor;
- at least one Suricata test proves effective enforcement behaviour rather than configuration persistence alone;
- no normal test depends on uncontrolled Internet rule feeds or cloud classification services;
- credentials never appear in logs, Terraform state beyond unavoidable provider configuration, golden fixtures, or diagnostics.
