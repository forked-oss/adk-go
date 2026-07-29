# Security Audit Report

## 1. Repository, Target Revision, and Freshness
- Repository: https://github.com/forked-oss/adk-go
- Audited revision: 81a63d8feb7d713b1731f0c740d95574eb64dafa (81a63d8)
- Target freshness: fresh (HEAD matches `origin/main` at audit time)
- Run ID: bc-3f1852db-5e46-419c-a385-a63ce3bf1ac0

## 2. Scope and Assumptions
Headless security audit of production-reachable library and server code in the Agent Development Kit (adk-go). Assumes agents may be deployed with default dev/API servers network-reachable unless platform IAM compensates. User checkout preserved on branch `cursor/headless-multi-repository-audit-e1de`.

## 3. Repository Inventory
- **Language:** Go 1.25 (`go.mod`)
- **Scale:** ~345 Go source files across ~130 packages
- **Module:** `google.golang.org/adk`
- **HTTP entry points:** `server/adkrest` (REST/SSE/WebSocket), `server/agentengine`, `server/adka2a`, PubSub/Eventarc triggers
- **CLI:** `cmd/adkgo`, `cmd/launcher` (web, console, full, prod modes)
- **Session/artifact services:** in-memory, database, Vertex AI backends
- **Tool surfaces:** MCP stdio/HTTP, skill filesystem loader, code executors
- **Build:** Go modules, GitHub Actions CI
- **Tests:** `*_test.go` throughout; skill path traversal tests present

## 4. Functional and Security Architecture
ADK provides agent runtime (`runner.Runner`), tool execution, session/artifact services, and optional HTTP dev/API servers. Cross-session state uses `app:`, `user:`, and `temp:` key prefixes. HTTP APIs register routes without authentication middleware. Identity (`user_id`, `session_id`) is client-supplied from URL paths and JSON bodies.

## 5. Review Policy
No `SECURITY.md` documenting accepted risk for missing API auth. Cloud Run deploy path uses `--no-allow-unauthenticated` as compensating control when used (`cmd/adkgo/internal/deploy/cloudrun`). Skill filesystem loader documents intentional path-traversal prevention. MCP tool auth marked TODO in source.

## 6. Threat Model
- **Assets:** agent behavior, session/user/app state, artifacts, host filesystem (skills/MCP), cloud credentials via tools
- **Attackers:** network clients on exposed dev/API servers; cross-site browsers via WebSocket
- **Entry points:** `/run`, `/run_sse`, `/run_live`, session CRUD, artifacts, debug traces, PubSub/Eventarc triggers, A2A JSON-RPC
- **Trust boundaries:** HTTP client → unauthenticated handler → Runner → tools/MCP/subprocess

## 7. Historical Security Evidence
- `428efad` — fix: user auth propagation in adka2a compat (#861)
- `203a070` — exclude toolconfirmation.FunctionCallName from content processor (#717)
- Skill path traversal prevention added with tests in `filesystem_source.go`
- Prior audit reports on `security-audit/*` branches document recurring missing-auth and state-injection patterns

## 8. Campaigns and Coverage
| Campaign | Status |
|----------|--------|
| HTTP/API authentication | complete |
| Cross-session state injection (`stateDelta`) | complete |
| Skill path traversal | complete (Go mitigated; prefix allowlist verified) |
| WebSocket/CORS | complete |
| Trigger authentication | complete |
| AgentEngine/A2A surfaces | complete |
| Code execution (MCP stdio, config YAML) | partial (operator-config dependent) |
| Dependency/CVE scan | not run (no scanner binaries) |
| CodeQL/Semgrep | not run |
| Anti-anchoring fresh-context review | complete |

## 9. Tools and Static Analysis
- CodeQL: not installed (`not-run`)
- Semgrep: not installed (`not-run`)
- Manual source review, git history mining, subagent enumeration performed
- Raw evidence preserved under `/tmp/audit-20260729T020126Z-6de27f8a/`

## 10. Confirmed Findings
- [High] FIND-GO-001: Unauthenticated ADK REST API and trigger endpoints
- [High] FIND-GO-002: Cross-session state injection via HTTP stateDelta
- [Medium] FIND-GO-003: WebSocket live endpoint missing origin validation

Counts: Critical=0, High=2, Medium=1, Low=0, Informational=0

## 11. Unresolved and Low-Priority Leads
- MCP stdio command transport when YAML config is attacker-controlled
- OpenAPI/RestApiTool SSRF when specs are untrusted
- `RunLiveHandler` skips session existence validation (asymmetric with `RunHandler`)
- Debug trace endpoints expose telemetry without auth
- Transitive dependency advisories (not scanned)

## 12. Rejected and Duplicate Leads
- Go skill resource path traversal: `path.Clean` + prefix allowlist blocks escape (`filesystem_source.go:112-123`)
- Missing auth on CLI deploy tools: local operator trust model
- CORS alone as vulnerability: not a substitute for auth; recorded as deployment note only

## 13. Exploit-Chain Analysis
Unauthenticated API (FIND-GO-001) chains with cross-session state injection (FIND-GO-002) for cross-user agent behavior manipulation. WebSocket missing origin check (FIND-GO-003) enables cross-site connection when combined with missing auth. No full chain PoC executed in this run.

## 14. Overall Assessment
Confirmed high-severity issues around missing HTTP authentication and cross-session state injection. Skill filesystem loading is adequately protected. Deployments must not expose dev/API servers without network-layer authentication.

## 15. Coverage Limitations
No dependency scanner, no fuzzing, no dynamic PoC execution, no CodeQL/Semgrep. Native code not present. AgentEngine GCP IAM boundary not dynamically tested.

## 16. Runtime, Resource, and Cleanup Metadata
- Audit output: `/tmp/audit-20260729T020126Z-6de27f8a/`
- Worktree: `/tmp/audit-20260729T020126Z-6de27f8a/worktrees/adk-go` (detached at 81a63d8)
- Host: 8 CPU cores, 47Gi RAM available; Semgrep/CodeQL unavailable
- User checkout state: unchanged (clean, branch `cursor/headless-multi-repository-audit-e1de`)
