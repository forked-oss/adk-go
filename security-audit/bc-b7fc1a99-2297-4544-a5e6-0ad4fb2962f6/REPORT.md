# Security Audit Report

## 1. Repository, Target Revision, and Freshness

| Field | Value |
|-------|-------|
| Repository | https://github.com/forked-oss/adk-go |
| Audited revision | `81a63d8feb7d713b1731f0c740d95574eb64dafa` |
| Default branch | `main` |
| Target freshness | **fresh** (fetched `origin/main` 2026-07-27; HEAD matches upstream) |
| Audit run ID | `bc-b7fc1a99-2297-4544-a5e6-0ad4fb2962f6` |
| Isolation | Detached worktree at audited revision; user checkout preserved |

## 2. Scope and Assumptions

**In scope:** Shipped Go library and server components under `google.golang.org/adk`, including REST API (`server/adkrest`), web launcher (`cmd/launcher/web`), A2A handlers, Agent Engine API, trigger endpoints, skill toolset, configurable YAML agents, and deploy CLIs.

**Out of scope:** Third-party dependency CVE reachability (govulncheck runs nightly but was not executed in this run), embedded Angular bundle internals, Cloud Run/IAM deployment configuration at customer sites, and example-only code unless it ships in production launchers.

**Assumptions:** ADK HTTP servers may be deployed network-reachable (Docker, Cloud Run with `--ingress all`, or LAN binding). Security delegated to infrastructure is documented in deploy tooling but not enforced in application middleware.

## 3. Repository Inventory

| Category | Details |
|----------|---------|
| Language | Go 1.25 (`go.mod`) |
| Build | `go build`, `go test`; golangci-lint in CI |
| Module | `google.golang.org/adk` |
| HTTP entry points | Web launcher (`cmd/launcher/web`), REST API (`server/adkrest`), A2A (`cmd/launcher/web/a2a`), Agent Engine (`server/agentengine`) |
| CLIs | `cmd/adkgo` (deploy), `cmd/internal/adkcli` (conformance) |
| Trigger endpoints | PubSub push, Eventarc CloudEvents |
| WebSocket | `/run_live` |
| Skill system | `tool/skilltoolset/` |
| Configurable agents | `internal/configurable/` (YAML + MCP stdio) |
| CI | `.github/workflows/go.yml`, `nightly.yml` (govulncheck) |
| Tests | `*_test.go` throughout |
| Generated | Embedded web UI bundles in `cmd/launcher/web/webui/distr/` |

## 4. Functional and Security Architecture

ADK-Go provides an agent runtime with session, memory, and artifact services exposed over HTTP. The web launcher composes REST API, A2A JSON-RPC, optional trigger routes, and a static dev UI on a single mux router. Authentication is not implemented at the application layer; `server/adkrest/handler.go` registers controllers without auth middleware. OAuth/credential handling exists for outbound tool calls (MCP, remote agents) but not for inbound HTTP.

Trust boundaries:
- **External HTTP client → ADK server:** No authentication; `user_id` and `session_id` are URL/body parameters.
- **PubSub/Eventarc → trigger handlers:** No JWT/OIDC verification.
- **LLM/tool layer:** MCP stdio can spawn processes from YAML config.
- **Skill filesystem:** Resource paths restricted to subdirectories; skill name not explicitly validated for `..`.

## 5. Review Policy

| Item | Evidence |
|------|----------|
| `SECURITY.md` | **Absent** on `main` |
| Accepted risk (implicit) | Cloud Run deploy uses `--no-allow-unauthenticated` (`cmd/adkgo/internal/deploy/cloudrun/cloudrun.go:250`) — perimeter auth expected at deploy time |
| Dev vs prod launcher | `cmd/launcher/prod` omits web UI but still mounts full REST API including debug routes via `adkrest.NewServer` |
| Intentional dangerous features | `UnsafeLocalCodeExecutor` pattern in examples; MCP stdio from config |
| Prior audit reports | Present on unmerged audit branches only |

## 6. Threat Model

**Intended use:** Local development and Cloud Run deployment of AI agents with HTTP API for session management and agent execution.

**Protected assets:** Session state, artifacts, LLM API keys in environment, tool credentials, debug telemetry (spans, tool I/O).

**Attacker roles:**
1. Unauthenticated network client reaching bound HTTP port
2. Forged PubSub/Eventarc push request
3. Agent config author (MCP command injection)

**Entry points:** REST `/run`, `/run_sse`, `/run_live`, session/artifact CRUD, `/debug/trace/*`, A2A invoke, trigger POST endpoints.

**Existing controls:** JSON `DisallowUnknownFields` on `/run`; skill resource path prefix checks; replay/record plugin directory jail; Cloud Run IAM at deploy; govulncheck in nightly CI.

## 7. Historical Security Evidence

| Commit | Change | Projection |
|--------|--------|------------|
| `428efad` | A2A user auth propagation fix | Inbound HTTP still unauthenticated; outbound header propagation only |
| `6516f76` | Conformance replay plugin path containment | Pattern present; skill name traversal not covered |
| `3954b83` | Runtime decode error handling | Request validation improved; auth gap remains |
| `96e74d1` | Transfer agent validation | Agent graph integrity; not HTTP auth |

