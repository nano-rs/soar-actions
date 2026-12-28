# Akamai AppSec & Network Lists API evidence

Requires Akamai API client credentials (`CLIENT_TOKEN`, `CLIENT_SECRET`, `ACCESS_TOKEN`) provisioned in Akamai Control Center with **Application Security (`appsec`)** Read/Write grants and **Network Lists (`network-list`)** Read/Write grants matching the actions enabled for the connection. Use the exact EdgeGrid API hostname shown in Control Center (for example `akaa-xxxx.luna.akamaiapis.net` or `akab-xxxx.akamaiapis.net`).

Requests are signed natively by the `akamai_edgegrid` (`EG1-HMAC-SHA256`) authentication plugin using the engine clock (`YYYYMMDDTHH:mm:ss+0000`), a fresh lowercase UUIDv4 nonce per request, SHA-256 content hashing on non-empty `POST` bodies up to `max_body` bytes (default `131072`), and HMAC-SHA256 over the 7-field tab-separated canonical request string with the per-timestamp derived signing key. All three credential fields are treated as secrets and never enter templates, logs, summaries, or outputs.

All mutations require explicit approval (`agent_callable: false`, `idempotent: false`). Staging activations (`activate_config_staging`, `effect: write`) are strictly separated from Production activations (`activate_config_production`, `effect: destructive`). Destructive actions (`remove_network_list_elements`, `activate_config_production`, `activate_network_list`) always require approval and declare either an explicit inverse action or a documented rollback explanation. No uncertain mutation is retried automatically. Local limits: 120 requests/minute, 25,000/day, 30-second action deadline. Vendor 429s and failed responses stop execution; quotas are shared with other API clients.

Replay fixtures are sanitized examples constructed from official Akamai endpoint schemas. `document_sha256` hashes the retrieved official Akamai TechDocs reference bytes. Fixture responses are acknowledgments unless an action explicitly reads current state. No credentials or customer data are included.

These SaaS allowlists resolve only to exact configured public HTTPS hosts matching `.luna.akamaiapis.net` or `.akamaiapis.net` over port 443 through tenant egress, restricted to `/appsec/v1` and `/network-list/v2`. No wildcard host, arbitrary port, or private-network origin is granted.

## Read-only Actions (`effect: read`, `side_effect: read_only`, `agent_callable: true`)

### List security configurations (`list_configs`)

`GET {{config.host}}/appsec/v1/configs`

List all Akamai AppSec security configurations on the account. API documentation: https://techdocs.akamai.com/application-security/reference/get-configs

Inputs: none. Outputs: `configurations` (`array`).

### Get security configuration version (`get_config_version`)

`GET {{config.host}}/appsec/v1/configs/{{input.config_id}}/versions/{{input.version}}`

Retrieve metadata and staging/production activation state for a specific AppSec security configuration version. API documentation: https://techdocs.akamai.com/application-security/reference/get-version-number

Inputs: `config_id` (string), `version` (string). Outputs: `config_id` (`integer`), `config_name` (`string`), `version` (`integer`), `staging` (`object`), `production` (`object`).

### List security policies (`list_security_policies`)

`GET {{config.host}}/appsec/v1/configs/{{input.config_id}}/versions/{{input.version}}/security-policies`

List all security policies in an AppSec configuration version. API documentation: https://techdocs.akamai.com/application-security/reference/get-policies

Inputs: `config_id` (string), `version` (string). Outputs: `policies` (`array`).

### List WAF rules (`list_waf_rules`)

`GET {{config.host}}/appsec/v1/configs/{{input.config_id}}/versions/{{input.version}}/security-policies/{{input.policy_id}}/rules`

List configured WAF rule actions within a security policy. API documentation: https://techdocs.akamai.com/application-security/reference/get-policy-rules

Inputs: `config_id` (string), `version` (string), `policy_id` (string). Outputs: `rule_actions` (`array`).

### List custom rules (`list_custom_rules`)

`GET {{config.host}}/appsec/v1/configs/{{input.config_id}}/custom-rules`

List all custom rules defined on an AppSec security configuration. API documentation: https://techdocs.akamai.com/application-security/reference/get-configs-custom-rules

Inputs: `config_id` (string). Outputs: `custom_rules` (`array`).

### Get custom rule (`get_custom_rule`)

