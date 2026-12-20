<p align="center">
  <img src="videres-icon.svg" width="96" height="96" alt="Videres">
</p>

<h1 align="center">Videres</h1>

<p align="center">
  <em>Vide res</em>: see your things.<br>
  A personal-finance and investment app that keeps your data on your device.
</p>

<p align="center">
  <a href="https://github.com/videres-labs/tabella">The app</a> ·
  <a href="https://github.com/videres-labs/officina">The libraries</a> ·
  <a href="https://github.com/videres-labs/.github/blob/main/SECURITY.md">Report a vulnerability</a>
</p>

---

Your portfolios, crypto wallets, homes, taxes and documents in one place, on your phone or your
computer. The app works on its own: your data is stored on the device and every figure is computed
there. A Videres account adds what a device can't do alone, such as bank links, market data,
syncing between your devices and the assistant.

## What it does

- **Portfolios**: holdings and transactions, performance net of costs, allocations, risk, the
  investment policy you set, strategies to follow or share.
- **Wallets and banks**: on-chain addresses' balances and history; with an account, bank accounts
  and cards read through open banking (read only), categories and budgets.
- **Real estate**: properties, their values from public data, rents, mortgages and costs.
- **Taxes**: what you owe and when, under Italy's rules first.
- **Documents and reports**: your files in folders, reports generated from your data.
- **Advisors**: find one, share what you choose, message them and book a call; they read, you
  decide.
- **Journal**: articles and strategies published over Nostr.

## Principles

- **Your data stays yours.** It lives on your device. Syncing between devices is end-to-end
  encrypted.
- **Analysis, never advice.** Videres shows the figures; what to do with them is up to you and
  your advisor.
- **Public data, credited.** Central banks, ESMA's FIRDS, the SEC, GLEIF, OpenFIGI and the other
  sources are named with what their terms allow.
- **Open protocols.** The Journal and messages travel over Nostr, so no single server owns them.
- **Open source app and calculations.** The app and the libraries are under the AGPL: what the app
  shows can be checked line by line.

## The repositories

| Repository | What |
|---|---|
| [tabella](https://github.com/videres-labs/tabella) | the app (Flutter): iOS and Android, macOS in progress |
| [officina](https://github.com/videres-labs/officina) | the libraries behind every figure, each in Rust (what the app runs) with a Python twin, held to the same cases |
| [regiones](https://github.com/videres-labs/regiones) | public datasets the app reads (Italy's real-estate quotations) |

## Status

In active development, towards a first public release.

## License

GNU Affero General Public License v3.0 only (AGPL-3.0-only). Contributions are welcome under the
[CLA](https://github.com/videres-labs/.github/blob/main/CLA.md): see
[CONTRIBUTING.md](https://github.com/videres-labs/.github/blob/main/CONTRIBUTING.md). The name
Videres and its logos are trademarks, not covered by the license: see
[TRADEMARKS.md](https://github.com/videres-labs/.github/blob/main/TRADEMARKS.md).

<p align="center"><sub>© 2026 Matteo Piacentini</sub></p>
