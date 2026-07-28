# Cross-session state injection via HTTP stateDelta

## Summary
REST handlers accept `stateDelta` in run requests and pass it to the runner. Session services extract `app:` and `user:` prefixed keys into application-wide and user-wide state stores shared across sessions.

## Affected Repository and Revision
- Repository: forked-oss/adk-go
- Revision: 81a63d8feb7d713b1731f0c740d95574eb64dafa

## Technical Details
- `server/adkrest/controllers/runtime.go:83-84` — `WithStateDelta`
- `session/inmemory.go:247-248` — `ExtractStateDeltas` routes app/user keys

Evidence: `adk-go@81a63d8:server/adkrest/controllers/runtime.go:83`, `adk-go@81a63d8:session/inmemory.go:247`

## Impact
Cross-session / cross-user state tampering when combined with unauthenticated API access.

## CWE and CVSS
- CWE-284
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N (8.2 High)

## Remediation
Reject `app:`/`user:` keys in HTTP-sourced state deltas; align with pending Java `CallerStateGuard` pattern.
