<div align="center">

<a href="https://readability.togeprii.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="Readability (prii) — Turn AI-generated docs and diagrams into clear, human-ready writing." src="./assets/banner-light.svg" width="880" />
  </picture>
</a>

<h3>Tired of reading AI-generated slop?</h3>

<p>
  Run <code>prii</code> on Markdown specs, articles, PRDs, reports, and linked diagrams to turn walls of text into clear, human-ready writing—from your terminal, CI pipeline, or AI coding agent.
</p>

<p>
  <a href="https://readability.togeprii.com"><img src="https://img.shields.io/badge/Website-readability.togeprii.com-1B6DE3?style=flat-square" alt="Website" /></a>
  <a href="https://readability-app.togeprii.com"><img src="https://img.shields.io/badge/Get_API_Key-readability--app.togeprii.com-F94C4E?style=flat-square" alt="Get API Key" /></a>
  <a href="https://readability.togeprii.com/docs"><img src="https://img.shields.io/badge/Docs-API_%26_CLI_Reference-2A3242?style=flat-square" alt="Docs" /></a>
  <a href="https://github.com/Togeprii/homebrew-tap"><img src="https://img.shields.io/badge/Homebrew-togeprii%2Ftap%2Fprii-FBB040?style=flat-square&logo=homebrew&logoColor=white" alt="Homebrew" /></a>
  <a href="https://github.com/Togeprii/readability-connectors"><img src="https://img.shields.io/badge/MCP-Local_%26_Remote-10B981?style=flat-square" alt="MCP Ready" /></a>
  <a href="https://readability.togeprii.com/openapi.json"><img src="https://img.shields.io/badge/OpenAPI-3.1-6366F1?style=flat-square" alt="OpenAPI 3.1" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/Docs_License-MIT-6B7280?style=flat-square" alt="MIT License" /></a>
</p>

<p>
  <strong>
    <a href="https://readability-app.togeprii.com">Get API Key &rarr;</a> &nbsp;&middot;&nbsp;
    <a href="https://readability.togeprii.com">Live Interactive Examples</a> &nbsp;&middot;&nbsp;
    <a href="https://readability.togeprii.com/docs">Full Documentation</a> &nbsp;&middot;&nbsp;
    <a href="https://readability.togeprii.com/v1/SKILL.md">Agent Skill Guide</a>
  </strong>
</p>

</div>

---

## Why Teams Use Readability

- **Cut review time in half:** Catch buried goals, 50-word run-on sentences, and undefined acronyms before a teammate ever opens your doc.
- **Let AI agents fix their own drafts:** `prii` returns exact line ranges (`line_start..line_end`) and plain fix advice so coding agents revise only flagged passages while keeping passing sections and your voice intact.
- **Audit diagrams alongside your prose:** Linked PNG and JPEG charts are checked right next to your Markdown—flagging missing legends, overlapping labels, and dead image links automatically.
- **Drop into any workflow:** Run it interactively from your terminal, gate pull requests in CI, wire it into coding agents via Local MCP or `SKILL.md`, connect chat apps via Remote MCP, or call the REST API directly.

---

## Before & After

<table>
  <tr>
    <th align="center">Before: Dense AI Draft (<code>FAIL · 9 errors</code>)</th>
    <th align="center">After: Clear Human-Ready Spec (<code>PASS · 0 errors</code>)</th>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://readability.togeprii.com">
        <img src="./assets/spec-before.webp" alt="Dense AI draft with missing opening goal, undefined acronyms, and long sentences" width="420" />
      </a>
    </td>
    <td align="center" width="50%">
      <a href="https://readability.togeprii.com">
        <img src="./assets/spec-after.webp" alt="Clean fixed spec with opening goal summary, before-and-after table, and plain-English definitions" width="420" />
      </a>
    </td>
  </tr>
</table>

