# Agent guide: herdr-web-gcp

A generic, public (MIT) template for putting herdr-web-ui behind Google IAP on Cloud Run via a tsnet proxy. Read
`README.md` and `infra/README.md` first.

## Rules
- **This repo is public.** Never commit organisation names, project/folder/billing IDs, tailnet names, device IPs,
  email addresses or hostnames. Every deployment-specific value is a required input (`*.auto.tfvars.example`,
  `.env`). Grep the diff for identifying strings before every commit.
- This checkout deploys nothing. It has no `.env` or tfvars. Any running instance is deployed from its own private
  configuration.
- Fixes may be ported in from a private deployment, but only re-applied by hand and only when the maintainer asks.
  Never copy files across wholesale.
