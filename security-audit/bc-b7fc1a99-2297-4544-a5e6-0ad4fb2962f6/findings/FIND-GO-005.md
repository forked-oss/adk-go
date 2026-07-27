# Session and Artifact APIs Use Client-Supplied user_id Without Authorization

## Summary

Session and artifact REST endpoints accept `user_id` as a URL path parameter with no verification that the caller owns that identity, enabling cross-user session and artifact access (IDOR).

## Affected Repository and Revision

- Repository: forked-oss/adk-go
- Revision: `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Affected Feature

Sessions API (`routers/sessions.go`), Artifacts API (`routers/artifacts.go`)

## Threat Scenario

Attacker calls `GET /api/apps/{app}/users/{victim_user_id}/sessions/{session_id}` or artifact endpoints with arbitrary `user_id` values.

## Root Cause

No authentication binds HTTP requests to a principal; `user_id` is treated as authoritative from the URL.

Evidence: `adk-go@81a63d8:server/adkrest/internal/routers/sessions.go:37-64`, `artifacts.go:36-58`

## Impact

Read, modify, or delete other users' sessions and artifacts when server is exposed.

## CWE and CVSS

- **CWE:** CWE-639 (Authorization Bypass Through User-Controlled Key)
- **CVSS 4.0:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N` — **7.1 (High)** — reported as Medium due to prerequisite of network access without perimeter auth (compound with FIND-GO-002).

## Audit Priority

Medium (standalone); High when chained with missing server auth.

## Remediation

Implement authentication and enforce object-level authorization on `user_id` and `session_id`.

## Structured Evidence Record

```json
{"id": "FIND-GO-005", "truth": "confirmed", "controlled_value": "user_id path parameter", "evidence": ["adk-go@81a63d8:server/adkrest/internal/routers/sessions.go:37-64"]}
```
