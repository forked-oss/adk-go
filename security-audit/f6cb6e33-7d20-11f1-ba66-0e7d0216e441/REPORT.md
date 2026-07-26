# Security Audit Report

## 1. Repository, Target Revision, and Freshness

| Field | Value |
|-------|-------|
| Repository | https://github.com/forked-oss/adk-go |
| Audited revision | `81a63d8feb7d713b1731f0c740d95574eb64dafa` |
| Target freshness | **fresh** (fetched `origin/main` at audit start) |
| Audit run | `f6cb6e33-7d20-11f1-ba66-0e7d0216e441` |
| Audit date | 2026-07-26 |

## 2. Scope and Assumptions

**In scope:** Production-reachable Go library code, HTTP servers (`adkrest`, A2A, Agent Engine), CLI launchers, triggers, session/artifact services, skill tools, MCP integration.

**Out of scope:** Third-party dependency source code (advisory-only review), operator-only deploy CLI paths without network exposure, example agents unless shipped as defaults.

**Assumptions:** Operators may deploy behind Cloud Run IAM or API gateway; findings apply when endpoints are network-reachable without perimeter auth.

## 3. Repository Inventory

| Category | Details |
|----------|---------|
| Language | Go 1.25 (~345 `.go` files) |
| Manifests | `go.mod`, `go.sum`, `.github/dependabot.yml` |
| Build | `go test`, nightly `govulncheck` CI |
| HTTP framework | gorilla/mux, gorilla/websocket |
| Database | GORM + SQLite (session) |
| Entry points | `cmd/adkgo`, `cmd/internal/adkcli`, launchers (`web`, `prod`, `full`, `agentengine`) |
| HTTP surfaces | REST `/run`, `/run_sse`, `/run_live`, sessions, artifacts, debug, A2A, PubSub/Eventarc triggers |
| Services | Session (in-memory/GORM/Vertex), Artifact (in-memory/GCS), Memory, Debug telemetry |

## 4. Functional and Security Architecture

ADK Go is a library-first agent framework. The `adkrest` package exposes a full agent execution API. Security is delegated to deployment infrastructure; no application-layer authentication middleware exists in the HTTP stack (`server/adkrest/handler.go:45-54`). Session and artifact access use URL path parameters (`app_name`, `user_id`, `session_id`) without caller identity binding.

## 5. Review Policy

| Item | Status |
|------|--------|
| `SECURITY.md` | Not present |
| Accepted risks | Implicit: perimeter auth via Cloud Run IAM / API gateway |
| Documented exclusions | Skill path traversal mitigated at `tool/skilltoolset/skill/filesystem_source.go:115-133` |
| CI | `govulncheck` nightly, pinned GitHub Actions, Dependabot |

## 6. Threat Model

**Intended use:** Agent development and deployment on GCP (Cloud Run, Agent Engine).

**Protected assets:** Session state, artifacts, LLM prompts/tool I/O (debug telemetry), agent execution budget.

**Attacker roles:** Unauthenticated network client when server is exposed; insider with config write access for MCP YAML.

**Entry points:** REST API, A2A JSON-RPC, WebSocket `/run_live`, PubSub/Eventarc triggers, debug endpoints.

**Trust boundaries:** Network perimeter → HTTP handlers → runner → tools (MCP, skills).

## 7. Historical Security Evidence

| Commit | Change | Projection |
|--------|--------|------------|
| `428efad` | A2A user auth propagation fix | Partial; inbound API still unauthenticated |
| `9fe08b5` | JSON-aware input validation | Applied to workflow nodes |
| `ea1865e` | Debug telemetry LRU cache | Memory leak mitigation only |

No historical commits adding application-layer HTTP auth middleware were found.

## 8. Campaigns and Coverage

| Campaign | Status | Scope |
|----------|--------|-------|
| HTTP auth surface enumeration | complete | All REST/A2A/trigger/debug routes |
| IDOR on sessions/artifacts | complete | `sessions.go`, `artifacts.go` |
| Path traversal (skills/artifacts) | complete | Mitigated |
| Command injection | complete | Config-trusted MCP only |
| SSRF | complete | No user-controlled URL sinks in handlers |
| WebSocket security | complete | Missing `CheckOrigin` on `/run_live` |
| Deserialization | complete | Standard JSON only |
| Anti-anchoring review | complete | Independent enumeration confirmed no auth middleware |
| Dependency advisories | degraded | `govulncheck` not run locally; CI reference only |
| CodeQL/Semgrep | not-run | Tools unavailable on host |

## 9. Tools and Static Analysis

| Tool | Version | Status |
|------|---------|--------|
| Semgrep | — | not-run (binary unavailable) |
| CodeQL | — | not-run (binary unavailable) |
| Manual source review | — | complete |
| Git history mining | — | complete |

## 10. Confirmed Findings

| ID | Severity | Title |
|----|----------|-------|
| FIND-GO-001 | High | Unauthenticated PubSub/Eventarc webhook triggers |
| FIND-GO-002 | High | Unauthenticated REST/A2A API with session IDOR |
| FIND-GO-003 | Medium | Unauthenticated debug telemetry endpoints |
| FIND-GO-004 | Medium | WebSocket `/run_live` missing origin validation |

See `findings/` directory for detailed reports.

## 11. Unresolved and Low-Priority Leads

| ID | Status | Notes |
|----|--------|-------|
| FIND-GO-005 | Low (config trust) | MCP `exec.Command` from YAML config |
| MCP auth TODO | unresolved | `tool/mcptoolset/tool.go:120` |

## 12. Rejected and Duplicate Leads

| Lead | Verdict |
|------|---------|
| Skill path traversal | Rejected — prefix whitelist + `path.Clean` |
| Artifact path traversal | Rejected — filename validation in service layer |
| SQL injection | Rejected — GORM parameterized queries |
| Template injection | Rejected — static embedded templates |
| Direct SSRF in HTTP handlers | Rejected — no user-controlled URL sinks |

## 13. Exploit Chain Analysis

**Chain A (confirmed):** FIND-GO-001 → unauthenticated `POST /api/apps/{app}/trigger/pubsub` → `RunAgent` → arbitrary tool execution (including MCP if configured).

**Chain B (confirmed):** FIND-GO-002 → unauthenticated session/artifact CRUD with guessed `(app_name, user_id, session_id)`.

No additional chains combining FIND-GO-003/004 with other findings beyond information disclosure and cross-origin WS.

## 14. Overall Assessment

**4 confirmed findings (2 High, 2 Medium).** The framework assumes deployment-time perimeter security. When HTTP surfaces are network-exposed without gateway auth, unauthenticated agent execution, cross-tenant session access, and telemetry disclosure are reachable.

## 15. Coverage Limitations

- Semgrep/CodeQL unavailable; no automated data-flow analysis
- Dependency CVE reachability not mechanically verified
- Cloud Run IAM configuration not audited (deployment layer)
- Example agents not individually reviewed

## 16. Runtime, Resource, and Cleanup Metadata

| Field | Value |
|-------|-------|
| Host CPUs | 8 |
| Available memory | ~45 GiB |
| Worktree | `/opt/cursor/artifacts/security-audit/f6cb6e33-7d20-11f1-ba66-0e7d0216e441/worktrees/adk-go` |
| User checkout preserved | Yes (no modifications to `/agent/repos/adk-go`) |
