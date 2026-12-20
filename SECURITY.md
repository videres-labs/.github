# Security policy

## Reporting a vulnerability

Report it privately, through GitHub: open the affected repository's **Security** tab and choose
**Report a vulnerability** (private vulnerability reporting). Never in a public issue, pull
request or discussion.

Include what you can: the repository and version (or commit), what an attacker can do, the
steps to reproduce it, and any proof of concept. A vulnerability in the Videres server (what the
app reaches through a Videres account) is reported on
[tabella](https://github.com/videres-labs/tabella) too: its code isn't public, but the report is
read the same way.

## What to expect

- An acknowledgement of your report, and an assessment of it, as soon as the maintainer can.
- A fix, released with a new version, then a published advisory crediting you (unless you
  prefer otherwise).
- Please keep the details private until the advisory is published.

This is a project maintained in spare time: there is no bug bounty and no guaranteed response
time.

## Scope

tabella, officina and the Videres server. Most sensitive: what the app keeps on the device (the
profiles' codes, keys and sessions), anything holding keys or moving money (wallets, orders, fees),
the sync's encryption, and the account's sign-in and permissions on the server. Out of scope: the
third-party services a user connects (banks' APIs, brokers, LLM providers, the storage they sync
through, Nostr relays) and the security of the user's own device.
