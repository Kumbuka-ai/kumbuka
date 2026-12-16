<!--
Copyright (c) 2026 JBAConsult - Architekturberatung Johannes Bayer-Albert
SPDX-License-Identifier: AGPL-3.0-only
This file is part of Kumbuka and is licensed under the GNU Affero
General Public License v3.0 only. See the LICENSE file in the
repository root for the full licence text.
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kumbuka-ai/kumbuka-designsystem/main/assets/brand/kumbuka-logo-white.svg">
    <img src="https://raw.githubusercontent.com/Kumbuka-ai/kumbuka-designsystem/main/assets/brand/kumbuka-logo-navy.svg" alt="kumbuka.ai" width="200">
  </picture>
</p>

<h1 align="center">kumbuka</h1>

<p align="center">
  <b>Governed, auditable work with AI assistants — on infrastructure you control.</b><br>
  The front door of the Kumbuka project: what it is, how its services fit together, and its documentation site.
</p>

<p align="center">
  <a href="https://github.com/Kumbuka-ai/kumbuka/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Kumbuka-ai/kumbuka/ci.yml?branch=main&style=flat-square&label=CI&color=FF5B1F" alt="CI"></a>
  <a href="https://docs.kumbuka.ai/en/"><img src="https://img.shields.io/badge/docs-docs.kumbuka.ai-FF5B1F?style=flat-square" alt="Documentation"></a>
  <a href="https://modelcontextprotocol.io"><img src="https://img.shields.io/badge/MCP-Streamable%20HTTP-15233F?style=flat-square&logoColor=white" alt="MCP: Streamable HTTP"></a>
  <a href="https://starlight.astro.build"><img src="https://img.shields.io/badge/Astro%20Starlight-0.34-15233F?style=flat-square&logo=astro&logoColor=white" alt="Astro Starlight 0.34"></a>
  <a href="#private-memory-stays-private"><img src="https://img.shields.io/badge/private%20memory-author%20only-15233F?style=flat-square&labelColor=FF5B1F" alt="Private memory: author only"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-FF5B1F?style=flat-square" alt="License: AGPL-3.0"></a>
  <img src="https://img.shields.io/badge/status-pre--beta-C07B1E?style=flat-square" alt="Status: pre-beta">
</p>

<p align="center">
  <a href="#why">Why</a> ·
  <a href="#the-services">Services</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="#part-of-kumbuka">Repositories</a> ·
  <a href="#license">License</a>
</p>

> [!NOTE]
> **Status: pre-beta.** Kumbuka is in active development. The services and their
> data model are taking shape one release at a time; expect rough edges and
> breaking changes.