**Recurring fix group:** Missing inbound authentication across HTTP surfaces (not yet patched in application code).

## 8. Campaigns and Coverage

| Campaign | Scope | Status | Notes |
|----------|-------|--------|-------|
| HTTP auth enumeration | All REST/A2A/debug/trigger routes | **complete** | No auth middleware found |
| Trigger webhook security | PubSub, Eventarc handlers | **complete** | No signature verification |
| Skill path handling | `filesystem_source.go` | **complete** | Resource paths protected; skill name gap noted |
| Command execution | MCP YAML, deploy CLIs | **complete** | Config-time MCP exec |
| WebSocket/CORS | `runtime.go`, `api.go` | **complete** | No CheckOrigin |
| Historical projection | Auth-related commits | **complete** | Pattern unmitigated at HTTP layer |
| Anti-anchoring fresh review | HTTP server package | **complete** | Independent enumeration confirmed |
| SAST (Semgrep/CodeQL) | Production Go | **not run** | Tools unavailable on host |
| Dependency CVE reachability | `go.mod` | **degraded** | govulncheck not executed this run |

## 9. Tools and Static Analysis

| Tool | Version | Status | Output |
|------|---------|--------|--------|
| Semgrep | N/A | not run | Binary not installed |
| CodeQL | N/A | not run | Binary not installed |
| Manual source review | — | complete | Primary evidence method |
| git log mining | — | complete | `/opt/cursor/artifacts/security-audit/bc-b7fc1a99-2297-4544-a5e6-0ad4fb2962f6/evidence/adk-go-history.txt` |

## 10. Confirmed Findings

| ID | Severity | Title |
|----|----------|-------|
| [FIND-GO-001](findings/FIND-GO-001.md) | High | Unauthenticated PubSub and Eventarc trigger endpoints allow arbitrary agent execution |
| [FIND-GO-002](findings/FIND-GO-002.md) | High | REST API, A2A, and WebSocket endpoints lack authentication enabling session hijack and agent abuse |
| [FIND-GO-003](findings/FIND-GO-003.md) | Medium | Debug telemetry endpoints expose OTel spans without authentication |
| [FIND-GO-004](findings/FIND-GO-004.md) | Medium | WebSocket upgrader omits origin validation |
| [FIND-GO-005](findings/FIND-GO-005.md) | Medium | Session and artifact APIs use client-supplied user_id without authorization |

**Counts:** Critical=0, High=2, Medium=3, Low=0, Informational=0

## 11. Unresolved and Low-Priority Leads

| ID | Claim | Status |
|----|-------|--------|
| LEAD-GO-001 | MCP `exec.Command` from YAML config enables deploy-time RCE | unresolved — requires untrusted config author; config-time not runtime HTTP |
| LEAD-GO-002 | Remote agent card URL fetch (config-time SSRF) | unresolved — config-controlled, not request-param SSRF |
| LEAD-GO-003 | Skill name `..` traversal | unresolved — partially mitigated by `fs.FS` root; no explicit rejection |

Unresolved leads: **3**

## 12. Rejected and Duplicate Leads

| Lead | Reason |
|------|--------|
| Missing SECURITY.md as vulnerability | Policy gap only; recorded under review policy |
| Cloud Run `--ingress all` | Deploy-time choice with IAM; not application defect |
| Example fake auth in `examples/web` | Example-only, not shipped launcher default |

Rejected leads: **3**

## 13. Exploit-Chain Analysis

**Chain 1 (confirmed):** Unauthenticated trigger → agent execution → tool/MCP invocation
- Primitive: FIND-GO-001
- Link: `PubSubTriggerHandler` calls `RetriableRunner.RunAgent` directly
- Impact: Unauthorized agent runs with attacker-controlled message content
- Demonstrated in source; no PoC executed

**Chain 2 (confirmed):** Unauthenticated REST → session access → data exfiltration
- Primitives: FIND-GO-002 + FIND-GO-005
- Impact: Read/write sessions and artifacts for arbitrary `user_id`

No speculative chains reported.

## 14. Overall Assessment

ADK-Go ships production HTTP surfaces without application-layer authentication. When bound beyond localhost or deployed without strict perimeter controls, unauthenticated clients can execute agents, access sessions/artifacts, read debug telemetry, and forge trigger invocations. Cloud Run deploy defaults (`--no-allow-unauthenticated`) mitigate only when correctly configured; the application does not enforce auth independently.

## 15. Coverage Limitations

- Semgrep and CodeQL not executed (tools unavailable)
- Dependency CVE reachability not verified this run
- Embedded web UI JavaScript not fully reviewed
- Runtime deployment IAM policies not tested
- No dynamic PoC execution against live server

## 16. Runtime, Resource, and Cleanup Metadata

| Field | Value |
|-------|-------|
| Audit host CPUs | 8 |
| Available memory | ~45 GiB |
| Scanner concurrency | 0 heavy scanners launched |
| Worktree | `/opt/cursor/artifacts/security-audit/bc-b7fc1a99-2297-4544-a5e6-0ad4fb2962f6/worktrees/adk-go` |
| User checkout preserved | Yes (`cursor/headless-multi-repository-audit-2c58`, clean) |
| Cleanup | Disposable worktree retained in audit output |
