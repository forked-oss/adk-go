# Broken object-level authorization on session and artifact APIs

## Summary
Session and artifact handlers use attacker-supplied `user_id`/`session_id` path parameters without binding to authenticated caller identity.

## Evidence
- `adk-go@81a63d8:server/adkrest/controllers/sessions.go:121` — sessionService.Get with path params
- `adk-go@81a63d8:server/adkrest/controllers/artifacts.go:48` — artifactService.Load

## CWE and CVSS
- CWE-639: Authorization Bypass Through User-Controlled Key
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N (8.2 High)

## Remediation
Bind resource access to authenticated principal; reject cross-tenant path parameter mismatches.
