# Cross-session state injection via HTTP stateDelta and session state

## Summary


**Severity:** HIGH | **CWE:** CWE-639 | **CVSS 4.0:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N (8.2)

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


**Execution trace:** POST /run body stateDelta → RunHandler.runAgent → runner.WithStateDelta → event.Actions.StateDelta → sessionService.AppendEvent → ExtractStateDeltas routes app:/user: keys to global stores (updateAppState/updateUserState). Alternate path: POST session create with state map containing app:/user: prefixes.

## Entry Point and Evidence Trace
- `adk-go@81a63d8:server/adkrest/internal/models/runtime.go:34`
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:83`
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:138`
- `adk-go@81a63d8:runner/runner.go:72`
- `adk-go@81a63d8:runner/runner.go:580`
- `adk-go@81a63d8:session/session.go:164`
- `adk-go@81a63d8:session/session.go:175`
- `adk-go@81a63d8:session/inmemory.go:247`
- `adk-go@81a63d8:session/inmemory.go:248`
- `adk-go@81a63d8:internal/sessionutils/utils.go:44`
- `adk-go@81a63d8:server/adkrest/controllers/sessions.go:48`
- `adk-go@81a63d8:server/adkrest/controllers/sessions.go:70`
- `adk-go@81a63d8:server/adkrest/internal/models/session.go:36`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.


## Impact
Attacker injects application-wide (app:) or user-wide (user:) state affecting all sessions/users sharing the app namespace. Can manipulate agent instructions, tool behavior, or stored preferences without authorization. Persists even if HTTP auth were added without state-scope guards.

## CWE and CVSS
- **CWE:** CWE-639
- **CVSS 4.0:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N (8.2)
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
  "id": "FIND-GO-002",
  "title": "Cross-session state injection via HTTP stateDelta and session state",
  "severity": "high",
  "cwe": "CWE-639",
  "evidence": [
    "adk-go@81a63d8:server/adkrest/internal/models/runtime.go:34",
    "adk-go@81a63d8:server/adkrest/controllers/runtime.go:83",
    "adk-go@81a63d8:server/adkrest/controllers/runtime.go:138",
    "adk-go@81a63d8:runner/runner.go:72",
    "adk-go@81a63d8:runner/runner.go:580",
    "adk-go@81a63d8:session/session.go:164",
    "adk-go@81a63d8:session/session.go:175",
    "adk-go@81a63d8:session/inmemory.go:247",
    "adk-go@81a63d8:session/inmemory.go:248",
    "adk-go@81a63d8:internal/sessionutils/utils.go:44",
    "adk-go@81a63d8:server/adkrest/controllers/sessions.go:48",
    "adk-go@81a63d8:server/adkrest/controllers/sessions.go:70",
    "adk-go@81a63d8:server/adkrest/internal/models/session.go:36"
  ]
}
```
