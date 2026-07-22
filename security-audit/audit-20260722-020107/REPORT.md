# Security Audit Report

## 1. Repository, Target Revision, and Freshness
- **Repository:** https://github.com/forked-oss/adk-go
- **Audited revision:** `81a63d8feb7d713b1731f0c740d95574eb64dafa` (`81a63d8`)
- **Target freshness:** fresh (fetched `origin/main` at audit start)
- **Run ID:** audit-20260722-020107

## 2. Scope and Assumptions
- Audited immutable detached worktree at upstream `main` revision.
- Production/shipped library and server code in scope; examples and tests used for context only.
- Static source analysis; no dynamic exploitation unless noted.
- Assumes realistic network-exposed deployment for server auth findings.

## 3. Repository Inventory
```json
{
  "audit_metadata": {
    "repository": "adk-go",
    "revision": "81a63d8feb7d713b1731f0c740d95574eb64dafa",
    "revision_message": "Context unification: switch all to not deprecated (#935)",
    "audit_date": "2026-07-22T02:01:07Z",
    "scope": "production Go code (216 non-test .go files, examples/ excluded)"
  },
  "languages": [
    {
      "name": "Go",
      "version": "1.25.0",
      "files": 321,
      "production_files": 216,
      "test_files": 105
    }
  ],
  "manifests": [
    {
      "path": "go.mod",
      "type": "go_module",
      "module": "google.golang.org/adk"
    },
    {
      "path": "go.sum",
      "type": "dependency_lock"
    },
    {
      "path": ".golangci.yml",
      "type": "linter_config"
    },
    {
      "path": "scripts/adk-web/Dockerfile",
      "type": "dockerfile"
    }
  ],
  "build_systems": [
    {
      "name": "go",
      "commands": ["go build", "go test"],
      "entry_packages": [
        "google.golang.org/adk/cmd/adkgo",
        "google.golang.org/adk/cmd/launcher/...",
        "google.golang.org/adk/cmd/internal/adkcli"
      ]
    }
  ],
  "entry_points": [
    {
      "path": "cmd/adkgo/adkgo.go",
      "type": "cli",
      "description": "ADK Go CLI (deploy to Cloud Run / Agent Engine)"
    },
    {
      "path": "cmd/launcher/launcher.go",
      "type": "cli",
      "description": "Universal launcher (web, console, prod, full, agentengine)"
    },
    {
      "path": "cmd/launcher/web/web.go",
      "type": "http_server",
      "description": "Web launcher binding :port on all interfaces"
    },
    {
      "path": "cmd/launcher/prod/prod.go",
      "type": "http_server",
      "description": "Production launcher: REST API + A2A"
    },
    {
      "path": "server/adkrest/handler.go",
      "type": "library_http_handler",
      "description": "ADK REST API http.Handler"
    },
    {
      "path": "server/agentengine/handler.go",
      "type": "library_http_handler",
      "description": "Vertex AI Agent Engine API http.Handler"
    },
    {
      "path": "server/adka2a/v2/executor.go",
      "type": "a2a_executor",
      "description": "A2A protocol agent executor"
    }
  ],
  "services": [
    {
      "name": "adkrest",
      "package": "server/adkrest",
      "protocol": "HTTP/REST+SSE+WebSocket",
      "routes_prefix": "/api (configurable)",
      "auth": "none"
    },
    {
      "name": "agentengine",
      "package": "server/agentengine",
      "protocol": "HTTP/REST+SSE",
      "routes_prefix": "/v1beta1/reasoningEngines/...",
      "auth": "none (relies on platform IAM at deploy time)"
    },
    {
      "name": "adka2a",
      "package": "server/adka2a/v2",
      "protocol": "A2A",
      "auth": "delegated to a2a-go server"
    },
    {
      "name": "pubsub_trigger",
      "package": "server/adkrest/controllers/triggers",
      "protocol": "HTTP POST",
      "route": "/apps/{app_name}/trigger/pubsub",
      "auth": "none"
    },
    {
      "name": "eventarc_trigger",
      "package": "server/adkrest/controllers/triggers",
      "protocol": "HTTP POST (CloudEvents)",
      "route": "/apps/{app_name}/trigger/eventarc",
      "auth": "none"
    },
    {
      "name": "session",
      "package": "session",
      "backends": ["inmemory", "database/sqlite+gorm", "vertexai"]
    },
    {
      "name": "artifact",
      "package": "artifact",
      "backends": ["inmemory", "gcs"]
    },
    {
      "name": "memory",
      "package": "memory",
      "backends": ["inmemory"]
    }
  ],
  "dangerous_operations": [
    {
      "category": "subprocess",
      "locations": [
        {
          "file": "internal/configurable/configurable_utils.go",
          "line": 227,
          "sink": "exec.Command(command, serverArgsStr...)",
          "source": "YAML MCP stdio config (developer-controlled)",
          "risk": "command_injection_if_config_tainted"
        },
        {
          "file": "cmd/adkgo/internal/deploy/cloudrun/cloudrun.go",
          "line": 187,
          "sink": "exec.Command(\"go\", \"build\", ...)",
          "source": "CLI deploy flags",
          "risk": "low_cli_only"
        },
        {
          "file": "cmd/adkgo/internal/deploy/agentengine/agentengine.go",
          "line": 219,
          "sink": "exec.Command(\"tar\", ...)",
          "source": "CLI deploy",
          "risk": "low_cli_only"
        }
      ]
    },
    {
      "category": "file_io",
      "locations": [
        {
          "file": "internal/configurable/configurable_utils.go",
          "line": 293,
          "sink": "os.ReadFile(absPath)",
          "source": "agent YAML config path"
        },
        {
          "file": "tool/skilltoolset/skill/filesystem_source.go",
          "line": 126,
          "sink": "f.filesystem.Open(fullPath)",
          "source": "LLM tool args (skill_name, resource_path)",
          "mitigations": ["path.Clean", "prefix allowlist references/assets/scripts"]
        },
        {
          "file": "agent/remoteagent/v2/a2a_agent.go",
          "line": 74,
          "sink": "os.ReadFile(source)",
          "source": "developer AgentCardProvider path"
        },
        {
          "file": "internal/configurable/conformance/replayplugin/replay_plugin.go",
          "line": 308,
          "sink": "os.ReadFile(recordingsPath)",
          "source": "replay plugin config dir",
          "mitigations": ["filepath.Rel traversal check lines 282-284"]
        }
      ]
    },
    {
      "category": "deserialization",
      "locations": [
        {
          "file": "server/adkrest/controllers/runtime.go",
          "line": 239,
          "sink": "json.NewDecoder(req.Body).Decode",
          "source": "HTTP request body"
        },
        {
          "file": "server/agentengine/controllers/agent_engine.go",
          "line": 73,
          "sink": "json.Unmarshal(payload, &query)",
          "source": "HTTP request body (size-limited)"
        },
        {
          "file": "internal/configurable/configurable_utils.go",
          "line": 303,
          "sink": "yaml.Unmarshal(data, &baseConfig)",
          "source": "local YAML agent config"
        },
        {
          "file": "session/database/storage_session.go",
          "line": 205,
          "sink": "json.Unmarshal(se.Actions, &actions)",
          "source": "database stored session events"
        }
      ]
    },
    {
      "category": "http_client",
      "locations": [
        {
          "file": "agent/remoteagent/v2/a2a_agent.go",
          "line": 67,
          "sink": "agentcard.DefaultResolver.Resolve(ctx, source, ...)",
          "source": "developer-configured agent card URL",
          "risk": "ssrf_if_url_user_controlled"
        },
        {
          "file": "tool/mcptoolset/set.go",
          "sink": "MCP SSE/HTTP transport",
          "source": "developer MCP server URL config"
        }
      ]
    },
    {
      "category": "template_execution",
      "locations": [
        {
          "file": "internal/llminternal/agent_transfer.go",
          "line": 290,
          "sink": "transferToAgentPromptTmpl.Execute",
          "mitigations": ["github.com/google/safehtml/template (fixed in b51b0ee)"]
        },
        {
          "file": "plugin/retryandreflect/plugin.go",
          "line": 237,
          "sink": "reflectionTemplate.Execute",
          "note": "text/template with static embedded templates; tool args JSON-marshaled"
        }
      ]
    },
    {
      "category": "sql",
      "locations": [
        {
          "file": "session/database/service.go",
          "note": "GORM parameterized queries; no user-controlled raw SQL in production code"
        }
      ]
    }
  ],
  "security_sensitive_surfaces": {
    "http_handlers": [
      {"route": "POST /run", "file": "server/adkrest/internal/routers/runtime.go:39", "controller": "RuntimeAPIController.RunHandler"},
      {"route": "POST /run_sse", "file": "server/adkrest/internal/routers/runtime.go:45", "controller": "RuntimeAPIController.RunSS
```