*kumbuka* is Swahili — the imperative **"remember!"**. The project lives at
[kumbuka.ai](https://kumbuka.ai).

## Why

AI assistants and agents do real work now, and that work leaves a result but
rarely a record. Once an assistant has changed something, the questions that
matter later are hard to answer: **who asked for it, under which rule, what came
back, and who accepted it.** A session transcript ends with the session; a
finished file does not say which request produced it. For a team that has to
answer for its work — to a customer, an auditor or itself — that is the gap.

Kumbuka closes it with three properties, in this order:

- **Governance.** The rules a team has settled, the work it commissions and the
  inventory of what it intends to do are held as typed, individually addressed
  objects that the team curates — not as prompts scattered over chat history.
  Assistants read them over the **Model Context Protocol (MCP)** at the start of
  the work, so the same rules apply in every session.
- **Auditability.** Commissioned work is a durable exchange: one party states a
  task, another takes it up and answers, and accepting the answer is an act of
  its own. Every change to it is appended, never rewritten, with who made it, by
  which permission and through which path. Months later it is still readable
  who asked what, who answered, and what was accepted.
- **Sovereignty.** Each service is open source, runs against your own
  PostgreSQL and your own OpenID Connect provider, and keeps its data in a schema
  of its own. Tenants are separated by row-level security, and a member's
  private memory is theirs alone. Your data stays where you put it.

Memory is the mechanism, not the category: Kumbuka is deliberately **not** a
document store or a retrieval index, and it does not watch what people do. It
holds *curated* content that someone wrote down and the team stands behind; your
documents and source code stay in their own systems.

## Highlights

| | |
|---|---|
| **Addressable objects** | Every rule, task and work item has an address of its own and is read, changed and related one by one. |
| **One service per concern** | Memory, Dispatch, Worklist and Documents each live in their own repository, with their own schema, role and release. |
| **REST and MCP** | Each service answers the same verbs over a REST interface under `/api` and an MCP endpoint at `/mcp`. |
| **Append-only trail** | Dispatch records every act on a task with its author, permission and path; nothing is overwritten. |
| **Fail-closed tenancy** | Row-level security on the tenant axis: a request not bound to a tenant sees no rows, not all of them. |
| **Private memory stays private** | Entries in a private scope are visible only to their author; the operator's database roles hold no privilege on the memory schema. |
| **Connect by URL** | MCP clients sign in through an OAuth 2.1 server that speaks Client ID Metadata Documents — no client id or secret to copy. |

## The services

| Service | What it holds |
|---|---|
| **Memory** | The curated rules a team has settled — decisions, conventions, constraints, definitions, open questions and status — typed, scoped, tagged and authored, and read by the assistant at the start of the work. |
| **Dispatch** | Work commissioned and returned: a task is stated, taken up, answered and accepted, and the commission freezes when it is sent, so the record of who asked what stays exactly as it was. |
| **Worklist** | The inventory of what is to be done and in what order: items that are created, characterised, planned, worked and closed. An item stays plannable until it is closed; its content freezes when it is submitted and is corrected from then on by an addendum beside it. |
| **Documents** | The documents that say what currently holds, kept in folders of a scope and created, read, edited and listed over the same interfaces. |

Each service is a product of its own: its own repository, its own schema and
database role in PostgreSQL, its own migrations and its own release. Each
validates the caller's token itself and relies on no predecessor having checked
it. The management core in [`kumbuka-server`](https://github.com/Kumbuka-ai/kumbuka-server)
holds what they share: scopes, teams, users, tags and settings.

### Private memory stays private

A member's private scope is theirs alone. The memory service applies the rule in
the statement that reads the rows — a private entry is visible only to its
author — so no page, query or digest can carry someone else's private entry.
Below that, the provider's operator roles hold no privilege on the memory schema
at all; the service's test suite asserts that absence and also observes it going
red when the privilege is granted. Both are in
[`kumbuka-memory`](https://github.com/Kumbuka-ai/kumbuka-memory). The
documentation describes the guarantee in
[Security & privacy](https://docs.kumbuka.ai/en/operations/security/).

### Tenant separation

Each service keeps its own schema and its own database role. Tenants are
separated by **row-level security** on the tenant axis, and the policy fails
closed. The runtime role of a service owns nothing, carries neither superuser
nor `BYPASSRLS`, and holds only the privileges its migrations enumerate, so it
cannot switch the policy off.

## How it works

Sign-in runs through [`cimd-proxy`](https://github.com/Kumbuka-ai/cimd-proxy), an
OAuth 2.1 authorization server in front of the identity provider. Outward it
speaks **Client ID Metadata Documents**: an MCP client identifies itself by a URL
it controls, so the endpoint URL is all a client needs. Inward it federates the
sign-in to **Keycloak**, which issues the token.

The hosted deployment puts one entry point in front of the services: a router
that reads the service named in an address and forwards the call over REST,
with the token unchanged, to the service that owns it. From outside it is one
resource with one audience — one sign-in, one token, every service — and one MCP
connector carries the tools of every service, named `<service>_<verb>`:
`memory_query`, `dispatch_claim`, `worklist_create` and so on. Without the
router, each service is addressed directly at its own `/api` and `/mcp`.

```mermaid
flowchart TD
    C["AI assistant or agent (any MCP client)"]
    O["Operator browser"]
    E["Edge: Caddy (validates no token)"]
    X["cimd-proxy: OAuth 2.1, Client ID Metadata Documents"]
    K["Keycloak: identity provider, issues the token"]
    R["Entry point: router and management core"]

    subgraph services["Services (each validates the token itself)"]
      M["Memory"]
      D["Dispatch"]
      W["Worklist"]
    end

    OC["Operator console (IP allow-list)"]
    P[("PostgreSQL: one schema and one role per service")]

    C -- "1. sign-in" --> E
    E -- "auth host" --> X
    X -- "federates sign-in" --> K
    C -- "2. MCP or REST with bearer token" --> E
    E -- "/mcp, /api" --> R
    R -- "REST, token unchanged" --> M
    R -- "REST, token unchanged" --> D
    R -- "REST, token unchanged" --> W
    O --> E
    E -- "ops host" --> OC
    R --> P
    M --> P
    D --> P
    W --> P
    K --> P
    OC --> P
```

## Quick start

**Connect an assistant.** Kumbuka is reached by AI clients as a custom MCP
connector. In claude.ai you add the endpoint URL under **Settings → Connectors**
and sign in once through the OAuth flow; the assistant can then call the
services' tools on your behalf, including your own private memory scope. The
steps are in [Connecting an assistant](https://docs.kumbuka.ai/en/get-started/connecting-an-assistant/).

**Build and run a service.** There is no single self-host package for the
services today, and this README does not pretend otherwise. Each service
repository documents its configuration (database, roles, OIDC issuer and
audience), its build and its test suite. The suites need Docker: they start their
own PostgreSQL, and Keycloak where a service needs one, through Testcontainers.

| Repository | Start with |
|---|---|
| [`kumbuka-memory`](https://github.com/Kumbuka-ai/kumbuka-memory) | configuration, build, container image |
| [`kumbuka-dispatch`](https://github.com/Kumbuka-ai/kumbuka-dispatch) | configuration, build and test, the communication protocol |
| [`kumbuka-worklist`](https://github.com/Kumbuka-ai/kumbuka-worklist) | configuration, build and test, the admin surface of a scope |
| [`kumbuka-documents`](https://github.com/Kumbuka-ai/kumbuka-documents) | the four calls, build and test |
| [`cimd-proxy`](https://github.com/Kumbuka-ai/cimd-proxy) | quick start and configuration of the authorization server |

## Documentation

This repository is also the source of the documentation site
**[docs.kumbuka.ai](https://docs.kumbuka.ai/en/)**, built with
[Astro Starlight](https://starlight.astro.build) in German (served at `/`) and
English (served at `/en/`).

> [!IMPORTANT]
> The site still describes the earlier memory-only stack in places — its tool
> names and quick start among them. Where the site and this README disagree on
> which services exist and how they are reached, this README is current.

<details>
<summary>Working on the documentation site</summary>

Requirements: Node.js 20 or later (CI builds with 22) and pnpm 9.12.3, the
version pinned in `package.json`.

```sh
pnpm install --frozen-lockfile
pnpm dev        # local server with live reload
pnpm build      # production build into dist/, fails on a broken internal link
pnpm preview    # serve the production build
```

The pages live under `src/content/docs/`: German at the root, English under
`en/`, with untranslated pages falling back to German. Mermaid code fences
render as diagrams.

CI ([`ci.yml`](.github/workflows/ci.yml)) runs three jobs on every pull request
and every push to `main`:

| Job | What it checks |
|---|---|
| Build docs site | `pnpm run build`; `starlight-links-validator` fails it on a broken internal link or a missing heading anchor |
| Check Markdown links | external links of the Markdown files with lychee, report only |
| Lint Markdown style | `markdownlint-cli2` on the root Markdown files, configured in `.markdownlint.json` |

</details>

<details>
<summary>Repository layout</summary>

```text
src/
  content/docs/         the documentation pages (German at the root, English under en/)
  assets/               the logo used by the site
  styles/brand.css      the site's brand styles
public/                 static files served as they are (favicon)
assets/brand/           brand marks and lockups
astro.config.mjs        site configuration, locales and sidebar
.github/workflows/      CI
```

</details>

## Part of Kumbuka

| Repository | What it is |
|---|---|
| [kumbuka](https://github.com/Kumbuka-ai/kumbuka) **(this repository)** | Start here: what Kumbuka is, its concepts and documentation |
| [kumbuka-server](https://github.com/Kumbuka-ai/kumbuka-server) | The core management service: scopes, members, settings and the tenancy directory |
| [kumbuka-memory](https://github.com/Kumbuka-ai/kumbuka-memory) | Memory service: curated rules, decisions and conventions |
| [kumbuka-dispatch](https://github.com/Kumbuka-ai/kumbuka-dispatch) | Dispatch service: commissioned work and its returns |
| [kumbuka-worklist](https://github.com/Kumbuka-ai/kumbuka-worklist) | Worklist service: the inventory of what is to be done |
| [kumbuka-documents](https://github.com/Kumbuka-ai/kumbuka-documents) | Documents service: documents filed in the folders of a scope |
| [kumbuka-guards](https://github.com/Kumbuka-ai/kumbuka-guards) | Conformance kit: one set of guards run against every service |
| [kumbuka-designsystem](https://github.com/Kumbuka-ai/kumbuka-designsystem) | Design tokens, components and rules for the Kumbuka interfaces |
| [cimd-proxy](https://github.com/Kumbuka-ai/cimd-proxy) | OAuth 2.1 server that lets MCP clients connect by URL alone |
| [workflows](https://github.com/Kumbuka-ai/workflows) | Shared CI security gates as reusable GitHub workflows |

## Contributing

Contributions are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md);
contributions are accepted under the [Contributor License Agreement](CLA.md). To
report a security issue, see [SECURITY.md](SECURITY.md) — please do not open a
public issue for vulnerabilities.

## License

This repository — the overview and the documentation site — is published under
the [GNU Affero General Public License v3.0 only](LICENSE) (`AGPL-3.0-only`).
Each code repository carries its own licence: the services and the conformance
kit are published under the AGPL-3.0 as well, `cimd-proxy` under Apache-2.0 and
`kumbuka-designsystem` under MIT — see the `LICENSE` file of each.

© 2026 JBAConsult - Architekturberatung Johannes Bayer-Albert
