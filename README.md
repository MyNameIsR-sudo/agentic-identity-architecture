# AATS — Agentic Auth Tracking System

## The core problem

Agents running on servers — cloud or bare metal — have no identity to start with. No browser, no device, no pre-provisioned credential. Before any agent-to-agent communication can happen, three things need to be solved:

1. **Who is this agent?** — identity with nothing to start from  
2. **Is it allowed to talk to this system?** — scoped trust, not blanket access  
3. **How does this scale to millions of interactions?** — no per-request auth overhead

---

## End-to-end flow

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 PHASE 0 — REGISTRATION (human-gated for agent types)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Agent A ──── register ──────────────────▶ AATS ◀──── register ──── Agent B

                │                            │

    generates own EC key pair           stores public keys

    submits public key only             in JWKS endpoint

    keeps private key locally                │

    (never shared with AATS)            human-gated approval

                                        for new agent types,

                                        auto-registration for

                                        approved instances

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 PHASE 1 — INITIAL IDENTITY (once per deployment)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Cloud (Kubernetes):

  Orchestrator ── attest workload ──▶ SPIRE

                   platform sig        │

                                       │ issues SPIFFE identity

                                       ▼

              Agent uses SPIFFE to register with AATS

  Bare metal — Option A (TPM):

  TPM chip ── hardware attestation ──▶ SPIRE TPM attestor

                                        │

                                        │ verifies hardware identity

                                        │ issues SPIFFE identity

                                        ▼

              Agent uses SPIFFE to register with AATS

  Bare metal — Option B (Bootstrap token):

  Ops team ── injects one-time token ──▶ Server (via Vault)

              during provisioning         │

                                          │ agent reads token at boot

                                          │ registers with AATS

                                          │ token immediately invalidated

                                          ▼

              Agent registered, normal AATS flows apply

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 PHASE 2 — AGENT-TO-AGENT CALLS (millions of interactions)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Agent A self-mints JWT:

    iss: Agent A (registered issuer)

    aud: Agent B (pre-approved target)

    kid: key ID for this trust relationship

    jti: unique per token (replay prevention)

    nbf: short validity window (30-60 sec)

  Agent A ── API call + Bearer JWT ──────────────────────▶ Agent B

                                                            │

                                         fetch public key from AATS

                                         JWKS endpoint (cached)

                                                            │

                                         verify EC signature locally

                                         NO round-trip to AATS

                                                            │

                                         check aud + exp + jti

                                         write to audit log

                                                            │

  Agent A ◀── response ──────────────────────────────────

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 PHASE 3 — OBO FLOW (when human context is required)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  When an agent acts on behalf of a human user:

  User authenticates ──▶ Workflow calls AATS with user token

                           │

                           │ AATS validates user token against IDP

                           │ mints context token:

                           │   sub: Agent A

                           │   act: user ID

                           │   wid: workflow ID

                           │   signed by AATS

                           ▼

  Agent A receives AATS context token

    │

    │── self-mints identity JWT for Agent B

    │── forwards AATS context token (tamper-proof)

    ▼

  Agent B validates both:

    1. Agent A identity JWT via JWKS

    2. AATS context token via AATS JWKS

       (signature ensures human context cannot be altered)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 PHASE 4 — KEY ROTATION (zero downtime)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Steady state: 2 active keys per trust relationship

  Rotation triggered:

    Key 1 marked for rotation (stop signing, still valid for verify)

    Key 3 generated, public key submitted to AATS

    Agent signs with Key 2 or Key 3

    After 24 hrs: Key 1 removed from AATS JWKS

    New steady state: Key 2 + Key 3

  Receiver never knows rotation happened — verifies via kid in JWT

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 PHASE 5 — REVOCATION

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Agent compromised:

    Agent triggers disaster recovery

    → AATS removes compromised public key from JWKS

    → Agent destroys compromised private key

    → Agent generates new EC key pair, submits new public key

  Cache invalidation across agents:

    Event stream (Kafka/Redis pub-sub) for instant propagation

    Short cache TTL (5 min) as safety net

    Worst case: compromised key unusable within 5 minutes
```

---

## Why it scales

AATS is a registry and JWKS provider — not in the critical path for agent-to-agent calls. Agents self-mint tokens and receivers verify locally.

| Event | How often | Cost |
| :---- | :---- | :---- |
| Agent type registration | A few times per quarter | Human-gated, one-time |
| Agent instance registration | At boot | Automated against approved template |
| Agent-to-agent call | Millions per day | Local signature check, zero network |
| OBO context mint | Once per workflow | Single AATS call, then self-mint for chain |

---

## Why receiver-scoped EC keys

A single signing key would mean any valid token works against any receiver — one compromise breaks everything. Scoping EC keys per trust relationship means a stolen Agent A → Agent B key has zero value against Agent C. Blast radius: one path, not the entire system.

---

## Zero Trust by design

| Pillar | How AATS implements it |
| :---- | :---- |
| Verify explicitly | Every JWT scoped to specific audience, verified cryptographically per request |
| Least privilege | Access scoped per trust relationship, unused access auto-revoked over time |
| Assume breach | EC keys unique per relationship, blast radius contained to one path |

---

Built on: RFC 7519 (JWT) · RFC 7517 (JWKS) · RFC 8693 (Token Exchange) · SPIFFE/SPIRE (workload identity)

*Ranjeeth Dyasani — [LinkedIn](https://www.linkedin.com/in/ranjeeth-dyasani-6a089915a)*  
