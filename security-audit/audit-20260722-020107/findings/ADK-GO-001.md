# Unauthenticated REST API allows arbitrary agent execution

## Summary
The ADK REST server exposes agent execution (`POST /run`) and related APIs without authentication middleware.

## Affected Repository and Revision
- Repository: forked-oss/adk-go @ 81a63d8feb7d713b1731f0c740d95574eb64dafa

## Entry Point and Evidence Trace
1. `adk-go@81a63d8:server/adkrest/internal/routers/runtime.go:39` — POST /run route
2. `adk-go@81a63d8:server/adkrest/internal/routers/routers.go:51-57` — no auth middleware
3. `adk-go@81a63d8:cmd/launcher/web/api/api.go:96` — CORS only
4. `adk-go@81a63d8:server/adkrest/controllers/runtime.go:86` — `r.Run()` sink

## Impact
Remote attackers can invoke agents, trigger tools, consume API quotas, and access session state.

## CWE and CVSS
- CWE-306: Missing Authentication for Critical Function
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N (9.3 Critical)

## Remediation
Add authentication middleware (API keys, OIDC, or mTLS) for all production-exposed endpoints.
