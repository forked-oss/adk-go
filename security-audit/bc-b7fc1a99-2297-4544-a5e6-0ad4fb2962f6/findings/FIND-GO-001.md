# Unauthenticated PubSub and Eventarc Trigger Endpoints Allow Arbitrary Agent Execution

## Summary

The PubSub and Eventarc trigger HTTP handlers accept POST requests without authentication or push-token verification, then invoke `RunAgent` with attacker-controlled message content.

## Affected Repository and Revision

- Repository: forked-oss/adk-go
- Revision: `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Affected Feature

Event-driven agent triggers (`server/adkrest/controllers/triggers/`)

## Threat Scenario

An attacker who can reach the ADK HTTP port sends a forged PubSub or Eventarc push payload to `/api/apps/{app_name}/trigger/pubsub` or `/api/apps/{app_name}/trigger/eventarc`, causing the server to execute the target agent with arbitrary message content.

## Root Cause

Trigger handlers decode the request body and call `RunAgent` without verifying PubSub push JWT, Eventarc OIDC token, or any shared secret.

## Technical Details

`PubSubTriggerHandler` parses JSON, derives `userID` from `req.Subscription` (or defaults to `"pubsub-caller"`), and invokes the agent runner. No auth middleware is registered on the trigger router.

## Entry Point and Evidence Trace

1. Attacker POSTs to `/api/apps/{app_name}/trigger/pubsub`
2. `PubSubTriggerHandler` decodes body (`pubsub.go:54-60`)
3. `messageContentFromPubSub` extracts message (`pubsub.go:62-66`)
4. `c.runner.RunAgent(r.Context(), appName, userID, agentMessage)` (`pubsub.go:85`)

Evidence: `adk-go@81a63d8:server/adkrest/controllers/triggers/pubsub.go:54-90`

Eventarc handler mirrors this pattern at `eventarc.go:55-136`.

## Failed or Missing Protection

- No Pub/Sub push JWT validation
- No Eventarc OIDC verification
- No API key or mTLS requirement

## Proof of Concept

Not executed. Source trace confirms reachable path from unauthenticated HTTP POST to agent execution.

## Impact

Unauthorized agent execution, potential LLM cost abuse, tool invocation (MCP, function tools), and session side effects under derived `user_id`.

## CWE and CVSS

- **CWE:** CWE-306 (Missing Authentication for Critical Function)
- **CVSS 4.0:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:L/VA:L/SC:N/SI:N/SA:N` — **6.9 (Medium)** per CVSS calculator; audit priority elevated to **High** due to direct agent execution capability.

## Audit Priority

High — single-request agent execution without credentials when triggers are enabled and server is network-reachable.

## Disposition and Maintainer Context

New finding. Deploy documentation implies GCP perimeter protection; application code does not enforce it.

## Remediation

1. Verify Pub/Sub push JWT (`Authorization: Bearer`) per Google documentation.
2. Verify Eventarc OIDC tokens on incoming requests.
3. Gate trigger routes behind authenticated reverse proxy or disable in non-GCP deployments.
4. Rate-limit and audit trigger invocations.

## References

- `server/adkrest/controllers/triggers/pubsub.go`
- `server/adkrest/controllers/triggers/eventarc.go`
- `cmd/launcher/web/triggers/pubsub/pubsub.go:129`

## Limitations

PoC not executed; impact of tool access depends on agent configuration.

## Structured Evidence Record

```json
{
  "id": "FIND-GO-001",
  "truth": "confirmed",
  "attacker_privileges": "none",
  "controlled_channel": "HTTP POST body",
  "entry_point": "/api/apps/{app_name}/trigger/pubsub",
  "sink": "RetriableRunner.RunAgent",
  "evidence": ["adk-go@81a63d8:server/adkrest/controllers/triggers/pubsub.go:54-90"]
}
```
