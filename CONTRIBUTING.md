# Contributing to PortfoliAI

Thank you for helping. PortfoliAI is a set of services and two frontends that anyone runs on
their own machine; [forum](https://github.com/portfoliai-labs/forum) holds what they share: the
development stack, the service template, the shared libraries and the documentation.

## Before you start

- Read forum's [docs/conventions.md](https://github.com/portfoliai-labs/forum/blob/main/docs/conventions.md)
  (contracts, errors, events, data, types) and
  [docs/service-map.md](https://github.com/portfoliai-labs/forum/blob/main/docs/service-map.md)
  (what each service owns). Each repository's `CLAUDE.md` describes its own layout.
- For anything larger than a fix, open an issue first, so the design can be agreed before the work.
- A new data source must be one whose terms allow what the platform does with it: see
  [docs/data-sources.md](https://github.com/portfoliai-labs/forum/blob/main/docs/data-sources.md).
  Sources that forbid automated access aren't accepted, and nothing may work around a site's
  protection.

## Making a change

1. Branch from `dev`; open the pull request against `dev`.
2. Code, comments and commit messages in English.
3. Keep each service's checks green: `make typecheck` (pyright, strict) and `make test`; for a
   `.proto` change also `make proto`, `make proto-lint` and `make proto-breaking`.
4. Constants live in the service's `constants/` package; every layer depends on `ports/` only
   (forum's conventions, "Layers").
5. No secrets in commits: they go in `etc/<env>/secrets.env`, which git ignores.

## Contributor License Agreement (CLA)

Every contribution needs the [CLA](CLA.md): you keep the rights on what you write, and you give
the maintainer the right to distribute it with the project and to license it under other terms.
The repositories are published under the GNU Affero General Public License v3.0 only
(AGPL-3.0-only).

By opening a pull request you confirm that you have read the CLA and agree to it. A pull request
without that confirmation can't be merged.

## Code of conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
