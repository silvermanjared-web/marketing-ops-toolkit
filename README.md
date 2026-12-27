![What will this command change?](assets/cover.svg)

# Marketing ops toolkit

A campaign health check and a change to someone’s inbox carry different risks. I want the person running either one to see what it can touch, what requires confirmation, and what evidence comes back.

## Start with discovery

~~~bash
npm test
python3 -m src.execution.bounded discover
~~~

These commands run the project tests and list the available operations. Review the [execution code](src/execution/bounded.py) and [write contracts](references/bounded-mutations.md) before enabling a change.

## What actually runs

| Requested operation | Behavior |
| --- | --- |
| `mutation.brief_write`, `mutation.audit_snapshot`, `mutation.recommendations_export` | Confirmed local writes require an output root and a relative path. Verify the resulting file. |
| `mutation.inbox_apply`, `mutation.state_reset` | The wrapper returns a receipt naming a command. Check the underlying utility separately before reporting a change. |
| `gmail.preview_rules`, `ads.campaign_health` | Inspect the command and the underlying source before drawing conclusions about a live account. |

A receipt can describe an intended action. Verify the file, mailbox, or account before treating it as a completed result.

## Run the underlying utilities

With the appropriate credentials configured, `python3 -m src.inbox.accelerator` previews inbox rules. Use `--status` to inspect state. The utility’s `--apply` flag changes Gmail and `--reset` resets local state.

For a 30-day Google Ads review, use `python3 -m src.audit.campaign_health --days 30`. Compare the findings with [the lead handoff checklist](https://github.com/silvermanjared-web/marketing-ops-playbooks/blob/main/frameworks/lead-handoff.md) before changing spend.

[Inbox code](src/inbox/accelerator.py) · [Campaign checks](src/audit/campaign_health.py) · [Sample morning briefing](https://github.com/silvermanjared-web/marketing-intelligence-agent/blob/main/examples/example-run.md)

[What you can verify](proof-points.md) · [Growth Architecture OS](https://github.com/silvermanjared-web/growth-architecture-os) · [Jared Silverman](https://github.com/silvermanjared-web) · [Repository relationships](FEDERATION.md) · [Security](SECURITY.md) · [Usage terms](USAGE.md)
