# WebSocket /run_live Missing Origin Validation

## Summary
`/run_live` uses default `websocket.Upgrader` with no `CheckOrigin`, accepting cross-origin connections.

## Entry Point and Evidence Trace
- `adk-go@81a63d8:server/adkrest/controllers/runtime.go:248-251`

## Impact
Cross-origin WebSocket to live audio agent; session hijack if IDs known.

## CWE and CVSS
- CWE-346; CVSS 4.0: 5.3 Medium

## Remediation
Set `CheckOrigin` to validate allowed origins.