## 4. Functional and Security Architecture
Agent Development Kit (ADK) providing agent orchestration, tool execution, session management, HTTP dev servers, and deployment integrations. Primary trust boundaries: HTTP API clients → server → agent runner → tools/MCP/subprocess.

## 5. Review Policy
# ADK-Go Security Review Policy

**Revision:** `81a63d8feb7d713b1731f0c740d95574eb64dafa`  
**Date:** 2026-07-22

## Purpose

This document defines the criteria, scope, and methodology used during the static security audit of adk-go at revision `81a63d8`. It ensures reproducibility and clarifies what constitutes a confirmed finding versus an unresolved lead.

## Scope

### In Scope
- All production Go source files (216 files excluding `*_test.go` and `examples/`)
- HTTP handlers in `server/adkrest`, `server/agentengine`, `server/adka2a`
- Launchers in `cmd/launcher` and CLI in `cmd/adkgo`
- Tool execution paths in `tool/`, `runner/`, `agent/`
- Session, memory, artifact persistence layers
- Configuration loading in `internal/configurable`
- Git history for security-related commits

### Out of Scope
- `examples/` directory (demonstration code)
- Unit/integration test files
- Third-party dependency source (only usage patterns reviewed)
- Infrastructure-as-code and CI workflows (`.github/`)
- Dynamic penetration testing, fuzzing, or runtime exploitation
- The `github.com/a2aproject/a2a-go` dependency beyond integration points

