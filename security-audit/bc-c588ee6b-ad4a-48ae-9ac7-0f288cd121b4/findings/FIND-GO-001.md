# Unauthenticated ADK REST API and trigger endpoints

## Summary
The ADK REST server (`server/adkrest`) registers agent execution, session management, artifact, debug, and trigger routes without authentication middleware. When the web launcher exposes the API beyond localhost, any client can invoke agents and triggers.

## Affected Repository and Revision
- Repository: forked-oss/adk-go
- Revision: 81a63d8feb7d713b1731f0c740d95574eb64dafa

## Affected Feature
ADK REST API (`/run`, `/run_sse`, `/run_live`, sessions, artifacts, `/trigger/pubsub`, `/trigger/eventarc`).

## Threat Scenario
API enabled via `web` or `prod` launcher on a reachable interface. Attacker invokes agents, creates sessions, and triggers event-driven runs without credentials.

## Technical Details
- `server/adkrest/handler.go` — no auth middleware
- `server/adkrest/controllers/triggers/pubsub.go:53-90` — no signature verification
- `cmd/adkgo/internal/deploy/cloudrun/cloudrun.go:250` — deploy uses `--no-allow-unauthenticated` for Cloud Run service (compensating control when used)

Evidence: `adk-go@81a63d8:server/adkrest/controllers/triggers/pubsub.go:53`

## Impact
Unauthorized agent execution, data access via sessions/artifacts, resource consumption.

## CWE and CVSS
- CWE-306
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N (8.7 High)

## Remediation
Add optional API authentication; enforce IAM/mTLS at deployment; verify trigger authenticity (Pub/Sub push auth).
