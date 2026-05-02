# AATS — Agentic Auth Tracking System

## The core problem

Agents running on headless GPU servers have no identity to start with no browser, no device, no pre-provisioned credential. Before any agent-to-agent communication can happen, three things need to be solved:

1. **Who is this agent?** identity with nothing to start from
2. **Is it allowed to talk to this system?** scoped trust, not blanket access
3. **How does this scale to millions of interactions?** no per-request auth overhead

---

## End-to-end flow

```
NS Agent = NVIDIA Search Agent

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 PHASE 0 — REGISTRATION (one time)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  NS Agent ──── register ──────────────────▶ AATS ◀──── register ──── Gleen
                                          │
                              generates EC key pair
                              scoped to NVIDIA Search Agent → Gleen only
                                          │
            private key issued to NVIDIA Search Agent ◀──┤──▶ public key stored
            (never stored by AATS)        │    in JWKS endpoint


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 PHASE 1 — WORKLOAD ATTESTATION (once per deployment)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  GPU Orchestrator ── attest workload ──▶ AATS
  (Kubernetes/SPIRE)   platform sig        │
                                           │ registered? sig valid?
                                           ▼
                        identity token injected into NS Agent runtime
                        (1 hr TTL, cached — no credentials needed)


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 PHASE 2 — CLI / OBO TOKEN EXCHANGE (once per 15 min per receiver)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  NS Agent ── OBO request ────────────────▶ AATS
         { identity token,              │
           target: Gleen }              │ trust relationship exists?
                                        │ mint JWT → sign with EC key
                                        │ aud: Gleen, exp: 15 min
                                        ▼
  NS Agent ◀── Gleen-scoped JWT ────────────
          cached, reused for 15 min


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 PHASE 3 — AGENT-TO-AGENT CALLS (millions of interactions)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  NS Agent ── API call + Bearer JWT ──────────────────────────▶ Gleen
                                                            │
                                         fetch public key from AATS
                                         JWKS endpoint (cached)
                                                            │
                                         verify EC signature locally
                                         NO round-trip to AATS
                                                            │
                                         check aud + exp
                                         write to audit log
                                                            │
  NS Agent ◀── response ──────────────────────────────────────


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 PHASE 4 — REVOCATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Admin ── revoke NS Agent ──▶ AATS ── push revocation ──▶ Gleen
                                                       rejects all
                                                       NS Agent tokens
```

---

## Why it scales

The two-hop cost (attestation + OBO) is paid **once**, not per request.

| Event | How often | Cost |
|---|---|---|
| Workload attestation | Once at deployment | Infrastructure level |
| OBO exchange per receiver | Once per 15 min | Single API call, cached |
| Every agent-to-agent call | Millions per day | Local signature check, zero network |

---

## Why receiver-scoped EC keys

A single signing key would mean any valid token works against any receiver and one compromise breaks everything. Scoping EC keys per receiver means a stolen NS Agent → Gleen token has zero value anywhere else.

---

Built on: RFC 7519 (JWT) · RFC 7517 (JWKS) · RFC 8693 (Token Exchange) · SPIFFE/SPIRE (workload identity)

*Ranjeeth Dyasani — [LinkedIn](https://www.linkedin.com/in/ranjeeth-dyasani-6a089915a)*
