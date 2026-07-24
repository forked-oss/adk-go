# Unauthenticated PubSub and Eventarc Trigger Endpoints

## Summary
Go ADK trigger handlers decode JSON and invoke agents without application-layer authentication or push-token verification.

## Affected Repository and Revision
forked-oss/adk-go @ `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Entry Point and Evidence Trace
- `PubSubTriggerHandler` — `server/adkrest/controllers/triggers/pubsub.go:54-90`
- `EventarcTriggerHandler` — `server/adkrest/controllers/triggers/eventarc.go:55-136`
- Directly calls `c.runner.RunAgent` with no auth

## Impact
Remote agent invocation, LLM cost abuse, tool execution when triggers exposed.

## CWE and CVSS
CWE-306; CVSS 4.0 High 8.2

## Remediation
Implement Pub/Sub JWT and Eventarc OIDC verification middleware.
