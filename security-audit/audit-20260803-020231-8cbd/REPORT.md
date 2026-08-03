# Security Audit Report

## 1. Repository, Target Revision, and Freshness
- **Repository:** https://github.com/forked-oss/adk-go
- **Audited revision:** `81a63d8feb7d713b1731f0c740d95574eb64dafa` (81a63d8)
- **Target freshness:** fresh (fetched `origin/main` at audit start)
- **Audit run:** `audit-20260803-020231-8cbd`
- **Audit date:** 2026-08-03

## 2. Scope and Assumptions
Static source-code security review of the isolated worktree at `origin/main`. Assumes ADK HTTP servers may be deployed network-exposed (default bind `0.0.0.0` in container deploy paths). Does not assume Cloud Run IAM or API gateway unless explicitly configured by operator.

## 3. Repository Inventory
# ADK-Go Security Audit Inventory

**Repository:** forked-oss/adk-go  
**Commit:** `81a63d8feb7d713b1731f0c740d95574eb64dafa` (81a63d8)  
**Audit date:** 2026-08-03

## Languages

| Language | Files | Notes |
|----------|-------|-------|
| Go | 345 `.go` source files (105 test files) | Primary and only production language |
| YAML | CI/workflows, configurable agent definitions | `.github/workflows/*.yml`, `.golangci.yml` |
| Dockerfile | 1 | `scripts/adk-web/Dockerfile` (ADK Web UI container) |
| Shell | Deploy/build scripts | `cmd/adkgo` deploy helpers |

## Manifests and Build

| Artifact | Path | Purpose |
|----------|------|---------|
| Go module | `go.mod` / `go.sum` | Module `google.golang.org/adk`, Go 1.25 |
| CI | `.github/workflows/go.yml`, `nightly.yml` | Test/lint automation |
| Lint | `.golangci.yml` | golangci-lint config |
| Dependabot | `.github/dependabot.yml` | Dependency updates |

## CLI Entry Points

| Binary / Launcher | Path | Description |
|-------------------|------|-------------|
| `adkgo` | `cmd/adkgo/adkgo.go` | Deploy CLI (Cloud Run, Agent Engine) |
| Universal launcher | `cmd/launcher/universal/` | Dispatches sub-launchers |
| Console | `cmd/launcher/console/` | Interactive REPL |
| Web | `cmd/launcher/web/web.go` | HTTP server on `:8080` (default) |
| Full | `cmd/launcher/full/full.go` | Console + Web + WebUI + A2A + triggers + API |
| Prod | `cmd/launcher/prod/prod.go` | REST API + A2A (no dev UI) |
| Agent Engine | `cmd/launcher/agentengine/` | Vertex AI Agent Engine handler |

## HTTP Servers and Routes

### ADK REST API (`server/adkrest`)

Registered by `adkrest.NewServer` (`server/adkrest/handler.go:37-59`), mounted via `cmd/launcher/web/api/api.go`.

| Route pattern | Methods | Controller |
|---------------|---------|------------|
| `/run` | POST | `RuntimeAPIController.RunHandler` |
| `/run_sse` | POST | `RuntimeAPIController.RunSSEHandler` |
| `/run_live` | GET | `RuntimeAPIController.RunLiveHandler` (WebSocket) |
| `/apps/{app_name}/users/{user_id}/sessions` | GET, POST | Sessions CRUD |
| `/apps/{app_name}/users/{user_id}/sessions/{session_id}` | GET, POST, DELETE | Sessions CRUD |
| `/apps/{app_name}/users/{user_id}/sessions/{session_id}/artifacts/*` | GET, DELETE | Artifacts |
| `/list-apps` | GET | Apps list |
| `/debug/trace/{event_id}` | GET | Debug telemetry |
| `/debug/trace/session/{session_id}` | GET | Debug telemetry |
| `/apps/.../events/{event_id}/graph` | GET | Agent graph debug |

