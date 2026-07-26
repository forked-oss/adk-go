# Unauthenticated PubSub/Eventarc Webhook Triggers

## Summary
The `full` launcher exposes PubSub and Eventarc trigger endpoints that accept unauthenticated HTTP POST requests and invoke agent execution without signature, bearer token, or OIDC validation.

## Affected Repository and Revision
- Repository: https://github.com/forked-oss/adk-go
- Revision: `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Affected Feature
PubSub and Eventarc trigger handlers in `server/adkrest/controllers/triggers/`.

## Threat Scenario
An attacker with network access to a deployment using the `full` launcher sends crafted trigger requests to execute agents, incur LLM costs, and invoke configured tools.

## Root Cause
No authentication middleware or push-token verification on trigger routes.

## Technical Details
`PubSubTriggerHandler` decodes JSON and calls `runner.RunAgent` directly.

## Entry Point and Evidence Trace
1. `adk-go@81a63d8:server/adkrest/controllers/triggers/pubsub.go:54` — handler entry
2. `adk-go@81a63d8:server/adkrest/controllers/triggers/pubsub.go:85` — `RunAgent` sink
3. `adk-go@81a63d8:server/adkrest/controllers/triggers/eventarc.go:55` — Eventarc equivalent
4. `adk-go@81a63d8:cmd/launcher/web/triggers/pubsub/pubsub.go:129` — route registration

## Failed or Missing Protection
No OIDC token validation, no PubSub push verification, no API key check.

## Proof of Concept
Not executed (network deployment required). Source-proven: handler accepts arbitrary JSON body and invokes agent.

## Impact
Unauthenticated remote agent invocation, LLM cost abuse, arbitrary tool execution when MCP/tools configured.

## CWE and CVSS
- CWE-306: Missing Authentication for Critical Function
- CVSS 4.0: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N (7.1 High)

## Audit Priority
High — reachable in `full` launcher deployments.

## Disposition and Maintainer Context
No SECURITY.md. Framework assumes perimeter auth at deployment layer.

## Remediation
Add OIDC/PubSub push verification; require API key or mTLS; disable triggers in production without auth middleware.

## References
- `server/adkrest/controllers/triggers/pubsub.go`
- `cmd/launcher/full/full.go`

## Limitations
Exploit not demonstrated against live deployment.

## Structured Evidence Record
- Attacker privileges: none (unauthenticated)
- Controlled channel: HTTP POST body
- Entry point: `/api/apps/{app}/trigger/pubsub`
- Sink: `RunAgent`