`GET {{config.host}}/appsec/v1/configs/{{input.config_id}}/custom-rules/{{input.rule_id}}`

Retrieve a single custom rule definition by ID. API documentation: https://techdocs.akamai.com/application-security/reference/get-config-custom-rule

Inputs: `config_id` (string), `rule_id` (string). Outputs: `rule_id` (`integer`), `name` (`string`), `operation` (`string`), `rule` (`object`).

### List network lists (`list_network_lists`)

`GET {{config.host}}/network-list/v2/network-lists?includeElements=false`

List Akamai Network Lists metadata without element payloads. API documentation: https://techdocs.akamai.com/network-lists/reference/get-network-lists

Inputs: `list_type` (optional string: `IP` or `GEO`). Outputs: `network_lists` (`array`).

### Get network list (`get_network_list`)

`GET {{config.host}}/network-list/v2/network-lists/{{input.network_list_id}}?includeElements=true`

Retrieve a single Akamai Network List including its elements and `syncPoint`. API documentation: https://techdocs.akamai.com/network-lists/reference/get-network-list

Inputs: `network_list_id` (string). Outputs: `network_list_id` (`string`), `name` (`string`), `list_type` (`string`), `sync_point` (`integer`), `element_count` (`integer`), `elements` (`array`).

### Get AppSec activation status (`get_activation_status`)

`GET {{config.host}}/appsec/v1/activations/{{input.activation_id}}`

Check the status of an Akamai AppSec configuration activation request. API documentation: https://techdocs.akamai.com/application-security/reference/get-activation

Inputs: `activation_id` (string). Outputs: `activation_id` (`integer`), `status` (`string`), `network` (`string`), `action` (`string`).

### Get network list activation status (`get_network_list_activation_status`)

`GET {{config.host}}/network-list/v2/network-lists/{{input.network_list_id}}/environments/{{input.environment}}/status`

Check the activation status of an Akamai Network List on `STAGING` or `PRODUCTION`. API documentation: https://techdocs.akamai.com/network-lists/reference/get-network-list-status

Inputs: `network_list_id` (string), `environment` (string: `STAGING` or `PRODUCTION`). Outputs: `network_list_id` (`string`), `activation_status` (`string`), `sync_point` (`integer`), `details` (`object`).

## Guarded Mutations (`agent_callable: false`, approval required)

### Clone security configuration version (`clone_config_version`)

`POST {{config.host}}/appsec/v1/configs/{{input.config_id}}/versions` (`effect: write`)

Clone an existing AppSec security configuration version into a new editable version without activating changes on any network. API documentation: https://techdocs.akamai.com/application-security/reference/post-config-versions

Inputs: `config_id` (string), `version` (string), `rule_update` (optional bool). Outputs: `config_id` (`integer`), `version` (`integer`), `based_on` (`integer`).

### Create custom rule (`create_custom_rule`)

`POST {{config.host}}/appsec/v1/configs/{{input.config_id}}/custom-rules` (`effect: write`)

Create a new custom rule on an AppSec security configuration. Rule must be bound to a security policy and activated separately. API documentation: https://techdocs.akamai.com/application-security/reference/post-config-custom-rules

Inputs: `config_id` (string), `rule_json` (text, bounded JSON payload <= 16 KiB). Outputs: `rule_id` (`integer`), `name` (`string`).

### Update custom rule (`update_custom_rule`)

`PUT {{config.host}}/appsec/v1/configs/{{input.config_id}}/custom-rules/{{input.rule_id}}` (`effect: write`)

Replace an existing custom rule definition on an AppSec security configuration. API documentation: https://techdocs.akamai.com/application-security/reference/put-config-custom-rule

Inputs: `config_id` (string), `rule_id` (string), `rule_json` (text, bounded JSON payload <= 16 KiB). Outputs: `rule_id` (`integer`), `name` (`string`).

### Set custom rule action (`set_custom_rule_action`)

`PUT {{config.host}}/appsec/v1/configs/{{input.config_id}}/versions/{{input.version}}/security-policies/{{input.policy_id}}/custom-rules/{{input.rule_id}}` (`effect: write`)

Set the action (`alert`, `deny`, or `none`) for a custom rule in a security policy on an editable configuration version. API documentation: https://techdocs.akamai.com/application-security/reference/put-custom-rule