### Triggers (`server/adkrest/controllers/triggers`)

Mounted by `cmd/launcher/web/triggers/pubsub/pubsub.go` and `eventarc/eventarc.go`.

| Route pattern | Methods | Controller |
|---------------|---------|------------|
| `/apps/{app_name}/trigger/pubsub` | POST | `PubSubController.PubSubTriggerHandler` |
| `/apps/{app_name}/trigger/eventarc` | POST | `EventarcController.EventarcTriggerHandler` |

### Agent Engine API (`server/agentengine`)

| Route pattern | Methods | Handler |
|---------------|---------|---------|
| `/reasoning_engine` | POST | Non-streaming query |
| `/stream_reasoning_engine` | POST | Streaming query (SSE) |

### A2A (`server/adka2a`, `cmd/launcher/web/a2a`)

| Route pattern | Description |
|---------------|-------------|
| `/a2a/invoke` | A2A v0.3 compat |
| `/a2a/v1/invoke` | A2A v1.0 |

## Core Services (Library)

| Package | Role |
|---------|------|
| `runner/` | Agent execution engine |
| `session/` | Session state (in-memory, database, Vertex AI) |
| `memory/` | Long-term memory |
| `artifact/` | Artifact storage |
| `agent/` | Agent definitions and loading |
| `tool/` | Tool framework (function, MCP, skills, Gemini) |
| `model/` | LLM backends (Gemini, Apigee) |
| `telemetry/` | OpenTelemetry export |
| `plugin/` | Execution plugins |

## Tool Surfaces

| Tool type | Package | Risk surface |
|-----------|---------|--------------|
| MCP toolset | `tool/mcptoolset/` | stdio/HTTP transport to external MCP servers |
| Skill filesystem | `tool/skilltoolset/skill/` | Reads skill directories from `fs.FS` |
| Function tools | `tool/functiontool/` | User-defined Go functions |
| Configurable agents | `internal/configurable/` | YAML-driven agent/MCP config |
| Code executor | via configurable MCP stdio | `exec.Command` from config |

## Examples (Non-Production)

18 `examples/*/main.go` entry points demonstrating API usage; not shipped as services.

## Deployment Paths

| Path | Auth compensating control |
|------|---------------------------|
| `cmd/adkgo/internal/deploy/cloudrun/cloudrun.go:250` | `--no-allow-unauthenticated` on Cloud Run deploy |
| Local `web` launcher | Binds `:{port}` (default 8080), no built-in auth |
| Agent Engine (GCP) | Relies on Vertex AI / GCP IAM (not verified dynamically) |


## 4. Functional and Security Architecture
ADK provides agent orchestration (Runner), session management, tool execution, HTTP REST/WebSocket APIs for development and deployment, and optional trigger webhooks. Security boundary is at the HTTP layer — the framework provides outbound OAuth for tools but no inbound API authentication by default.

## 5. Review Policy
- HTTP servers are primarily intended for local development and testing.
- Production deployments documented to use Cloud Run IAM (`--no-allow-unauthenticated`) or perimeter auth.
- No explicit policy accepting cross-session state injection risk.
- Prior audit reports exist in repository history.

## 6. Threat Model
# ADK-Go Threat Model

**Commit:** `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Assets

1. **Agent runtime** — LLM invocations, tool execution, compute/API quota
2. **Session state** — Per-session, per-user (`user:`), and per-app (`app:`) key-value stores
3. **Artifacts** — Files uploaded during agent runs (binary/text content)
4. **Debug telemetry** — In-memory OpenTelemetry spans/logs keyed by session/event ID
5. **Host environment** — Filesystem (skill dirs), subprocesses (MCP stdio), cloud credentials (ADC, `GOOGLE_API_KEY`)
6. **Agent configuration** — Instructions, tool definitions, MCP server commands

## Trust Boundaries

```
┌─────────────────────────────────────────────────────────────────┐
│  Untrusted network / browser                                      │
└───────────────────────────┬─────────────────────────────────────┘
                            │ HTTP(S), WebSocket
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  ADK HTTP layer (adkrest, triggers, A2A, agentengine)            │
│  ⚠ No authentication middleware at this boundary                │
│  Identity = client-supplied user_id, session_id, app_name       │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  Runner / Session services                                      │
│  State prefix routing: app:, user:, temp:, session-scoped       │
└───────────────────────────┬─────────────────────────────────────┘
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
         LLM APIs      Tool exec     Artifact I/O
                        (MCP, skills,
                         functions)
