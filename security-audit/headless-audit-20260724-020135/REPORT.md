# Security Audit Report

## 1. Repository, Target Revision, and Freshness
- **Repository:** https://github.com/forked-oss/adk-go
- **Audited revision:** `81a63d8feb7d713b1731f0c740d95574eb64dafa`
- **Branch:** `origin/main`
- **Freshness:** fresh (fetched 2026-07-24T02:01Z)

## 2. Scope and Assumptions
- **Scope:** Server (`adkrest`, `agentengine`), launchers (`web`, `prod`), tools, triggers, skill loading.
- **Assumptions:** Production deployments use Cloud Run IAM; code-level auth not enforced.

## 3. Repository Inventory
| Category | Details |
|----------|---------|
| Languages | Go 1.22+ |
| Build | `go.mod`, `Makefile` |
| HTTP | gorilla/mux REST, A2A, triggers |
| WebSocket | `/run_live` |
| Launchers | web, prod, full, agentengine |
| CI | `.github/workflows/go.yml` (pinned actions, govulncheck) |

## 4. Functional and Security Architecture
Multi-launcher HTTP stack with REST API, embedded Web UI, A2A JSON-RPC, and optional PubSub/Eventarc triggers. Skill filesystem source has path containment. No authentication middleware in server stack.

## 5. Review Policy
- Security delegated to deployment infrastructure (Cloud Run IAM).
- Skill path traversal mitigated in `filesystem_source.go`.
- MCP command execution from YAML config (deploy-time).

## 6. Threat Model
| Element | Description |
|---------|-------------|
| Assets | LLM credentials, sessions, OTel traces |
| Attackers | Unauthenticated HTTP/WebSocket clients |
| Entry points | `/api/*`, triggers, A2A, Agent Engine |
| Dangerous ops | Agent tool execution, MCP spawn from config |

## 7. Historical Security Evidence
CI uses pinned action SHAs and govulncheck. No application-level auth fixes identified in recent history.

## 8. Campaigns and Coverage
| Campaign | Status |
|----------|--------|
| HTTP API auth | complete |
| Trigger auth | complete — **no app-layer auth** |
| WebSocket security | complete — no CheckOrigin |
| Skill path traversal | complete — protected |
| Debug telemetry | complete — unauthenticated |
| Session IDOR | complete |
| CI security | complete — good practices |
| Anti-anchoring review | complete |

## 9. Tools and Static Analysis
Semgrep/CodeQL not installed. Manual review complete.

## 10. Confirmed Findings
| ID | Severity | Title |
|----|----------|-------|
| FIND-GO-001 | High | Unauthenticated PubSub and Eventarc trigger endpoints |
| FIND-GO-002 | High | Unauthenticated HTTP API surface |
| FIND-GO-003 | Medium | Unauthenticated debug telemetry endpoints |

## 11. Unresolved and Low-Priority Leads
- WebSocket CheckOrigin bypass (MEDIUM): documented as lead, not separately filed
- Session/artifact IDOR (MEDIUM): covered under FIND-GO-002 scope
- MCP YAML command execution: config-dependent, indirect

## 12. Rejected and Duplicate Leads
- Skill path traversal: rejected — `filesystem_source.go:115-133` with tests
- Direct SSRF in HTTP handlers: rejected — no user-controlled URL sinks

## 13. Exploit-Chain Analysis
FIND-GO-001 standalone: unauthenticated trigger → agent execution → tool invocation. No additional chain primitives required.

## 14. Overall Assessment
**2 High, 1 Medium confirmed.** Triggers and API lack application-layer auth. Skill loading and CI demonstrate security awareness elsewhere.

## 15. Coverage Limitations
- No Semgrep/CodeQL
- Agent Engine deployment IAM not verified
- Dependency CVE reachability not verified

## 16. Runtime, Resource, and Cleanup Metadata
- Run ID: `headless-audit-20260724-020135`
- Worktree: `/tmp/audit-output/headless-audit-20260724-020135/worktrees/adk-go`
