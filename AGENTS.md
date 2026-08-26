# AGENTS.md — GaussDB Heptadecagon

## What This Repo Is

This is an **umbrella/portal repository** for the GaussDB Heptadecagon open-source toolset. The landing page is `README.md`. The 12 actual tools (plus the `ogagila` fixture) live in their own GitHub repos under the `c2j` org and are vendored here as git submodules under `lib/`.

## Repo Structure

- `README.md` — Bilingual (中文/English) overview of all 12 tools, architecture diagrams, MCP table, CLI↔MCP coverage, quick-start.
- `AGENTS.md` — this file.
- `docs/` — architecture HTML (archify), dependency/upgrade guide, design notes.
- `lib/` — git submodules of the 12 tools + `ogagila`.

## The 12 Sub-Projects (separate repos)

All repos are at `https://github.com/c2j/{name}`:

| Repo | Language | Build | Runnable MCP |
|------|----------|-------|--------------|
| `ogsql-parser` | Rust | `cargo build --release` | 7 tools (`ogsql-mcp`) |
| `ogexplain-analyzer` | Rust | `cargo build --release` | 5 tools (`ogexplain-mcp`) |
| `metamorphosis` | Rust | `cargo build --release` | 6 tools (`metamorphosis mcp`) |
| `codeweb` | Rust | `cargo build --release` | 6 tools (`codeweb mcp`) |
| `grep-excel` | Rust | `cargo build --release` | 19 tools (`grep_excel --mcp`) |
| `WDRProbe` | Rust + TypeScript (Tauri) | Tauri build chain | none (desktop / Tauri IPC) |
| `flux-gauss` | Python + Rust | Python tooling / `fluxgauss-mcp` | 2 tools |
| `SP-Complexity-Evaluator` | Java / Spring Boot | `./mvnw clean package` | none (REST) |
| `rust-opengauss` | Rust | `cargo build -p gaussdb-mcp` | 6 tools (`gaussdb-mcp`) |
| `hepta-dbcli` | Rust | `cargo build --release -p polar-mysql --features "oracle,gaussdb"` | 7 tools (incl. `delta_diff`) |
| `astgrep` | Rust | `cargo build --release` | 4 tools (`astgrep mcp`) |
| `CodeRoughcollie` | Rust | `cargo build --workspace` | library only (`cr-mcp-server`, 6 tools, no `coderc mcp` yet) |

**Runnable MCP total: 9 servers, 62 tools** (7+5+6+6+19+2+6+7+4).

## Supporting Repository (not a tool)

| Repo | Role | Build |
|------|------|-------|
| [`ogagila`](https://github.com/c2j/ogagila) | openGauss sample database (Pagila fork) — benchmark fixture | `docker-compose up -d` |

`ogagila` is **not a developer tool** — it is an openGauss (Oracle-compatible mode) port of the [Pagila](https://github.com/devrimgunduz/pagila) sample database. It feeds `ogexplain-analyzer` with ground-truth EXPLAIN ANALYZE cases for diagnostic-accuracy evaluation (Precision/Recall/F1). Cases live in `lib/ogagila/benchmark/v1/cases/OGEXP-GT-*.json`; the evaluation harness is `lib/ogexplain-analyzer/benchmark/04-evaluate/evaluate.py` (mock mode for CI, live mode against the compiled `ogexplain` binary).

## Architecture Dependency

```
ogsql-parser (foundation AST)
  ├─ ogexplain-analyzer (consumes AST)
  ├─ metamorphosis (consumes AST)
  ├─ codeweb (consumes AST)
  ├─ astgrep (consumes AST for GaussDB/OpenGauss SQL dialect)
  └─ flux-gauss (uses ogsql-parser for validation)

rust-opengauss (native driver + MCP Server)
  └─ ogexplain-analyzer (can use driver for live EXPLAIN)

CodeRoughcollie (code review — top integration layer)
  ├─ ogexplain-analyzer (consumes ogexplain-core: 28 diagnostic rule IDs + ogsql-complexity)
  ├─ rust-opengauss (real EXPLAIN via preset connection)
  ├─ astgrep (Java + SQL security rules)
  └─ codeweb (impact analysis, phase 3)

ogagila (openGauss sample DB — benchmark fixture, not a tool)
  └─ ogexplain-analyzer (ground-truth EXPLAIN cases → P/R/F1 diagnostic-accuracy evaluation)

flux-gauss, grep-excel, WDRProbe, SP-Complexity-Evaluator, hepta-dbcli — independent
(hepta-dbcli: multi-database CLI + MCP Server for MySQL/PolarDB-X/Oracle/GaussDB — foundation-layer client, no AST dependency; ships cross-DB delta-diff)
```

Changes to `ogsql-parser` AST output can break the four downstream tools plus CodeRoughcollie. Coordinate carefully. CodeRoughcollie is the most integrated tool — it consumes from nearly every layer.

## CLI ↔ MCP (keep README in sync)

When a tool adds a CLI subcommand, check whether an MCP `#[tool]` exists. Current intentional gaps:

- **ogsql-parser**: MCP missing `validate_xml` / `validate_java`
- **hepta-dbcli**: MCP `delta_diff` is compare-only (JSON report). Incremental / checkpoint / csv·jsonl·json export / SQL patch `--apply-to` stay CLI-only
- **ogexplain-analyzer**: MCP missing `optimize` closed-loop
- **codeweb**: MCP is query-only; graph build/manage stays CLI
- **CodeRoughcollie**: `cr-mcp-server` implemented, not wired to a binary
- **WDRProbe / SP-Complexity-Evaluator**: no MCP by design

ogexplain-analyzer's own README says **25** diagnostic rules. CodeRoughcollie consumes **28** rule IDs (25 classic + 3 ANTI-*). Do not collapse these two numbers.

## Conventions

- **License**: MIT / Apache-2.0 dual (rust-opengauss, hepta-dbcli), MIT (all others)
- **README style**: Bilingual 中文/English, structured tables, architecture ASCII art
- **Primary language for docs**: Chinese with English translation below

## Working on This Repo

- Documentation changes (`README.md`, `AGENTS.md`, `docs/`). No CI, no build, no tests for the umbrella itself.
- Submodules under `lib/` are the source of truth for feature/MCP counts — prefer code (`#[tool]`, clap `Commands`) over a sub-repo's own README if they disagree.
- Commit message style: `docs: <description>`
- Push directly to `main` — no branch/PR workflow for this meta-repo
