# WebSocket /run_live Missing Origin Validation

## Summary

The WebSocket upgrader for `/run_live` does not set `CheckOrigin`, accepting connections from any Origin header.

## Affected Repository and Revision

- Repository: forked-oss/adk-go @ `81a63d8`

## Entry Point and Evidence Trace

1. `adk-go@81a63d8:server/adkrest/controllers/runtime.go:247` — `websocket.Upgrader` with no `CheckOrigin`
2. `adk-go@81a63d8:server/adkrest/controllers/runtime.go:268` — session params from query string

## Impact

Cross-site WebSocket hijacking in browser contexts; unauthenticated live agent access.

## CWE and CVSS

- CWE-346
- CVSS 4.0: **Medium (5.3)**

## Remediation

Set `CheckOrigin` to validate allowed origins; add authentication to WebSocket endpoint.
