# Unauthenticated Trigger Webhooks Invoke Agents

## Summary

Pub/Sub and Eventarc trigger HTTP endpoints accept unauthenticated POST requests and directly invoke `RunAgent`, enabling remote agent execution without push token or OIDC verification.

## Affected Repository and Revision

- Repository: forked-oss/adk-go
- Revision: `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Affected Feature

Trigger controllers mounted by the full launcher at `/apps/{app_name}/trigger/pubsub` and `/apps/{app_name}/trigger/eventarc`.

## Threat Scenario

An attacker with network access to an ADK server with triggers enabled sends crafted POST requests to invoke agents, incurring LLM costs and triggering tool side effects.

## Root Cause

Trigger handlers decode request bodies and call `runner.RunAgent` without verifying Pub/Sub push JWT or Eventarc OIDC tokens.

## Technical Details

`PubSubTriggerHandler` decodes JSON and immediately runs the agent. `EventarcTriggerHandler` similarly processes CloudEvents without signature verification.

## Entry Point and Evidence Trace

1. `adk-go@81a63d8:server/adkrest/controllers/triggers/pubsub.go:54` — handler entry, no auth
2. `adk-go@81a63d8:server/adkrest/controllers/triggers/pubsub.go:85` — `RunAgent` sink
3. `adk-go@81a63d8:server/adkrest/controllers/triggers/eventarc.go:55` — Eventarc handler, no OIDC check

## Failed or Missing Protection

No JWT/OIDC middleware, no shared-secret validation, no IP allowlisting at application layer.

## Proof of Concept

Not executed. Source trace confirms unauthenticated path from HTTP POST to `RunAgent`.

## Impact

Unauthorized agent execution, LLM API cost abuse, tool-mediated data exfiltration or modification.

## CWE and CVSS

- CWE-306: Missing Authentication for Critical Function
- CVSS 4.0: `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N` — **High (8.7)**

## Audit Priority

High — directly enables remote code paths through agent tools.

## Disposition and Maintainer Context

Prior audit documented same finding. Cloud Run IAM may protect deployments but trigger endpoints bypass typical API auth patterns.

## Remediation

1. Verify Pub/Sub push JWT (`Authorization: Bearer`) per Google documentation
2. Verify Eventarc OIDC tokens on incoming requests
3. Document requirement for authenticated trigger ingress

## References

- Google Pub/Sub push authentication documentation

## Limitations

Dynamic exploit not demonstrated; reachability assumes triggers enabled and server network-exposed.

## Structured Evidence Record

```json
{
  "id": "FIND-GO-001",
  "truth": "confirmed",
  "severity": "high",
  "cwe": "CWE-306",
  "entry_point": "POST /apps/{app_name}/trigger/pubsub",
  "sink": "runner.RunAgent",
  "evidence": [
    "adk-go@81a63d8:server/adkrest/controllers/triggers/pubsub.go:54",
    "adk-go@81a63d8:server/adkrest/controllers/triggers/pubsub.go:85",
    "adk-go@81a63d8:server/adkrest/controllers/triggers/eventarc.go:55"
  ]
}
```
