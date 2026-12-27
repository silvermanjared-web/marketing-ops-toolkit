# What changes when you confirm?

The [execution code](../src/execution/bounded.py) requires confirmation for five operations. Three write files in the output directory you choose.

- `mutation.brief_write` saves a brief.
- `mutation.audit_snapshot` saves an audit snapshot.
- `mutation.recommendations_export` saves recommendations.

For `mutation.inbox_apply` and `mutation.state_reset`, the wrapper returns a receipt marked `executed` with a suggested command. It leaves Gmail and the local processing state unchanged. The [inbox utility](../src/inbox/accelerator.py) performs those actions when you run it separately.
