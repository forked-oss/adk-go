# WebSocket live endpoint missing origin validation

## Summary


**Severity:** MEDIUM | **CWE:** CWE-346 | **CVSS 4.0:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:R/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N (5.1)

## Affected Repository and Revision
- Repository: https://github.com/forked-oss/adk-go
- Revision: `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Affected Feature
ADK HTTP server and session state management

## Threat Scenario
An unauthenticated network attacker (or malicious web page via CORS/WebSocket) reaches the ADK development or production HTTP server and exploits missing authentication and/or state-scope controls.

## Root Cause
Server endpoints accept client-supplied identity (`user_id`, `session_id`) and state mutations without binding to an authenticated principal or validating state key scopes.

## Technical Details


**Execution trace:** GET /run_live?appName=&userId=&sessionId= → websocket.Upgrader (no CheckOrigin) → Upgrade → runner.RunLive. Unlike RunHandler, validateSessionExists is not called before upgrade.

## Entry Point and Evidence Trace
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:247`
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:248`
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:271`
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:289`
- `adk-go@81a63d8:server/adkrest/internal/routers/runtime.go:48`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.


## Impact
When the ADK server is network-reachable, a malicious web page can open a cross-origin WebSocket to drive live agent audio sessions. Combined with FIND-GO-001 (no auth), enables cross-site live agent interaction.

## CWE and CVSS
- **CWE:** CWE-346
- **CVSS 4.0:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:R/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N (5.1)
- **Attacker prerequisites:** Network-reachable ADK HTTP server without perimeter authentication

## Audit Priority
High — affects default network-exposed deployment patterns (bind 0.0.0.0, Cloud Run without IAM).

## Disposition and Maintainer Context
New finding. ADK HTTP servers are documented primarily for local development; production deployments are expected to use perimeter authentication (Cloud Run IAM, API gateway). The framework does not enforce this at the application layer.

## Remediation
Add authentication middleware; strip or reject app:/user: keys from HTTP state; bind userId to authenticated principal.

## References
- Evidence files under `/tmp/audit-20260803-020231-8cbd/evidence/adk-go/`

## Limitations
Static analysis only; no dynamic exploitation performed.

## Structured Evidence Record
```json
{
  "id": "FIND-GO-003",
  "title": "WebSocket live endpoint missing origin validation",
  "severity": "medium",
  "cwe": "CWE-346",
  "evidence": [
    "adk-go@81a63d8:server/adkrest/controllers/runtime.go:247",
    "adk-go@81a63d8:server/adkrest/controllers/runtime.go:248",
    "adk-go@81a63d8:server/adkrest/controllers/runtime.go:271",
    "adk-go@81a63d8:server/adkrest/controllers/runtime.go:289",
    "adk-go@81a63d8:server/adkrest/internal/routers/runtime.go:48"
  ]
}
```
