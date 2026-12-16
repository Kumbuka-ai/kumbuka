<!--
Copyright (c) 2026 JBAConsult - Architekturberatung Johannes Bayer-Albert
SPDX-License-Identifier: AGPL-3.0-only
This file is part of Kumbuka and is licensed under the GNU Affero
General Public License v3.0 only. See the LICENSE file in the
repository root for the full licence text.
-->

# Contributing to kumbuka

Thanks for your interest in kumbuka. Contributions — issues, docs, and code — are
welcome. This repository (`kumbuka`) is the project front door and documentation;
the code lives in the per-repo projects linked below.

## Where the code lives

| Repo | What it is | Dev setup |
|---|---|---|
| [`kumbuka-server`](https://github.com/kumbuka-ai/kumbuka-server) | REST management service: scopes, members, settings and the tenancy directory | See its README |
| [`kumbuka-memory`](https://github.com/kumbuka-ai/kumbuka-memory) | Memory service: curated rules, decisions and conventions, over REST and MCP | See its README |
| [`kumbuka-dispatch`](https://github.com/kumbuka-ai/kumbuka-dispatch) | Dispatch service: commissioned work and its returns, over REST and MCP | See its README |
| [`kumbuka-worklist`](https://github.com/kumbuka-ai/kumbuka-worklist) | Worklist service: the inventory of what is to be done, over REST and MCP | See its README |
| [`kumbuka-documents`](https://github.com/kumbuka-ai/kumbuka-documents) | Documents service: documents filed in the folders of a scope | See its README |
| [`kumbuka`](https://github.com/kumbuka-ai/kumbuka) | This repo — public docs | Edit Markdown; preview locally |

Each code repo documents its own build, run, and test workflow. Start there for
environment setup.

## How to contribute

1. **Open an issue first** for anything non-trivial, so we can agree on the
   approach before you invest time.
2. **Fork and branch** from the default branch. Keep changes focused; one logical
   change per pull request.
3. **Match the surrounding code and docs.** Follow existing structure,
   conventions, and the calm, precise documentation voice. Artifacts are in
   **English**.
4. **Write clear commits.** Explain the *why*, not just the *what*.
5. **Keep docs honest.** Where something is undecided, mark it **TBD** rather
   than inventing an answer. Don't overclaim maturity —
   the project is pre-beta.
6. **Open a pull request** describing the change and linking the issue. Be ready
   to iterate in review.

For security issues, **do not** open a public issue — follow
[SECURITY.md](SECURITY.md).

## Contributor License Agreement (CLA)

kumbuka is licensed **AGPL-3.0**. Contributions require agreeing to
the **kumbuka Individual Contributor License Agreement (ICLA), v1.0** — the full
text is in **[CLA.md](CLA.md)**.

In plain terms (the agreement itself governs):

- It is a **license, not an assignment** — you keep all copyright in your
  contributions and may use them elsewhere however you like.
- You grant the project a broad copyright and patent license, **including the
  right to relicense** your contribution under the AGPL *and* under separate
  proprietary terms.
- You confirm you are entitled to grant this (e.g. you have your employer's
  permission where relevant) and that your contribution is your original work.

**How acceptance works:** you accept the ICLA electronically and submit your pull
request. Acceptance is recorded by our CLA management tool, which gates merges.

> **Note on tooling and entity contributions:** the automated
> CLA tool may not yet be wired into this repository — if it isn't, a maintainer
> will coordinate sign-off before merge; opening a PR is still welcome. The ICLA
> covers **individual** contributors; contributions made on behalf of an
> **organization** are handled by a separate **corporate CLA (CCLA)**, which is
> referenced by the ICLA but **not yet published**. Questions: <legal@kumbuka.ai>.

## Documentation conventions

- **English** artifacts.
- **Append-only** canonical docs with explicit ratification — decisions are
  recorded, not silently changed; supersessions are noted.
- **Link, don't duplicate.** Point at the canonical source rather than copying it.
- **Plan first** for substantial work: propose the approach and get agreement
  before large changes.