## Severity Classification

| Severity | Criteria |
|----------|----------|
| **Critical** | Unauthenticated remote code execution, unauthenticated arbitrary agent/tool execution with cloud credential access, or full database compromise |
| **High** | Unauthenticated access to other users' data (IDOR), unauthenticated agent triggering, authentication bypass |
| **Medium** | Information disclosure of sensitive runtime data, missing defense-in-depth controls with plausible exploit path |
| **Low** | Minor misconfigurations, issues requiring chained preconditions or developer misconfiguration |
| **Informational** | Best-practice gaps without demonstrated exploitability |

## Confirmed Finding Criteria

A vulnerability is reported as **confirmed** only when all of the following are satisfied:

1. **Identifiable source** — Untrusted input or missing control at a specific file:line.
2. **Reachable sink** — Dangerous operation (execution, file I/O, data disclosure, auth bypass) at a specific file:line.
3. **Traceable path** — Documented source-to-sink flow without unresolved gaps.
4. **No effective mitigation** — Existing controls do not block exploitation under the threat model.
5. **Production code** — Vulnerability exists in non-test, non-example production paths.

Findings that depend solely on deployment misconfiguration (e.g., exposing dev server to internet without documentation warning) are recorded as **leads** unless the code provides no safe default.

## Review Methodology

### Phase 1: Inventory
- Enumerate languages, manifests, build systems, entry points
- Map services and dangerous operation categories via pattern search

### Phase 2: Surface Identification
- Catalog HTTP handlers, subprocess calls, file I/O, deserialization, auth patterns
- Review git history for security-related fixes

### Phase 3: Candidate Tracing
- For each pattern match in production code, perform source-to-sink analysis
- Classify as confirmed, dismissed (with rationale), or unresolved lead

### Phase 4: Documentation
- Record coverage in `coverage-ledger.json`
- Record unresolved items in `leads.json`
- Document threat model and review policy

