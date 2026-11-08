# Security policy

PortfoliAI is software you run yourself, for yourself: there is no hosted service. A
vulnerability is in the code, and every self-hosted instance may have it.

## Reporting a vulnerability

Report it privately, through GitHub: open the affected repository's **Security** tab and choose
**Report a vulnerability** (private vulnerability reporting). Never in a public issue, pull
request or discussion.

Include what you can: the repository and version (or commit), what an attacker can do, the
steps to reproduce it, and any proof of concept. If you don't know which repository it belongs
to, report it on [forum](https://github.com/portfoliai-labs/forum).

## What to expect

- An acknowledgement of your report, and an assessment of it, as soon as the maintainer can.
- A fix on the affected repositories, released with a new version, then a published advisory
  crediting you (unless you prefer otherwise).
- Please keep the details private until the advisory is published.

This is a project maintained in spare time: there is no bug bounty and no guaranteed response
time.

## Scope

Every repository of the organization. Most sensitive: authentication and permissions (ianus,
civis, custos), anything holding keys or moving money (catena, mercatura, arca), and what reads
users' financial data. Out of scope: the third-party services a self-hoster configures (data
providers, banks' APIs, LLM hosts) and a self-hoster's own deployment choices.
