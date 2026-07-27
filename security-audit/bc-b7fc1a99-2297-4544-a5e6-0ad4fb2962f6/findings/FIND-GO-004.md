# WebSocket Upgrader Omits Origin Validation

## Summary

`RunLiveHandler` creates a `websocket.Upgrader` without setting `CheckOrigin`, allowing cross-origin WebSocket connections to the live agent endpoint.

## Affected Repository and Revision

- Repository: forked-oss/adk-go
- Revision: `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Affected Feature

WebSocket live execution (`server/adkrest/controllers/runtime.go`)

## Threat Scenario

A malicious web page in the victim's browser opens a WebSocket to `/api/run_live` and interacts with the agent using guessed or leaked session parameters.

## Root Cause

```go
upgrader := websocket.Upgrader{
    ReadBufferSize:  1024,
    WriteBufferSize: 1024,
}
```
No `CheckOrigin` callback defined.

Evidence: `adk-go@81a63d8:server/adkrest/controllers/runtime.go:248-251`

## Impact

Cross-origin WebSocket abuse when combined with FIND-GO-002 (no auth).

## CWE and CVSS

- **CWE:** CWE-346 (Origin Validation Error)
- **CVSS 4.0:** `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:R/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N` — **4.8 (Medium)**

## Remediation

Set `CheckOrigin` to validate against configured allowed origins.

## Structured Evidence Record

```json
{"id": "FIND-GO-004", "truth": "confirmed", "evidence": ["adk-go@81a63d8:server/adkrest/controllers/runtime.go:248-251"]}
```
