![HKEx Filing Scraper — HKEx filings, live for AI agents, and nine databases to keep them](https://raw.githubusercontent.com/simonmak-ascent/hkex-filing-scraper/main/docs/assets/banner.svg)

# HKEx Filing Scraper — Docs

An open-source Python tool that scrapes 25+ years of Hong Kong Stock Exchange (HKEx)
regulatory filings and ingests them into **any of nine databases** — with full-text and table
extraction, chunk-level coverage, optional graph linking, and a **hosted MCP gateway** so AI
agents can query HKEx live.

[[Live-MCP-Gateway|Try the hosted endpoint]]{ .md-button .md-button--primary }
[[Getting-Started|Getting started]]{ .md-button }
[[AI-Agent-Support|AI agent support]]{ .md-button }
[GitHub](https://github.com/simonmak-ascent/hkex-filing-scraper){ .md-button }

## Start here

- [[Whats-New|What's new]]
- [[Getting-Started|Getting started]]
- [[Sinks|Database sinks (support matrix)]]
- [[Configuration|Configuration reference]]
- [[CLI|CLI reference]]
- [[MCP|MCP server]]
- [[Live-MCP-Gateway|Live MCP gateway]] — the hosted, no-install endpoint, with search filters and facet browsing
- [[AI-Agent-Support|AI agent support]]
- [Try it locally (`examples/`)](https://github.com/simonmak-ascent/hkex-filing-scraper/tree/main/examples)

## Vendors & integrations

- **Databases** — nine first-class destinations; see the [[Sinks|support matrix]].
- **AI clients** — ready-made configuration for [[AI-Agent-Support|Claude, ChatGPT, Cursor, VS Code/Copilot, Gemini, opencode, Manus, and Perplexity]].
- **Available on** — [PyPI](https://pypi.org/project/hkex-filing-scraper/) · [Glama](https://glama.ai/mcp/servers/simonmak-ascent/hkex-filing-scraper) · [MCP Registry](https://registry.modelcontextprotocol.io/).

## Per-sink guides

Every sink is a first-class destination. Rows are in the documented popularity order.

- `postgres` — [[PostgreSQL]]
- `mysql` — [[MySQL-and-MariaDB|MySQL and MariaDB]]
- `sqlite` — [[SQLite]]
- `mongodb` — [[MongoDB]]
- `mariadb` — [[MySQL-and-MariaDB|MySQL and MariaDB]]
- `neo4j` — [[Neo4j]]
- `clickhouse` — [[ClickHouse]]
- `duckdb` — [[DuckDB]]
- `surrealdb` — [[SurrealDB]]

## Operations

- [[Architecture]]
- [[Troubleshooting]]
- [[Testing]]
- [[De-risking|De-risking register]]
- [[Legal|Legal & Terms of Use]]

## Releasing

- [[Releasing|How to make a release]]
- [[Release-Automation|Release automation reference]]
- [[Upgrading]]

## Decisions

- [[ADR-0001-Versioning|ADR 0001 — Versioning and release automation]]
- [[ADR-0002-Multi-Sink|ADR 0002 — Multi-sink architecture]]
- [[ADR-0003-Support-Policy|ADR 0003 — Sink support policy]]
- [[ADR-0004-Publish-To-PyPI|ADR 0004 — Publish to PyPI]]

## Project

- [[Style|Documentation style guide]]
- [README](https://github.com/simonmak-ascent/hkex-filing-scraper#readme)
- [Contributing](https://github.com/simonmak-ascent/hkex-filing-scraper/blob/main/CONTRIBUTING.md)
- [Changelog](https://github.com/simonmak-ascent/hkex-filing-scraper/blob/main/CHANGELOG.md)