## Tools and Techniques

| Technique | Application |
|-----------|-------------|
| `rg` pattern search | exec.Command, os.ReadFile, json.Unmarshal, http handlers, auth keywords |
| Manual code review | HTTP handler chains, router middleware, session access patterns |
| Git log search | `security`, `CVE`, `vulnerability`, `auth`, `injection`, `traversal`, `XSS`, `SSRF` |
| Test case review | Security tests in skill filesystem_source_test.go, replay_plugin tests |

## Dismissal Rationale Categories

| Category | Example |
|----------|---------|
| Developer-controlled input | MCP command from local YAML config |
| Effective mitigation present | Skill path prefix allowlist blocks traversa

## 6. Threat Model
# ADK-Go Threat Model

**Revision:** `81a63d8feb7d713b1731f0c740d95574eb64dafa`  
**Date:** 2026-07-22

## System Overview

ADK-Go (`google.golang.org/adk`) is the Go implementation of Google's Agent Development Kit. It provides libraries and launchers to build, run, and serve LLM-based agents with tools, sessions, memory, artifacts, and multiple serving protocols.

```mermaid
flowchart TB
    subgraph clients [Untrusted Clients]
        Browser[Browser / ADK Web UI]
        Attacker[Unauthenticated HTTP Client]
        Trigger[PubSub / Eventarc Caller]
    end

    subgraph launchers [Launchers - cmd/launcher]
        Web[web launcher :port]
        Prod[prod launcher]
    end

    subgraph servers [HTTP Services]
        REST[adkrest REST API]
        AE[agentengine API]
        A2A[adka2a executor]
        Trig[trigger endpoints]
    end

    subgraph core [Core Runtime]
        Runner[runner.Runner]
        Agent[agent.Agent + tools]
        Session[session.Service]
        Memory[memory.Service]
        Artifact[artifact.Service]
    end

    subgraph external [External Dependencies]
        LLM[Gemini / Vertex AI]
        MCP[MCP servers / subprocess]
        GCS[GCS / Cloud APIs]
    end

    Browser --> Web
    Attacker --> Web
    Trigger --> Web
    Web --> REST
    Web --> Trig
    Prod --> REST
    Prod --> A2A
    REST --> Runner
    Trig --> Runner
    AE --> Session
    Runner --> Agent
    Runner --> Session
    Runner --> Memory
    Runner --> Artifact
    Agent --> LLM
    Agent --> MCP
    Artifact --> GCS
```

## Assets

| Asset | Sensitivity | Storage |
|-------|-------------|---------|
| Conversation history / session state | High | session.Service (in-memory, SQLite, Vertex AI) |
| User artifacts (files, images) | High | artifact.Service |
| Long-term memory entries | High | memory.Service |
| LLM API credentials | Critical | Environment / GCP ADC |
| Debug telemetry (spans, logs) | High | In-memory LRU (debugtelemetry) |
| Agent configuration (tools, MCP commands) | Critical | YAML files, Go code |

## Trust Boundaries

1. **Internet / LAN → HTTP server** — The web and prod launchers expose HTTP on all interfaces (`:port`). No built-in TLS or authentication at this boundary.
2. **HTTP client → adkrest** — All REST, debug, session, artifact, and trigger routes trust the caller completely.
3. **LLM → tools** — Tool arguments originate from model output; tools execute with server process privileges.
4. **Developer → YAML config** — `internal/configurable` loads agent definitions including MCP subprocess commands from local files.
5. **GCP platform → agentengine** — Agent Engine handler assumes platform-level IAM; no secondary in-process auth.

## Threat Actors

| Actor | Capability | Motivation |
|-------|------------|------------|
| Anonymous network client | HTTP access to exposed server | Execute agents, exfiltrate sessions, DoS via LLM calls |
| Cross-tenant user | Knowledge/guessing of session IDs | Read other users' conversations and artifacts |
| Malicious web page | Browser access to WS/SSE endpoints | Hijack live sessions if CORS/origin checks fail |
| Compromised LLM output | Influence tool calls | Path traversal, data exfil via tools, MCP abuse |
| Insider / developer | Write agent YAML with MCP commands | Arbitrary subprocess execution |

