# REST API, A2A, and WebSocket Endpoints Lack Authentication

## Summary

The ADK REST server registers session management, agent execution, artifact, and A2A routes without any authentication middleware, allowing any network client to invoke agents and manipulate sessions.

## Affected Repository and Revision

- Repository: forked-oss/adk-go
- Revision: `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Affected Feature

ADK REST API (`server/adkrest`), A2A JSON-RPC (`cmd/launcher/web/a2a`)

## Threat Scenario

An attacker reaching the HTTP port calls `POST /api/run`, creates/deletes sessions, reads artifacts, or invokes A2A endpoints without credentials.

## Root Cause

`NewServer` wires routers directly to controllers with no auth layer (`handler.go:45-54`). Only request-logging middleware is applied in the web launcher.

## Entry Point and Evidence Trace

1. `setupRouter` registers Sessions, Runtime, Apps, Debug, Artifacts routers (`handler.go:48-54`)
2. `RunHandler` / `RunSSEHandler` / `RunLiveHandler` execute agents (`routers/runtime.go`)
3. A2A `NewJSONRPCHandler` mounted without auth (`a2a.go:134-135`)

Evidence: `adk-go@81a63d8:server/adkrest/handler.go:45-54`, `adk-go@81a63d8:server/adkrest/controllers/runtime.go:37-52`

## Failed or Missing Protection

No API key, JWT, session cookie, or mTLS enforcement at application layer.

## Proof of Concept

Not executed. Route registration and handler implementations confirm absence of auth checks.

## Impact

Full agent execution, session CRUD, artifact access, and A2A RPC for any network client when server is exposed.

## CWE and CVSS

- **CWE:** CWE-306
- **CVSS 4.0:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N` — **8.7 (High)**

## Audit Priority

High

## Disposition and Maintainer Context

New. Cloud Run deploy defaults to authenticated access but application does not enforce independently.

## Remediation

Add authentication middleware; bind to localhost by default; document production deployment requirements in SECURITY.md.

## References

- `server/adkrest/handler.go`
- `cmd/launcher/web/web.go:264-267`
- `server/adkrest/internal/routers/`

## Limitations

Perimeter IAM not tested.

## Structured Evidence Record

```json
{
  "id": "FIND-GO-002",
  "truth": "confirmed",
  "attacker_privileges": "none",
  "controlled_channel": "HTTP request parameters and body",
  "entry_point": "POST /api/run, /api/run_sse, /api/run_live, A2A invoke",
  "sink": "RuntimeAPIController agent execution",
  "evidence": ["adk-go@81a63d8:server/adkrest/handler.go:45-54"]
}
```
