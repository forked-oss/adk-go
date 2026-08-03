# Unauthenticated ADK REST API and trigger endpoints

## Summary


**Severity:** HIGH | **CWE:** CWE-306 | **CVSS 4.0:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N (8.7)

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


**Execution trace:** HTTP request → routers.SetupSubRouters (no auth middleware) → controller handler → session/artifact/runner services. Triggers: POST /apps/{app_name}/trigger/pubsub|eventarc → RetriableRunner.RunAgent → runner.Runner.Run. Identity (user_id, session_id) taken from URL/JSON without principal binding.

## Entry Point and Evidence Trace
- `adk-go@81a63d8:server/adkrest/internal/routers/routers.go:48`
- `adk-go@81a63d8:server/adkrest/internal/routers/routers.go:51`
- `adk-go@81a63d8:server/adkrest/handler.go:48`
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:53`
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:71`
- `adk-go@81a63d8:server/adkrest/controllers/sessions.go:41`
- `adk-go@81a63d8:server/adkrest/controllers/artifacts.go:37`
- `adk-go@81a63d8:server/adkrest/controllers/debug.go:49`
- `adk-go@81a63d8:server/adkrest/controllers/triggers/pubsub.go:54`
- `adk-go@81a63d8:server/adkrest/controllers/triggers/eventarc.go:55`
- `adk-go@81a63d8:server/adkrest/internal/models/session.go:47`
- `adk-go@81a63d8:cmd/launcher/prod/prod.go:28`
- `adk-go@81a63d8:cmd/launcher/web/triggers/pubsub/pubsub.go:129`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.


## Impact
Any network client reaching the bind address can invoke agents, create/read/delete arbitrary sessions and artifacts (IDOR), consume LLM quota, trigger event-driven agent runs, and read debug telemetry. Cloud Run deploy may mitigate with IAM when --no-allow-unauthenticated is used.

## CWE and CVSS
- **CWE:** CWE-306
- **CVSS 4.0:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N (8.7)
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
  "id": "FIND-GO-001",
  "title": "Unauthenticated ADK REST API and trigger endpoints",
  "severity": "high",
  "cwe": "CWE-306",
  "evidence": [
    "adk-go@81a63d8:server/adkrest/internal/routers/routers.go:48",
    "adk-go@81a63d8:server/adkrest/internal/routers/routers.go:51",
    "adk-go@81a63d8:server/adkrest/handler.go:48",
    "adk-go@81a63d8:server/adkrest/controllers/runtime.go:53",
    "adk-go@81a63d8:server/adkrest/controllers/runtime.go:71",
    "adk-go@81a63d8:server/adkrest/controllers/sessions.go:41",
    "adk-go@81a63d8:server/adkrest/controllers/artifacts.go:37",
    "adk-go@81a63d8:server/adkrest/controllers/debug.go:49",
    "adk-go@81a63d8:server/adkrest/controllers/triggers/pubsub.go:54",
    "adk-go@81a63d8:server/adkrest/controllers/triggers/eventarc.go:55",
    "adk-go@81a63d8:server/adkrest/internal/models/session.go:47",
    "adk-go@81a63d8:cmd/launcher/prod/prod.go:28",
    "adk-go@81a63d8:cmd/launcher/web/triggers/pubsub/pubsub.go:129"
  ]
}
```