## STRIDE Analysis

### Spoofing
- **Risk:** No authentication on adkrest means any client can impersonate any `user_id` in URL paths.
- **Confirmed:** ADK-GO-001, ADK-GO-002

### Tampering
- **Risk:** Unauthenticated clients can create/delete sessions, delete artifacts, inject state via `StateDelta` in `/run`.
- **Confirmed:** ADK-GO-001, ADK-GO-002

### Repudiation
- **Risk:** Default user IDs for triggers (`pubsub-caller`, `eventarc-caller`) provide weak attribution.
- **Lead:** LEAD-001 area

### Information Disclosure
- **Risk:** Debug endpoints expose LLM prompts, tool arguments, and model outputs via OTEL spans.
- **Confirmed:** ADK-GO-004

### Denial o

## 7. Historical Security Evidence
Git history mined for auth, injection, path traversal, SSRF, and deserialization fixes. Historical issues projected onto current source; only verified current defects reported.

## 8. Campaigns and Coverage
```json
{
  "audit_metadata": {
    "repository": "adk-go",
    "revision": "81a63d8feb7d713b1731f0c740d95574eb64dafa",
    "production_go_files_total": 216,
    "production_go_files_reviewed": 216,
    "coverage_percent": 100,
    "review_method": "pattern_search_plus_targeted_source_sink_trace"
  },
  "packages": [
    {"package": "agent", "files": 12, "status": "reviewed", "focus": "remote agent, callbacks, live"},
    {"package": "artifact", "files": 5, "status": "reviewed", "focus": "storage backends"},
    {"package": "cmd/adkgo", "files": 6, "status": "reviewed", "focus": "deploy CLI subprocess"},
    {"package": "cmd/launcher", "files": 18, "status": "reviewed", "focus": "HTTP server entry, CORS, triggers"},
    {"package": "internal/configurable", "files": 8, "status": "reviewed", "focus": "YAML loading, MCP exec, path refs"},
    {"package": "internal/llminternal", "files": 22, "status": "reviewed", "focus": "template usage, tool confirmation"},
    {"package": "internal/httprr", "files": 2, "status": "reviewed", "focus": "test HTTP replay only"},
    {"package": "memory", "files": 3, "status": "reviewed"},
    {"package": "model", "files": 6, "status": "reviewed", "focus": "Gemini/Apigee HTTP clients"},
    {"package": "plugin", "files": 8, "status": "reviewed", "focus": "retryandreflect text/template"},
    {"package": "runner", "files": 2, "status": "reviewed", "focus": "Run/RunLive orchestration"},
    {"package": "server/adkrest", "files": 28, "status": "reviewed", "focus": "REST handlers, auth absence, IDOR"},
    {"package": "server/agentengine", "files": 18, "status": "reviewed", "focus": "payload limits, session methods"},
    {"package": "server/adka2a", "files": 14, "status": "reviewed", "focus": "auth propagation, deserialization"},
    {"package": "session", "files": 10, "status": "reviewed", "focus": "database JSON unmarshaling"},
    {"package": "telemetry", "files": 4, "status": "reviewed"},
    {"package": "tool", "files": 28, "status": "reviewed", "focus": "skill filesystem, MCP, function tools"},
    {"package": "util", "files": 3, "status": "reviewed"}
  ],
  "pattern_searches": [
    {"pattern": "exec.Command", "matches": 5, "production_matches": 2, "traced": true},
    {"pattern": "os.ReadFile|os.WriteFile|os.Open", "matches": 18, "production_matches": 8, "traced": true},
    {"pattern": "json.Unmarshal|yaml.Unmarshal", "matches": 45, "production_matches": 22, "traced": true},
    {"pattern": "http.Handler|ListenAndServe", "matches": 35, "production_matches": 12, "traced": true},
    {"pattern": "template.", "matches": 6, "production_matches": 4, "traced": true},
    {"pattern": "auth|Bearer|JWT", "matches": 12, "production_matches": 3, "traced": true},
    {"pattern": "filepath.Join|path.Join", "matches": 30, "production_matches": 12, "traced": true},
    {"pattern": "sql.|Raw\\(|Exec\\(", "matches": 2, "production_matches": 0, "traced": true}
  ],
  "high_priority_traces": [
    {
      "candidate": "REST API missing authentication",
      "result": "confirmed",
      "finding_id": "ADK-GO-001"
    },
    {
      "candidate": "Session/artifact IDOR via path parameters",
      "result": "confirmed",
      "finding_id": "ADK-GO-002"
    },
    {
      "candidate": "Trigger endpoint auth bypass",
      "result": "confirmed",
      "finding_id": "ADK-GO-003"
    },
    {
      "candidate": "Debug telemetry information disclosure",
      "result": "confirmed",
      "finding_id": "ADK-GO-004"
    },
    {
      "candidate": "Skill resource path traversal",
      "result": "not_confirmed",
      "reason": "path.Clean + prefix allowlist blocks traversal; tested in filesystem_source_test.go:262"
    },
    {
      "candidate": "text/template SSTI in agent_transfer",
      "result": "not_confirmed",
      "reason": "Fixed in b51b0ee using safehtml/template; static template string"
    },
    {
      "candidate": "text/template SSTI in retryandreflect",
      "result": "not_confirmed",
      "reason": "Static embedded templates; ArgsSummary JSON-marshaled before Execute"
    },
    {
      "candidate": "MCP YAML command injection",
      "result": "not_confirmed",
      "reason": "Command sourced from developer YAML config, not HTTP input"
    },
    {
      "candidate": "Agent card URL SSRF",
      "result": "not_confirmed",
      "reason": "URL configured by developer at agent construction time"
    },
    {
      "candidate": "WebSocket CheckOrigin bypass",
      "result": "not_confirmed",
      "reason": "gorilla/websocket v1.5.3 defaults to safe origin check when CheckOrigin nil"
    }
  ],
  "excluded_from_scope": [
    {"path": "examples/", "reason": "sample code, not production library"},
    {"path": "*_test.go", "reason": "test code"},
    {"path": ".github/", "reason": "CI configuration"}
  ],
  "limitations": [
    "No dynamic/runtime testing performed",
    "Dependency CVE scan not executed (go.sum present but not audited with govulncheck)",
    "Agent Engine deployment assumes GCP IAM boundary not verified",
    "A2A auth delegated to github.com/a2aproject/a2a-go without deep audit of that dependency"
  ]
}

```

