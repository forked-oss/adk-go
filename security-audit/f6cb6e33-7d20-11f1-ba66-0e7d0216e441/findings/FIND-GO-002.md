# Unauthenticated REST/A2A API with Session IDOR

## Summary
All REST and A2A endpoints lack application-layer authentication. Session and artifact access use URL parameters without caller identity binding.

## Affected Repository and Revision
- Repository: https://github.com/forked-oss/adk-go
- Revision: `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Affected Feature
`adkrest` HTTP API, A2A JSON-RPC, session/artifact controllers.

## Threat Scenario
Network attacker invokes agents, reads/writes sessions and artifacts for any `(app_name, user_id, session_id)`.

## Root Cause
No auth middleware in router setup; no ownership checks on session/artifact operations.

## Entry Point and Evidence Trace
1. `adk-go@81a63d8:server/adkrest/handler.go:45-54` — routes without middleware
2. `adk-go@81a63d8:server/adkrest/controllers/sessions.go:41-163` — session CRUD
3. `adk-go@81a63d8:server/adkrest/controllers/artifacts.go:37-180` — artifact access
4. `adk-go@81a63d8:cmd/launcher/web/a2a/a2a.go:134-135` — A2A invoke

## Failed or Missing Protection
No authentication, no authorization, no session ownership validation.

## Impact
Full API access; cross-tenant session/artifact IDOR.

## CWE and CVSS
- CWE-306, CWE-639
- CVSS 4.0: 7.5 High

## Remediation
Add auth middleware; bind `user_id` to authenticated principal; deploy behind API gateway with IAM.

## Structured Evidence Record
- Attacker: unauthenticated network client
- Controlled value: `user_id`, `session_id` path parameters
