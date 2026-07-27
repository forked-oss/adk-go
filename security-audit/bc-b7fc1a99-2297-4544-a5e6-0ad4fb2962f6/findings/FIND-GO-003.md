# Debug Telemetry Endpoints Expose OTel Spans Without Authentication

## Summary

`GET /debug/trace/{event_id}` and `GET /debug/trace/session/{session_id}` return OpenTelemetry span data including LLM and tool operation details without authentication.

## Affected Repository and Revision

- Repository: forked-oss/adk-go
- Revision: `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Affected Feature

Debug API (`server/adkrest/controllers/debug.go`, `routers/debug.go`)

## Threat Scenario

An unauthenticated client enumerates `event_id` or `session_id` values and retrieves internal telemetry including tool inputs/outputs and model call metadata.

## Root Cause

Debug router registered in main server setup without auth or environment gating.

## Entry Point and Evidence Trace

Evidence: `adk-go@81a63d8:server/adkrest/handler.go:52`, `adk-go@81a63d8:server/adkrest/controllers/debug.go:48-99`

## Failed or Missing Protection

No authentication; prod launcher still mounts debug routes via `adkrest.NewServer`.

## Impact

Information disclosure of agent execution internals, potential prompt/tool data leakage.

## CWE and CVSS

- **CWE:** CWE-200 (Exposure of Sensitive Information)
- **CVSS 4.0:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N` — **5.3 (Medium)**

## Audit Priority

Medium

## Remediation

Disable debug routes in production launcher; require authentication; redact sensitive span attributes.

## Structured Evidence Record

```json
{"id": "FIND-GO-003", "truth": "confirmed", "entry_point": "GET /debug/trace/*", "evidence": ["adk-go@81a63d8:server/adkrest/controllers/debug.go:48-99"]}
```
