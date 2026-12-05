<p align="center">
  <img src="videres-icon.svg" width="96" height="96" alt="Videres">
</p>

<h1 align="center">Videres</h1>

<p align="center">
  <em>Vide res</em>: see your things.<br>
  A personal-finance and investment platform you run yourself.
</p>

<p align="center">
  <a href="https://github.com/videres-labs/videres">Install it</a> ·
  <a href="https://github.com/videres-labs/forum">Develop it</a> ·
  <a href="https://github.com/videres-labs/.github/blob/main/SECURITY.md">Report a vulnerability</a>
</p>

---

Your portfolios, bank accounts, crypto wallets, homes, taxes and documents in one place, on your
computer or your own server. No third-party account is needed: sign-in, the database, file storage
and email all run in your installation. The phone app can also work with no server at all.

## What it does

- **Portfolios**: holdings from your brokers and wallets, performance net of costs, allocations,
  risk, the investment policy you set, strategies to follow or share.
- **Wallets and banks**: accounts and cards read through open banking (read only), categories and
  budgets, transfers matched between your own accounts.
- **On chain**: your addresses' balances and history, and orders placed from the app.
- **Real estate**: properties, their values from public data, rents and costs.
- **Taxes**: what you owe and when, under Italy's rules first.
- **Documents and reports**: your files in folders, reports generated from your data.
- **Advisors**: find one, share what you choose, message them and book a call; they read, you
  decide. Their fees are paid directly to them.
- **Journal**: articles and strategies published over Nostr, readable from every install.
- **Assistant**: questions about your own data, on a model you choose (local or a provider's), or
  none at all.

## Principles

- **Your data stays yours.** It lives where you install Videres. Syncing between devices goes
  through storage you choose (WebDAV or S3).
- **Analysis, never advice.** Videres shows the figures; what to do with them is up to you and
  your advisor.
- **Public data, credited.** Central banks, ESMA's FIRDS, the SEC, GLEIF, OpenFIGI and the other
  sources are named with what their terms allow:
  [data sources](https://github.com/videres-labs/forum/blob/main/docs/data-sources.md).
- **Open protocols.** The Journal and messages travel over Nostr, so no single server owns them.
- **Open source.** All the code is under the AGPL.

## Where to start

| Repository | Start here to |
|---|---|
| [videres](https://github.com/videres-labs/videres) | install it: a folder from the latest release, `bin/init`, `docker compose up -d` |
| [forum](https://github.com/videres-labs/forum) | develop it: the stack, the service template, the shared libraries and the architecture |

## The repositories

Small Python services, each owning one domain and speaking gRPC, behind one public API. There is
also a web app and a mobile app.

| Area | Repositories |
|---|---|
| Apps | **atrium** web app (Next.js) · **tabella** mobile app (Flutter) · **vestibulum** website |
| Gateway and accounts | **ianus** public API · **civis** users · **tessera** plans |
| Investments | **nucleo** portfolios · **mercurius** market data · **census** instruments' profiles · **mercatura** orders · **negotiator** brokers |
| Money | **arca** wallets and banks · **catena** on chain · **fiscus** taxes · **praedium** real estate |
| People | **colloquium** chats and appointments · **honorarium** advisors' fees · **praeco** notifications |
| Content | **acta** the Journal · **pons** the Nostr network · **nuntius** news · **scriba** reports · **tabularium** documents |
| Sync and AI | **speculum** cloud sync · **augur**, **interpres** and **custos** the assistant |
| Shared | **nomen** instrument identity · **regiones** public datasets |

Each service's computations live in its own library, in Rust with a Python twin. The phone app
runs the same libraries in local mode.

## Status

In active development, towards a first public release. Some repositories are still private while
they are prepared to be opened.

## License

GNU Affero General Public License v3.0 only (AGPL-3.0-only). Contributions are welcome under the
[CLA](https://github.com/videres-labs/.github/blob/main/CLA.md): see
[CONTRIBUTING.md](https://github.com/videres-labs/.github/blob/main/CONTRIBUTING.md). The name
Videres and its logos are trademarks, not covered by the license: see
[TRADEMARKS.md](https://github.com/videres-labs/.github/blob/main/TRADEMARKS.md).

<p align="center"><sub>© 2026 Matteo Piacentini</sub></p>