<details>
  <summary><strong>See Diagram Audit Example (Before &rarr; After)</strong></summary>
  <br />
  <table>
    <tr>
      <th align="center">Before: Cramped Labels &amp; Missing Legend</th>
      <th align="center">After: Spaced Nodes &amp; Full Color/Line Legend</th>
    </tr>
    <tr>
      <td align="center" width="50%">
        <img src="./assets/diagram-before.webp" alt="Architecture diagram with cramped labels and missing legend" width="420" />
      </td>
      <td align="center" width="50%">
        <img src="./assets/diagram-after.webp" alt="Clean architecture diagram with spaced nodes and full legend" width="420" />
      </td>
    </tr>
  </table>
</details>

> Explore the interactive before-and-after walkthrough at **[readability.togeprii.com](https://readability.togeprii.com)**.

---

## What `prii` Checks

Every audit runs across three layers and reports `Flow & Structure` issues first, followed by `Clear Prose` and `Diagrams & Charts`.

| Pillar | Codes | What It Catches |
| :--- | :--- | :--- |
| **Flow & Structure** | `[ERR-F*]` / `[WARN-F*]` | Missing opening purpose or goal, design jumps with no before-vs-after bridge, sections disconnected from stated goals, dense multi-item prose that belongs in a table, and 3+ column tables missing a reading guide. |
| **Clear Prose** | `[ERR-P*]` / `[WARN-P*]` | Hard reading grades, long run-on sentences, undefined jargon and acronyms, vague claims, awkward phrasing, and paragraphs overloaded with inline code formatting. |
| **Diagrams & Charts** | `[ERR-C*]` / `[WARN-C*]` | Missing diagram legends, dead or invalid PNG/JPEG links, and cramped or colliding chart labels. |

**Supported document profiles (`--profile`):** `auto` (default), `spec`, `prd`, `guide`, `report`, `article`, `essay`, `script`, and `story`.

---

## Quick Start & API Key Setup

### 1. Get Your API Key

Generate an API key (`rdb_live_...`) in the Readability Console at **[readability-app.togeprii.com](https://readability-app.togeprii.com)**.

### 2. Install the `prii` CLI

Install on macOS (Apple Silicon) or Linux (x86-64) via our public Homebrew tap ([`Togeprii/homebrew-tap`](https://github.com/Togeprii/homebrew-tap)):

```bash
brew install togeprii/tap/prii
```

<details>
  <summary>Optional: Verify release signatures out-of-band with Minisign</summary>

  ```bash
  curl -fsSLO https://readability.togeprii.com/minisign.pub
  minisign -Vm SHA256SUMS -p minisign.pub
  ```

  Pinned public key ID: `7051C426B5B22944` ([`https://readability.togeprii.com/minisign.pub`](https://readability.togeprii.com/minisign.pub)).
</details>

### 3. Add Your API Key

Choose either guided local setup (ideal for laptops and local AI agents) or an environment variable (ideal for CI and scripts).

#### Option A: Guided Setup (`prii setup`)

```bash
prii setup
```

`prii setup` prompts for your `rdb_live_...` API key, saves it locally with `0600` permissions, downloads and verifies [`/v1/SKILL.md`](https://readability.togeprii.com/v1/SKILL.md) against its pinned SHA-256 digest, registers the Local MCP server, and confirms your key with `prii whoami`.

#### Option B: Environment Variable (`READABILITY_API_KEY`)

```bash
export READABILITY_API_KEY="rdb_live_your_key_here"
prii whoami
```

Both the CLI and Local MCP bridge read `READABILITY_API_KEY` automatically when set, keeping raw keys out of shared repository files.

### 4. Run Your First Audit

```bash
# Validate local Markdown and linked image paths before sending
prii audit docs/design.md --dry-run

# Run a full audit (streams live progress to stderr, report to stdout)
prii audit docs/design.md

# Pick a specific profile or output format
prii audit docs/post.md --profile article --format md
prii audit docs/design.md --profile spec --format json --strict
```

---

## Connect to AI Coding Agents & Chat Apps

### Local MCP Server (`prii mcp`)

Wire the read-safe stdio MCP server into your coding agent config so agents automatically audit and polish Markdown drafts inside your workspace root:

```json
{
  "mcpServers": {
    "prii": {
      "command": "prii",
      "args": ["mcp", "--workspace-root", "."]
    }
  }
}
```

The Local MCP server uses your key from `prii setup` or `READABILITY_API_KEY` and exposes `readability_audit` (`path`, `profile`, `strict`, `dry_run`, `accept_terms`).

### Remote MCP (`POST /mcp`)

Connect compatible AI chat apps over stateless Streamable HTTP with OAuth 2.1 (`PKCE S256`):

- **Remote MCP Endpoint:** `https://readability-api.togeprii.com/mcp`
- **Connector manifests & packages:** [`Togeprii/readability-connectors`](https://github.com/Togeprii/readability-connectors)
- **Tools:** `readability_audit` and `readability_balance`

### Agent Skill Guide (`SKILL.md`)

Drop our verified `SKILL.md` into your agent so it follows the clean audit-and-revise loop automatically:

```bash
curl -fsSLO https://readability.togeprii.com/v1.0.0/SKILL.md
curl -fsSLO https://readability.togeprii.com/v1.0.0/SKILL.md.sha256
sha256sum -c SKILL.md.sha256
```

---

## Direct REST API (`curl`)

Base URL: `https://readability-api.togeprii.com` · OpenAPI 3.1 Schema: [`readability.togeprii.com/openapi.json`](https://readability.togeprii.com/openapi.json)

### Verify Your Key (`GET /v1/whoami`)

```bash
curl -sS https://readability-api.togeprii.com/v1/whoami \
  -H "Authorization: Bearer $READABILITY_API_KEY"
```

### Run an Audit (`POST /v1/audit`)

```bash
curl -sS -X POST https://readability-api.togeprii.com/v1/audit \
  -H "Authorization: Bearer $READABILITY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "profile": "spec",
    "document": {
      "markdown_text": "# Cache Design\n\nThis spec describes how pods cache hot keys locally to cut read latency.\n"
    }
  }'
```

For documents with linked local PNG/JPEG diagrams (up to `10` images, `5 MiB` each, `25 MiB` total body), send `multipart/form-data` as shown in the [API Reference](https://readability.togeprii.com/docs#audit-api).

---

## CLI Exit Codes

| Exit Code | Meaning | Action |
| :---: | :--- | :--- |
| `0` | Audit `PASS`, setup complete, valid `--dry-run`, or valid `whoami` | Done. |
| `1` | Audit `FAIL` (errors found, or warnings when `--strict` is set) | Revise the reported `line_start..line_end` spans and re-run. |
| `2` | Invalid input, path escape, checksum mismatch, or auth/limit error | Fix input or key settings before re-running. |
| `3` | Network error, timeout, or temporary server error | Surface `X-Request-Id` before retrying. |

---

## Links & Ecosystem

- **Product & Interactive Examples:** [https://readability.togeprii.com](https://readability.togeprii.com)
- **Console & API Keys:** [https://readability-app.togeprii.com](https://readability-app.togeprii.com)
- **API & CLI Reference:** [https://readability.togeprii.com/docs](https://readability.togeprii.com/docs)
- **Homebrew Tap:** [`Togeprii/homebrew-tap`](https://github.com/Togeprii/homebrew-tap)
- **Remote MCP Connectors:** [`Togeprii/readability-connectors`](https://github.com/Togeprii/readability-connectors)
- **Machine-Readable Docs:** [`/openapi.json`](https://readability.togeprii.com/openapi.json) · [`/v1/SKILL.md`](https://readability.togeprii.com/v1/SKILL.md) · [`/llms.txt`](https://readability.togeprii.com/llms.txt)
- **Legal & Privacy:** [Privacy Policy](https://readability.togeprii.com/privacy) · [Terms of Service](https://readability.togeprii.com/terms)

---

<div align="center">
  <sub>&copy; 2026 YGGD LLC &middot; <a href="https://readability.togeprii.com">Readability by Togeprii</a></sub>
</div>
