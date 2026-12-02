# Security policy

## Reporting a vulnerability

Please report security issues privately, through GitHub's **Report a vulnerability** button on
this repository's [Security tab](https://github.com/flam7791/process-mining-to-ai-redesign/security), not in a public
issue. You will get an acknowledgement within five working days and a fix or a decision within
thirty.

## Supported versions

Only the latest release receives fixes. This is a reference implementation maintained by one
person; it is not a supported product.

## Scope and design notes

- All examples use fictional organisations and synthetic data; no real personal or internal data
  is stored in the repository.
- Secrets are never committed; every push is scanned for internal markings, emails, tenant URLs
  and key patterns (`tools/scrub_check.py`).
- GitHub Actions are updated monthly by Dependabot.
