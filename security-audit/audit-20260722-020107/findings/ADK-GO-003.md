# Unauthenticated PubSub and Eventarc trigger endpoints execute agents

## Summary
Trigger handlers accept unauthenticated HTTP requests and execute agents from attacker-controlled payloads.

## Evidence
- `adk-go@81a63d8:cmd/launcher/web/triggers/pubsub/pubsub.go:129`
- `adk-go@81a63d8:server/adkrest/controllers/triggers/triggers.go:91`
- `adk-go@81a63d8:server/adkrest/controllers/triggers/eventarc.go:55,131`

## CWE and CVSS
- CWE-306 — CVSS 8.7 High

## Remediation
Verify PubSub push OIDC tokens, Eventarc signatures, or shared secrets before agent execution.
