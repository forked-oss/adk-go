# Cross-session state injection via HTTP stateDelta

## Summary
HTTP clients can inject arbitrary session state including `app:` and `user:` prefixed keys via `stateDelta` in `/run` requests and `state`/`events` in session creation, escalating to application-wide or user-wide state without authorization.

## Affected Repository and Revision
- Repository: forked-oss/adk-go
- Revision: 81a63d8feb7d713b1731f0c740d95574eb64dafa

## Affected Feature
`RunAgentRequest.stateDelta`, `CreateSessionRequest.state`/`events`, session event persistence.

## Threat Scenario
Attacker with network access to the API injects `{"app:system_prompt": "malicious"}` or `{"user:prefs": {...}}` via `/run` or session create, modifying global state affecting other sessions/users.

## Root Cause
HTTP ingress passes `stateDelta` directly to runner without prefix validation or caller authorization. Session service routes prefixed keys to global stores on event append.

## Technical Details
- `adk-go@81a63d8:server/adkrest/internal/models/runtime.go:23-35` — `StateDelta *map[string]any` in request model
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:83-85` — passed to `runner.WithStateDelta` without validation
- `adk-go@81a63d8:runner/runner.go:580-582` — applied to event actions
- `adk-go@81a63d8:session/session.go:164-175` — `app:`, `user:`, `temp:` prefix constants; no ingress guard
- `adk-go@81a63d8:server/adkrest/controllers/sessions.go:48-79` — session create accepts arbitrary `state` and `events`

## Entry Point and Evidence Trace
POST `/run` → `RunHandler` → `runAgent` → `runner.WithStateDelta` → event `Actions.StateDelta` → session persistence with prefix routing

## Failed or Missing Protection
No CallerStateGuard equivalent. `temp:` keys stripped on persist but `app:`/`user:` honored. No binding between authenticated identity and state scope.

## Proof of Concept
Not executed. Source-proven path from HTTP body to global state stores.

## Impact
Cross-user/cross-session agent behavior manipulation, privilege escalation within agent runtime, data integrity compromise.

## CWE and CVSS
- CWE-639: Authorization Bypass Through User-Controlled Key
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N — 8.2 (High)

## Audit Priority
High — exploitable whenever API is network-reachable; independent of missing auth (would persist even with weak auth).

## Remediation
Reject client-supplied `stateDelta` keys with `app:`/`user:` prefixes at HTTP boundary; bind state mutations to authenticated principal scope.

## References
- Evidence: `adk-go@81a63d8:server/adkrest/controllers/runtime.go:83`

## Limitations
Exact agent behavior impact depends on agent logic consuming affected state keys.

## Structured Evidence Record
- Attacker starting privileges: unauthenticated or any API client
- Controlled channel: HTTP JSON `stateDelta` / session `state`
- Controlled value: arbitrary state keys including `app:*`, `user:*`
- Entry point: POST `/run`, POST sessions
- Sink: global app/user state stores via session event append
- Guards evaluated: `temp:` prefix stripping only (insufficient)