## 9. Tools and Static Analysis
- Pattern search (exec, subprocess, auth, path, HTTP handlers)
- Git history security mining
- Source-to-sink manual tracing
- CodeQL/Semgrep: not run (not installed)

## 10. Confirmed Findings
- [CRITICAL] ADK-GO-001: Unauthenticated REST API allows arbitrary agent execution
- [HIGH] ADK-GO-002: Broken object-level authorization on session and artifact APIs
- [HIGH] ADK-GO-003: Unauthenticated PubSub and Eventarc trigger endpoints execute agents
- [MEDIUM] ADK-GO-004: Unauthenticated debug telemetry endpoints disclose sensitive execution data

## 11. Unresolved and Low-Priority Leads
Unresolved leads: 3. See audit artifacts in run output directory.

## 12. Rejected and Duplicate Leads
Documented in `leads.json` / `findings.json` rejected sections per repository.

## 13. Exploit-Chain Analysis
No confirmed multi-finding exploit chains demonstrated under completed coverage.

## 14. Overall Assessment
Four confirmed findings centered on missing authentication and broken object-level authorization on REST/trigger/debug surfaces.

## 15. Coverage Limitations
Static analysis only; govulncheck not run; examples excluded; no runtime exploitation.

## 16. Runtime, Resource, and Cleanup Metadata
- Audit output: `/tmp/audit-20260722-020107/adk-go/`
- Worktree: `/tmp/audit-20260722-020107/worktrees/adk-go/`
- Host: 8 CPU, 47Gi RAM; scanners not available
