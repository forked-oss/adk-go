# Unauthenticated ADK REST API and trigger endpoints

## Summary
The ADK REST server (`server/adkrest`) registers agent execution, session management, artifact, debug, and trigger routes without authentication middleware. When the web launcher exposes the API beyond localhost, any client can invoke agents and triggers.

## Affected Repository and Revision
- Repository: forked-oss/adk-go
- Revision: 81a63d8feb7d713b1731f0c740d95574eb64dafa

## Affected Feature
ADK REST API (`/run`, `/run_sse`, `/run_live`, sessions, artifacts, `/trigger/pubsub`, `/trigger/eventarc`), AgentEngine API, A2A endpoints.

## Threat Scenario
API enabled via `web`, `full`, or `prod` launcher on a reachable interface. Attacker invokes agents, creates/deletes sessions, reads artifacts, and triggers event-driven runs without credentials.

## Root Cause
Route registration attaches handlers directly with no auth wrapper or identity middleware.

## Technical Details
- `adk-go@81a63d8:server/adkrest/internal/routers/routers.go:48-57` — routes registered without auth middleware
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:71-86` — `/run` accepts unauthenticated requests
- `adk-go@81a63d8:server/adkrest/controllers/triggers/pubsub.go:54-60` — PubSub trigger decodes JSON with no signature/JWT verification
- `adk-go@81a63d8:server/adkrest/controllers/triggers/eventarc.go:55` — Eventarc trigger similarly unauthenticated
- `user_id` taken from URL path without binding to authenticated principal: `adk-go@81a63d8:server/adkrest/internal/models/session.go:47`

## Entry Point and Evidence Trace
HTTP request → `SetupSubRouters` → handler (no auth) → `RuntimeAPIController.runAgent` / trigger controllers → `runner.Runner`

## Failed or Missing Protection
No API key, OAuth, mTLS, or session token validation at HTTP layer. CORS headers are not authentication (`cmd/launcher/web/api/api.go:54-66`).

## Proof of Concept
Not executed. Source-proven: any HTTP client reaching the bind address can POST to `/run` with arbitrary `userId`/`sessionId`.

## Impact
Unauthorized agent execution, session/artifact IDOR, resource consumption, trigger-driven agent runs.

## CWE and CVSS
- CWE-306: Missing Authentication for Critical Function
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N — 8.7 (High)

## Audit Priority
High — default launcher modes expose HTTP; Cloud Run deploy may compensate with IAM when configured.

## Disposition and Maintainer Context
Known recurring pattern across ADK SDKs. Cloud Run deploy uses `--no-allow-unauthenticated` when operator follows documented deploy path.

## Remediation
Add optional API authentication middleware; enforce IAM/mTLS at deployment; verify PubSub push JWT and Eventarc authenticity on trigger routes.

## References
- Evidence: `adk-go@81a63d8:server/adkrest/internal/routers/routers.go:48`
- Prior audit: security-audit/bc-c588ee6b-ad4a-48ae-9ac7-0f288cd121b4

## Limitations
Dynamic verification not performed; GCP IAM boundary for AgentEngine not tested.

## Structured Evidence Record
- Attacker starting privileges: unauthenticated network client
- Controlled channel: HTTP POST/GET/DELETE to API routes
- Controlled value: `userId`, `sessionId`, request body
- Entry point: `/run`, `/run_sse`, sessions, triggers
- Sink: `runner.Runner.Run`, session/artifact services
- Guards evaluated: none at HTTP layer
- Deployment prerequisite: API bound beyond localhost (common with `--host 0.0.0.0` or Cloud Run)
