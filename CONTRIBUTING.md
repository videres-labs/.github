# Contributing to Videres

Thank you for helping. Two repositories are open:
[tabella](https://github.com/videres-labs/tabella), the app (Flutter: phone and desktop), and
[officina](https://github.com/videres-labs/officina), the libraries that compute its figures (each
in Rust with a Python twin). Each one's README says how to build, test and run it; its
`.claude/rules/` describe its layout and conventions.

## Before you start

- For anything larger than a fix, open an issue first, so the design can be agreed before the work.
- A figure is computed by a library, not in the app: a new calculation goes into officina (both
  implementations, with its cases), and tabella calls it.
- A new data source must be one whose terms allow what the app does with it: sources that forbid
  automated access aren't accepted, and nothing may work around a site's protection. Cases and
  fixtures hold no source's market data: synthetic prices only.

## Making a change

1. Branch from `dev`; open the pull request against `dev`.
2. Code, comments and commit messages in English.
3. Keep the checks green: in tabella `flutter analyze` and `flutter test`; in officina
   `make typecheck`, `make test`, and for a library you changed its parity and contract
   (`make test lib=<library>`).
4. A change to a library's contract or behaviour comes with its cases; one that changes a figure
   says why in the pull request.
5. No secrets in commits: tabella's `env/*.json` are ignored, the `.example` files are the
   templates.

## Contributor License Agreement (CLA)

Every contribution needs the [CLA](CLA.md): you keep the rights on what you write, and you give
the maintainer the right to distribute it with the project and to license it under other terms.
The repositories are published under the GNU Affero General Public License v3.0 only
(AGPL-3.0-only).

By opening a pull request you confirm that you have read the CLA and agree to it. A pull request
without that confirmation can't be merged.

## Code of conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
