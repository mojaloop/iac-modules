# ESO batch-token policy

Set the root application's `vault_post_config_eso_batch_policy` plugin environment value to compact, single-line Vault ACL JSON for the destination cluster. Use the actual KV mount and keys. For example, one pull path and one push path would use:

```json
{"path":{"secret/data/pull/example":{"capabilities":["read"]},"secret/data/push/example":{"capabilities":["create","read","update","delete"]},"secret/metadata/push/example":{"capabilities":["create","read","update","delete"]}}}
```

The tested CCUAT inventory is included in `eso-batch-policy-ccuat.json`. Use `jq -c . eso-batch-policy-ccuat.json` to prepare the CCUAT input after checking for inventory drift.

Inventory all live ExternalSecret and PushSecret references to `vault-secret-store` before deploying. Include per-item overrides and the operations needed by each push's deletion policy. Include the `cloud-api-access` pull path under the configured KV mount, which the cutover probe uses to verify that the policy is in effect. The policy contains Vault paths and capabilities only.

Use a full Argo CD application sync for cutover so the authentication probe runs before the store update. Afterward, verify fresh reconciliation of the existing consumers. To roll back, revert the store-auth commit and sync again.
