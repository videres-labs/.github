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

## Developer Certificate of Origin

Every commit must be signed off: by adding a `Signed-off-by` line you certify the
[Developer Certificate of Origin](https://developercertificate.org/), that you wrote the change
or have the right to submit it under the repository's license (Apache-2.0).

    git commit -s -m "Prices: ..."

A pull request whose commits aren't signed off can't be merged.

## Code of conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
