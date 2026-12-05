# PortfoliAI

A personal-finance and investment platform you run yourself: portfolios and their performance,
bank and on-chain wallets, real estate, taxes (Italy's first), reports and an AI assistant over
your own data. Everything runs on your machine, with no third-party account required: the
authentication, the database, the object storage and the email all run in the development stack.

## How it is built

Small Python services speaking gRPC behind one public API, and two frontends:

- **[forum](https://github.com/portfoliai-labs/forum)**: the stack (`docker compose`), the service
  template, the shared libraries and the documentation; start here.
- **ianus**: the public API; **civis** users; **tessera** plans; **nucleo** portfolios;
  **mercurius** market data; **census** instruments' profiles; **arca** wallets and banks;
  **catena** and **mercatura** on-chain; **praedium** real estate; **scriba** reports; **acta**
  the journal; **nuntius** news; **praeco** notifications; **colloquium** advisors' chat;
  **augur**, **interpres** and **custos** the AI assistant.
- **atrium**, the web app (Next.js), and **tabella**, the mobile app (Flutter).

## Data

Market data comes from public sources (central banks, ESMA's FIRDS, the SEC, GLEIF, OpenFIGI)
and from sources you enable under your own terms (Yahoo Finance, EODHD and others allow
personal use, or need your own key). What each one allows is in forum's
[docs/data-sources.md](https://github.com/portfoliai-labs/forum/blob/main/docs/data-sources.md).

## License

GNU Affero General Public License v3.0 only (AGPL-3.0-only). Contributions are welcome under the
[CLA](https://github.com/portfoliai-labs/.github/blob/main/CLA.md): see [CONTRIBUTING.md](https://github.com/portfoliai-labs/.github/blob/main/CONTRIBUTING.md)
and the [security policy](https://github.com/portfoliai-labs/.github/blob/main/SECURITY.md).
The name Tanaquil and its logos are trademarks, not covered by the license: see
[TRADEMARKS.md](https://github.com/portfoliai-labs/.github/blob/main/TRADEMARKS.md).