Inputs: `config_id` (string), `version` (string), `policy_id` (string), `rule_id` (string), `action` (string: `alert`, `deny`, or `none`). Outputs: `action` (`string`).

### Set WAF rule action (`set_waf_rule_action`)

`PUT {{config.host}}/appsec/v1/configs/{{input.config_id}}/versions/{{input.version}}/security-policies/{{input.policy_id}}/rules/{{input.rule_id}}` (`effect: write`)

Set the action (`alert`, `deny`, or `none`) for a Kona Rule Set WAF rule in a security policy on an editable configuration version. API documentation: https://techdocs.akamai.com/application-security/reference/put-rule

Inputs: `config_id` (string), `version` (string), `policy_id` (string), `rule_id` (string), `action` (string: `alert`, `deny`, or `none`). Outputs: `action` (`string`).

### Append network list elements (`append_network_list_elements`)

`POST {{config.host}}/network-list/v2/network-lists/{{input.network_list_id}}/append` (`effect: write`)

Append IP addresses, CIDRs, or ISO country codes to an Akamai Network List. Activate the network list separately to enforce on edge servers. API documentation: https://techdocs.akamai.com/network-lists/reference/post-network-list-append

Inputs: `network_list_id` (string), `elements` (string_list). Outputs: `network_list_id` (`string`), `sync_point` (`integer`), `element_count` (`integer`). Inverse: `remove_network_list_elements`.

### Remove network list element (`remove_network_list_elements`)

`DELETE {{config.host}}/network-list/v2/network-lists/{{input.network_list_id}}/elements?element={{input.element}}` (`effect: destructive`)

Remove one explicit IP, CIDR, or GEO element from an Akamai Network List. Activate the network list separately to propagate removal to edge servers. API documentation: https://techdocs.akamai.com/network-lists/reference/delete-network-list-elements

Inputs: `network_list_id` (string), `element` (string). Outputs: `network_list_id` (`string`), `sync_point` (`integer`), `element_count` (`integer`). Inverse: `append_network_list_elements`.

### Activate security configuration (Staging) (`activate_config_staging`)

`POST {{config.host}}/appsec/v1/activations` (`effect: write`, `network: "STAGING"`)

Submit an activation of an AppSec security configuration version on the Akamai STAGING network. Poll `get_activation_status` to confirm deployment. API documentation: https://techdocs.akamai.com/application-security/reference/post-activations

Inputs: `config_id` (string), `version` (string), `notification_emails` (string_list), `note` (string). Outputs: `activation_id` (`integer`), `status` (`string`), `network` (`string`).

### Activate security configuration (Production) (`activate_config_production`)

`POST {{config.host}}/appsec/v1/activations` (`effect: destructive`, `network: "PRODUCTION"`)

Submit an activation of an AppSec security configuration version on the Akamai PRODUCTION network. Validate changes in Staging first and poll `get_activation_status` after dispatch. API documentation: https://techdocs.akamai.com/application-security/reference/post-activations

Inputs: `config_id` (string), `version` (string), `notification_emails` (string_list), `note` (string). Outputs: `activation_id` (`integer`), `status` (`string`), `network` (`string`). Rollback unavailable automatically: re-activate the previously active configuration version in a separate approved `activate_config_production` run.

### Activate network list (`activate_network_list`)

`POST {{config.host}}/network-list/v2/network-lists/{{input.network_list_id}}/environments/{{input.environment}}/activate` (`effect: destructive`)

Activate the latest `syncPoint` of an Akamai Network List on `STAGING` or `PRODUCTION` edge servers. Poll `get_network_list_activation_status` to verify completion. API documentation: https://techdocs.akamai.com/network-lists/reference/post-network-list-activate

Inputs: `network_list_id` (string), `environment` (string: `STAGING` or `PRODUCTION`), `comments` (string), `notification_recipients` (string_list). Outputs: `activation_id` (`integer`), `activation_status` (`string`), `sync_point` (`integer`). Rollback unavailable automatically: restore elements via `append_network_list_elements` / `remove_network_list_elements` and approve a new `activate_network_list` request.

Output contract: each action declares `output_types` for every extracted field. Native execution checks JSON types without coercion; missing or wrong-type data fails a Read and leaves an accepted mutation ambiguous.
