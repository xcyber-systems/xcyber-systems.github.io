---
title: "AskSecurity: Pre-Coding Security Guardrails via MCP Without Uploading Your Code"
date: 2026-12-24
authors:
  - steve
categories:
  - AI Systems
  - AI Security
description: "A read-only MCP server that gives coding agents compact security invariants, live vulnerability advisories, and validated Semgrep rules before they write a line of code."
---

AI coding agents are great at shipping features quickly, and equally good at reproducing insecure patterns or recommending package versions affected by yesterday's CVE. Most AppSec tooling reacts *after* the code is written—and often asks you to ship your source tree to a third-party scanner.

**AskSecurity** flips that workflow around. It is a lightweight, read-only **Model Context Protocol (MCP)** server that gives coding agents compact **pre-coding security guardrails**—invariants (conditions that must hold true) paired with validated Semgrep rules to verify them—*before* they write or upgrade code, without ever uploading your source code.

<!-- more -->

---

### Who It's Built For

*   **Software engineers using coding agents** (Claude Code, Cursor, Windsurf, Codex) building or upgrading services.
*   **Security engineering agents** embedded in SSDLC and vulnerability management workflows.
*   **OffSec teams** running security code reviews backed by deterministic local Semgrep checks.

---

### How It Works

AskSecurity stays intentionally small, fast, and zero-trust:

1.  **AppSec-Filtered Threat Intelligence:** Aggregates **OSV** (full historical package coverage via on-demand lookups), **GHSA** (fresh hourly advisories), and **CISA KEV** (for active-exploitation cross-tagging). Non-code OS and hardware CVEs are filtered out so agents only see actionable application-layer risks.
2.  **Lazy, On-Demand Rule Synthesis:** Hourly polling and top-package backfills are advisory-only—no wasted LLM calls. The first time an agent asks for a package, AskSecurity synthesizes rules exclusively for `CRITICAL` and `HIGH` threats using `gemini-2.5-flash`, validates every rule with real `semgrep --validate`, and caches the result in SQLite. Version-only CVEs without a risky call site are recorded as `dependency` checks instead of noisy import-only alerts.
3.  **Compact, Transparent MCP Tools:**
    *   `get_security_invariants`: Returns language-aware static invariants (53 rules across TypeScript/JS, Python, and Go using stdlib-native patterns) alongside live package invariants and `recommended_safe_versions`, strictly packed under a default **500-token budget**.
    *   `get_validation_rules`: Fetches ready-to-run Semgrep YAML rules mapped by `rule_id` so checks execute locally in your repo or CI.
    *   `search_vulnerabilities`: Queries live advisories with real semver range matching, CWE keyword search, and explicit `coverage_warning` and truncation metadata—so an agent never mistakes missing feed coverage for a clean bill of health.

---

### Connect a Coding Agent

AskSecurity speaks stateless **Streamable HTTP** at `/mcp` (plus legacy SSE at `/sse`). You can wire it directly into your MCP client config:

```json
{
  "mcpServers": {
    "asksecurity": {
      "url": "https://asksecurity-mcp.onrender.com/mcp"
    }
  }
}
```

No auth is required for the public endpoint, and no source code leaves your machine—the agent only sends the ecosystem, package names, and high-level task intent.

---

### Try It Out

*   **Service & Overview:** [asksecurity-mcp.onrender.com](https://asksecurity-mcp.onrender.com/)
*   **Interactive Playground:** [asksecurity-mcp.onrender.com/playground](https://asksecurity-mcp.onrender.com/playground)
*   **Live Status & Metrics:** [asksecurity-mcp.onrender.com/status](https://asksecurity-mcp.onrender.com/status)
*   **Source Code:** [github.com/evets007/askSec](https://github.com/evets007/askSec)