```

## Attacker Profiles

| Profile | Capability | Typical goal |
|---------|------------|--------------|
| Remote unauthenticated client | HTTP to exposed API/trigger endpoints | Run agents, steal/modify sessions, DoS |
| Cross-site browser attacker | Victim visits malicious page; server network-reachable | WebSocket hijack on `/run_live` |
| Prompt injection (via agent) | Controls LLM tool call arguments | Read skill resources, invoke MCP tools |
| Operator / insider | Controls agent YAML config | Command injection via MCP stdio config |

## Attacker Entry Points (Production-Reachable)

| Entry point | Evidence | Auth at boundary |
|-------------|----------|------------------|
| `POST /run`, `/run_sse` | `server/adkrest/internal/routers/runtime.go:36-46` | None |
| `GET /run_live` (WebSocket) | `server/adkrest/internal/routers/runtime.go:48-52` | None; no `CheckOrigin` |
| Session CRUD | `server/adkrest/internal/routers/sessions.go:36-65` | None; `user_id` from URL |
| Artifact CRUD | `server/adkrest/internal/routers/artifacts.go:36-59` | None |
| Debug traces | `server/adkrest/internal/routers/debug.go:36-54` | None |
| PubSub trigger | `cmd/launcher/web/triggers/pubsub/pubsub.go:129` | None; no JWT/signature |
| Eventarc trigger | `cmd/launcher/web/triggers/eventarc/eventarc.go` (similar) | None |
| A2A JSON-RPC | `cmd/launcher/web/a2a/a2a.go` | None at ADK layer |
| Agent Engine API | `server/agentengine/handler.go:39-57` | GCP IAM (external) |

## Attack Scenarios

### A1: Unauthenticated agent invocation
Attacker POSTs to `/run` with arbitrary `appName`, `userId`, `sessionId`. No credential check between HTTP ingress and `runner.Runner.Run`.

### A2: Cross-tenant state injection
Attacker supplies `stateDelta: {"app:config": "malicious"}` in `/run` body or `state` in session create. Keys with `app:`/`user:` prefixes propagate to global state stores (`session/inmemory.go:247-251`).

### A3: IDOR on sessions and artifacts
`user_id` and `session_id` are URL path parameters with no binding to authenticated principal (`server/adkrest/internal/models/session.go:47-66`). Any client can access any user's sessions if IDs are known or enumerable.

### A4: Unauthenticated trigger abuse
Attacker POSTs to `/apps/{app_name}/trigger/pubsub` or `/trigger/eventarc`, causing agent execution and LLM cost (`server/adkrest/controllers/triggers/pubsub.go:54-90`).

### A5: Cross-origin WebSocket
Malicious page opens WebSocket to `/run_live` because `websocket.Upgrader` lacks `CheckOrigin` (`server/adkrest/controllers/runtime.go:247-251`).

### A6: Debug telemetry disclosure
Attacker queries `/debug/trace/{event_id}` or `/debug/trace/session/{session_id}` to retrieve span attributes including tool inputs/outputs.

## Compensating Controls (Deployment-Dependent)

- **Cloud Run deploy** sets `--no-allow-unauthenticated` (`cmd/adkgo/internal/deploy/cloudrun/cloudrun.go:250`); local proxy adds auth headers
- **Agent Engine** runs behind Vertex AI; GCP IAM expected but not audited dynamically
- **CORS** (`cmd/launcher/web/api/api.go:54-66`) is not authentication; restricts browser origins only when correctly configured
- **Skill path controls** — `path.Clean` + directory prefix allowlist blocks resource traversal (`tool/skilltoolset/skill/filesystem_source.go:120-123`)

## Out of Scope / Lower Trust Assumptions

- Operator-controlled YAML agent config (`internal/configurable/`) — trusted deployer model
- CLI deploy tools (`cmd/adkgo`) — local operator trust
- LLM prompt injection — inherent to agent architecture; mitigated by tool design, not HTTP layer


## 7. Historical Security Evidence
Git history reviewed for security fix patterns (CORS hardening, path traversal fixes, template injection, OAuth SSRF). Recurring unfixed patterns: missing HTTP auth, state scope injection via `app:`/`user:` keys, permissive CORS/WebSocket origins.

## 8. Campaigns and Coverage
# ADK-Go Security Audit Coverage

**Commit:** `81a63d8feb7d713b1731f0c740d95574eb64dafa`  
**Worktree:** `/tmp/audit-20260803-020231-8cbd/worktrees/adk-go`

## Campaigns

| # | Campaign | Status | Notes |
|---|----------|--------|-------|
| 1 | HTTP/API authentication | **Complete** | No auth middleware found in `server/adkrest/internal/routers/routers.go:48-57` |
| 2 | State injection (`stateDelta`, session `state`) | **Complete** | Confirmed cross-scope injection via `app:`/`user:` prefixes |
| 3 | Skill/tool path traversal | **Complete** | Resource path mitigated; skill name relies on `fs.FS` path validation |
| 4 | SSRF (HTTP client usage) | **Partial** | Model/API clients use configured endpoints; no generic user-URL fetch in HTTP handlers |
| 5 | Command injection | **Partial** | `exec.Command` in `internal/configurable/configurable_utils.go:227` — operator-config dependent |
| 6 | Unsafe deserialization | **Complete** | JSON-only (`json.Unmarshal`); no `gob`/pickle in HTTP paths |
| 7 | Unauthenticated webhooks/triggers | **Complete** | PubSub/Eventarc handlers lack signature verification |
| 8 | CORS misconfiguration | **Complete** | Static origin header; not a standalone vuln; `webui_address` lacks scheme |
| 9 | Secret exposure | **Complete** | No hardcoded secrets; env/ADC pattern; test keys in `*_test.go` only |
| 10 | WebSocket security | **Complete** | Missing `CheckOrigin` on `/run_live` |
| 11 | Debug endpoint exposure | **Complete** | Unauthenticated; subsumed by FIND-GO-001 |
| 12 | AgentEngine / A2A surfaces | **Complete** | No ADK-layer auth; GCP IAM external |
| 13 | Git history security patterns | **Complete** | Template injection fix `b51b0ee`, auth propagation `428efad`, skill traversal tests |
| 14 | Dependency/CVE scan | **Not run** | No scanner binaries available |
| 15 | SAST (CodeQL/Semgrep) | **Not run** | Tools not installed |
| 16 | Dynamic PoC execution | **Not run** | Source-verified findings only |

## Files Reviewed (Representative)

### HTTP / Server
- `server/adkrest/handler.go`, `internal/routers/*.go`
- `server/adkrest/controllers/runtime.go`, `sessions.go`, `artifacts.go`, `debug.go`
- `server/adkrest/controllers/triggers/*.go`
- `server/agentengine/handler.go`, `controllers/**`
- `server/adka2a/**`
- `cmd/launcher/web/**`, `cmd/launcher/prod/prod.go`, `cmd/launcher/full/full.go`

### State / Session
- `session/inmemory.go`, `session/database/service.go`, `session/session.go`
- `internal/sessionutils/utils.go`
- `runner/runner.go`

### Tools
- `tool/skilltoolset/skill/filesystem_source.go` (+ tests)
- `tool/mcptoolset/**`
- `internal/configurable/configurable_utils.go`

### Historical
- `git log --grep=security`, commits `b51b0ee`, `428efad`, `203a070`
- Prior reports: `security-audit/bc-3f1852db-5e46-419c-a385-a63ce3bf1ac0/`

## Git History Security Fix Projection

| Commit | Fix | Current status at 81a63d8 |
|--------|-----|---------------------------|
| `b51b0ee` | Replace `text/template` with `safehtml/template` in agent transfer | **Applied** — `internal/llminternal/agent_transfer.go:24` |
| `428efad` | User auth propagation in adka2a compat | **Applied** — A2A layer; does not add HTTP API auth |
| Skill traversal tests | `filesystem_source.go` prefix allowlist | **Present** — tests at `filesystem_source_test.go:261-266` |
| `203a070` | Exclude toolconfirmation from content processor | **Applied** |

Recurring unfixed patterns from prior audits (projected to current HEAD):
- Missing HTTP authentication on REST/trigger endpoints
- Client-controlled `stateDelta` with `app:`/`user:` scope escalation
- WebSocket missing origin validation

## Confirmed Findings Summary

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 2 |
| Medium | 1 |
| Low | 0 |

## Coverage Limitations

1. No dependency vulnerability scanning (`govulncheck`, OSV)
2. No dynamic exploitation or fuzzing
3. Agent Engine GCP IAM boundary not tested live
4. Prompt-injection-to-RCE chains through MCP tools not fully modeled
5. Transitive Go module CVE status unknown
6. Cloud Run deploy path assumes operator uses documented `--no-allow-unauthenticated` flag


## 9. Tools and Static Analysis
- **Method:** Manual source review with grep/ripgrep enumeration
- **CodeQL/Semgrep:** not run (not available on audit host)
- **Dependency scanners:** not run
- **Dynamic PoC:** not executed

## 10. Confirmed Findings
**Counts:** Critical=0, High=2, Medium=1, Low=0, Informational=0

- **[HIGH]** [FIND-GO-001](findings/FIND-GO-001.md): Unauthenticated ADK REST API and trigger endpoints
- **[HIGH]** [FIND-GO-002](findings/FIND-GO-002.md): Cross-session state injection via HTTP stateDelta and session state
- **[MEDIUM]** [FIND-GO-003](findings/FIND-GO-003.md): WebSocket live endpoint missing origin validation

## 11. Unresolved and Low-Priority Leads
7 unresolved leads. See `evidence/adk-go/unresolved-leads.json`.

## 12. Rejected and Duplicate Leads
7 rejected leads investigated with decisive mitigations. See `evidence/adk-go/rejected-leads.json`.

## 13. Exploit-Chain Analysis
Primary chain: unauthenticated API access → arbitrary session/state manipulation → agent execution with attacker-controlled state affecting other users/sessions via `app:`/`user:` scope keys. Java-specific chain adds LocalSkillSource path traversal and ReplayPlugin arbitrary file read when plugin enabled.

## 14. Overall Assessment
**3 confirmed findings** require remediation before network exposure without perimeter authentication.

## 15. Coverage Limitations
- Static analysis only; no dynamic PoC execution
- No dependency/CVE scanning
- No SAST (CodeQL/Semgrep)
- Contrib/samples partially reviewed
- Agent Engine GCP IAM boundary not tested live

## 16. Runtime, Resource, and Cleanup Metadata
- **Run ID:** audit-20260803-020231-8cbd
- **Worktree:** `/tmp/audit-20260803-020231-8cbd/worktrees/adk-go`
- **Evidence:** `/tmp/audit-20260803-020231-8cbd/evidence/adk-go/`
- **Delivery:** report-only PR branch `security-audit/audit-20260803-020231-8cbd`
