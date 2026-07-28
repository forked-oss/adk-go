# WebSocket live endpoint missing origin validation

## Summary
`RunLiveHandler` uses `websocket.Upgrader` without `CheckOrigin`, accepting cross-origin WebSocket upgrades from any origin.

## Affected Repository and Revision
- Repository: forked-oss/adk-go
- Revision: 81a63d8feb7d713b1731f0c740d95574eb64dafa

## Technical Details
`server/adkrest/controllers/runtime.go:248-251` — Upgrader with no CheckOrigin.

Evidence: `adk-go@81a63d8:server/adkrest/controllers/runtime.go:248`

## Impact
Cross-site WebSocket hijacking when victims visit malicious pages while authenticated to the API origin (or combined with missing auth, direct abuse).

## CWE and CVSS
- CWE-346
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:R/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N (5.1 Medium)

## Remediation
Set `CheckOrigin` to validate against configured allowed origins.
