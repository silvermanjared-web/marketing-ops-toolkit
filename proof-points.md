# What a successful run means

A marketing operations review can start with a spike in email volume or an unexpected change in paid search. The [toolkit](README.md) lets a reviewer inspect commands and confirm specific changes. The [CRM example](https://github.com/silvermanjared-web/growth-architecture-os/blob/main/07-data-dictionaries/lead-and-event-checks.md) explains the wider marketing decision.

## Evidence from the code

[Discovery](src/execution/bounded.py) exposes five write contracts. Three create local artifacts within an approved output directory after confirmation. Two return receipts that identify the underlying inbox and state commands. Verify the outcome separately.

Check the [inbox utility](src/inbox/accelerator.py) and [campaign report](src/audit/campaign_health.py) for the actual Gmail and Google Ads operations. The synthetic examples contain no live account data.

Run `npm test` for smoke, unit, and security checks. [Review the write rules](references/bounded-mutations.md) before using an external account.
