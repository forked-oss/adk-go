# Security Audit Report

## 1. Repository, Target Revision, and Freshness

| Field | Value |
|-------|-------|
| Repository | https://github.com/forked-oss/adk-go |
| Audited revision | `81a63d8feb7d713b1731f0c740d95574eb64dafa` |
| Default branch | `main` |
| Target freshness | **fresh** (fetched `origin/main` at audit start) |
| Audit run ID | `f6cb6e33-7d20-11f1-ba66-0e7d0216e441` |
| Audit date | 2026-07-25 |

## 2. Scope and Assumptions

This audit examined the isolated worktree at `origin/main` commit `81a63d8`. Scope includes shipped library code, HTTP servers (`adkrest`, A2A, Agent Engine), launchers, triggers, tools, and deploy tooling. Examples and test fixtures were reviewed for production-reachability only.

**Assumptions:** Production deployments may use Cloud Run IAM as an external auth layer. Findings assume network-exposed deployments without a correctly configured authenticating reverse proxy.

## 3. Repository Inventory

| Category | Details |
|----------|---------|
| Language | Go 1.25 (`go.mod`) |
| Module | `google.golang.org/adk` |
| Build | Go modules, `go build`, golangci-lint CI |
| Entry points | `cmd/adkgo`, `cmd/launcher/{web,prod,full,agentengine}`, examples |
| HTTP surfaces | ADK REST API, A2A JSON-RPC, Agent Engine, Pub/Sub/Eventarc triggers, WebSocket `/run_live` |
| Auth | Outbound GCP ADC/API key only; **no inbound application auth** |
| Tests | `*_test.go` throughout; conformance replay/record plugins |

## 4. Functional and Security Architecture

ADK Go provides agent orchestration with REST and A2A interfaces. Session isolation relies on URL path parameters (`app_name`, `user_id`, `session_id`) without authentication. Debug telemetry is registered in all `adkrest` server instances including the prod launcher. Cloud Run deploy defaults to `--no-allow-unauthenticated`, delegating auth to GCP IAM.

Skill resource loading uses `path.Clean` and prefix allowlists. Replay/record plugins sandbox filesystem access.

## 5. Review Policy

| Source | Finding |
|--------|---------|
| `SECURITY.md` | **Not present** |
| Prior audit (`security-audit/headless-audit-20260724-020135/`) | Documents accepted risk: production uses Cloud Run IAM |
| `cloudrun.go:250` | Deploy sets `--no-allow-unauthenticated` |
| Skill filesystem comments | Intentional path containment in `filesystem_source.go` |

Policy does not eliminate technically real vulnerabilities when servers are exposed without external auth.

## 6. Threat Model

| Element | Description |
|---------|-------------|
| Protected assets | Session state, artifacts, LLM prompts/responses, tool outputs, GCP credentials |
| Attacker roles | Unauthenticated network client, cross-origin browser attacker |
| Entry points | REST `/run`, `/run_sse`, `/run_live`, session/artifact CRUD, `/debug/*`, A2A, triggers |
| Trust boundaries | HTTP client → ADK server → agent tools → external services |
| Dangerous operations | Agent execution, file I/O via skills, MCP command spawn from YAML |

## 7. Historical Security Evidence

| Pattern | Evidence |
|---------|----------|
| Skill path traversal mitigation | Commit `c613610` — `filesystem_source.go` with tests |
| Replay/record sandbox | Commits `d8e57c0`, `ffb3c53`, `6516f76` |
| Prior audits | Commits `f37ba50`, `38f438f`, `88bcc44` |
| No in-app auth additions | Recent history is feature work; no auth middleware commits |

## 8. Campaigns and Coverage

| Campaign | Status | Scope |
|----------|--------|-------|
| HTTP API auth enumeration | complete | All `adkrest` routers, A2A, Agent Engine |
| Trigger webhook verification | complete | Pub/Sub, Eventarc controllers |
| Debug telemetry exposure | complete | `DebugAPIController`, prod launcher registration |
| WebSocket origin validation | complete | `RunLiveHandler` |
| Skill path traversal | complete | `filesystem_source.go` — mitigated |
| MCP config command spawn | complete | `configurable_utils.go` — config-time only |
| SSRF in HTTP handlers | complete | No user-controlled outbound URLs found |
| CodeQL/Semgrep | not-run | Tools unavailable on host |

## 9. Tools and Static Analysis

| Tool | Status |
|------|--------|
| Manual source review | complete |
| Git history mining | complete |
| govulncheck | present in CI only; not executed this run |
| CodeQL | not-run (binary unavailable) |
| Semgrep | not-run (binary unavailable) |

## 10. Confirmed Findings

| ID | Severity | Title |
|----|----------|-------|
| FIND-GO-001 | High | Unauthenticated trigger webhooks invoke agents |
| FIND-GO-002 | High | REST/A2A/Agent Engine API lacks authentication and enables IDOR |
| FIND-GO-003 | Medium | Unauthenticated debug telemetry information disclosure |
| FIND-GO-004 | Medium | WebSocket `/run_live` missing origin validation |

See `findings/` directory for detailed reports.

## 11. Unresolved and Low-Priority Leads

| ID | Priority | Claim |
|----|----------|-------|
| LEAD-GO-001 | Low | MCP command spawn from YAML config (`configurable_utils.go:225`) — config-time trust boundary |
| LEAD-GO-002 | Low | CORS misconfiguration risk with default `localhost:8080` without scheme |

## 12. Rejected and Duplicate Leads

| Lead | Disposition | Reason |
|------|-------------|--------|
| Skill path traversal | rejected | Mitigated by `path.Clean` + prefix check (`filesystem_source.go:120-123`) |
| Replay/record path traversal | rejected | `filepath.Rel` + `..` check in plugins |
| Runtime SSRF in HTTP handlers | rejected | No user-controlled outbound URLs |

## 13. Exploit-Chain Analysis

FIND-GO-001 + FIND-GO-002 compose: unauthenticated trigger or REST call → agent execution → tool side effects (LLM cost, MCP tools, external API calls). No additional chain beyond individual findings confirmed.

## 14. Overall Assessment

**2 High, 2 Medium confirmed findings.** The codebase demonstrates deliberate security engineering in skill loading and conformance plugin sandboxing. However, all HTTP surfaces assume an external authenticating proxy. Network-exposed deployments without IAM or reverse-proxy auth are vulnerable to unauthorized agent execution, session access, and telemetry disclosure.

## 15. Coverage Limitations

- CodeQL and Semgrep not executed (tools unavailable)
- Dependency CVE reachability not assessed beyond CI govulncheck presence
- Agent Engine production deployment configurations not runtime-tested
- No dynamic exploit testing performed

## 16. Runtime, Resource, and Cleanup Metadata

| Field | Value |
|-------|-------|
| Host CPUs | 8 |
| Available memory | ~45 GiB |
| Worktree path | `/tmp/audit-output/f6cb6e33-7d20-11f1-ba66-0e7d0216e441/repos/adk-go/worktree` |
| User checkout preserved | Yes (no modifications to `/agent/repos/adk-go`) |
