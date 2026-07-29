# WebSocket live endpoint missing origin validation

## Summary
The `/run_live` WebSocket endpoint uses a default `websocket.Upgrader` without `CheckOrigin`, accepting connections from any origin when combined with missing authentication.

## Affected Repository and Revision
- Repository: forked-oss/adk-go
- Revision: 81a63d8feb7d713b1731f0c740d95574eb64dafa

## Affected Feature
`RunLiveHandler` WebSocket upgrade for live agent audio/streaming.

## Threat Scenario
Malicious web page opens WebSocket to victim's ADK server (if reachable), driving live agent sessions cross-origin.

## Root Cause
`websocket.Upgrader` instantiated without `CheckOrigin` callback.

## Technical Details
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:247-251` — `Upgrader` with buffer sizes only, no `CheckOrigin`
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:289-306` — `RunLiveHandler` does not call `validateSessionExists` (asymmetric with `RunHandler`)

## Entry Point and Evidence Trace
GET `/run_live?appName=...&userId=...&sessionId=...` → WebSocket upgrade → `RunLive`

## Failed or Missing Protection
No origin allowlist. No WebSocket authentication token.

## Impact
Cross-site WebSocket hijacking enabling unauthorized live agent interaction when server is network-reachable.

## CWE and CVSS
- CWE-346: Origin Validation Error
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:R/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N — 5.1 (Medium)

## Audit Priority
Medium — requires network reachability and user interaction (visiting attacker page).

## Remediation
Set `CheckOrigin` to validate allowed origins; add WebSocket authentication; align session validation with `RunHandler`.

## References
- Evidence: `adk-go@81a63d8:server/adkrest/controllers/runtime.go:248`

## Limitations
Cross-origin attack requires server reachable from victim browser; localhost-only deployments reduce exposure.

## Structured Evidence Record
- Attacker starting privileges: unauthenticated; requires victim browser
- Controlled channel: cross-origin WebSocket from malicious page
- Entry point: GET `/run_live`
- Sink: `runner.RunLive`
- Guards evaluated: none
