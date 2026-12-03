# GS-SEC-001 — Quantum Shield and cryptographic resilience

**Adopted: 3 December 2026 | GSH-11 | Mandatory engineering standard**
  
**Priority: critical | First planned integration: Transition Release 3 (Profundus)**

Reliability first. Release second.

## 1. Scope and authority

Quantum Shield (MOD-06) is a permanent shared security foundation, not a one-off release feature. This standard applies independently to Aurzola (AUZV), Denzuve (DZUV), Duprezo (DPZE), Sestovi (SEZQ), Asveru (ASVR) and Numoneta (NUMT, separate historical revival). Shared implementation is required under GS-MOD-001 unless a reviewed, documented compatibility exception is approved.

The December 2026 discussion about AI-assisted cryptanalysis and quantum migration motivates accelerated defensive engineering. A market sell-off or public warning is not proof that Bitcoin or any project chain has suffered a successful cryptographic attack. Do not assume the threat is limited to quantum computers or claim that any one post-quantum algorithm protects against all AI-assisted attacks.

This policy establishes obligations, not implementation evidence or approval to activate consensus changes. Existing G0–G8 gates, monetary rules and independent chain qualification remain in force.

## 2. Mandatory architecture

- Use reviewed standard algorithms and maintained implementations; no homemade cryptography. Evaluate NIST FIPS 204 ML-DSA for transaction authentication and FIPS 205 SLH-DSA for an independent hash-based signature option. FIPS 203 ML-KEM is a key-establishment mechanism, not a transaction signature. Parameter sets and deployment choices require documented review.
- Design versioned, algorithm-agile transaction and address formats, explicit domain separation, canonical encodings, deterministic validation, resource bounds and fail-closed algorithm selection. Prevent replay, downgrade, ambiguous parsing and signature-stripping.
- Qualify hybrid classical/post-quantum authentication where applicable: both required signatures must authenticate the same transaction and ownership binding under the applicable consensus rule; neither may silently substitute for the other. Any alternative construction requires separate review.
- Protect key generation, randomness, backup, recovery, encryption at rest, wallet signing, RPC/treasury integrations and sensitive key handling. Audit dependencies, side channels and secret handling; never publish private keys or wallet backups.
- Evaluate post-quantum peer authentication and hybrid key establishment separately from on-chain ownership. Transport confidentiality alone does not make a wallet or transaction quantum-resistant.
- Keep PoW, PoS, network transport and wallet authentication threat models distinct. RandomX is a mining module, not a substitute for post-quantum transaction signatures. Review PoS signing and staking paths where applicable.

## 3. Historical continuity and migration

Preserve each chain's genesis, historical blocks, transaction IDs, legitimate balances, ownership and monetary rules. No re-genesis, forced coin swap, seizure, silent balance rewrite or automatic key replacement.

Use an explicitly approved forward-only migration and activation plan. Review exposed legacy public keys, address reuse, dormant funds, script types, staking, multisignature and treasury holdings. Provide an authenticated owner-controlled migration path and clear guidance to users; prioritise treasury readiness without privileging treasury ownership in consensus. Do not claim legacy funds are protected until their actual spending conditions are protected. Address residual exposure and the risk of a compromised legacy signing key explicitly; do not promise recovery of already stolen funds.

Define activation heights/conditions, compatible software, communication, chain-split prevention, pre-activation rollback and safe post-activation incident response. Never roll back security-critical consensus rules unilaterally after activation. Numoneta's historical reconstruction and independent revival gates are not waived.

## 4. Mandatory qualification register

| Gate | Required evidence |
|---|---|
| QS-01 | Version-pinned threat model, algorithm selection, parameter justification, dependencies and independent cryptographic review |
| QS-02 | Standard known-answer vectors, valid/invalid signatures, malformed inputs, canonical encodings and cross-platform deterministic verification |
| QS-03 | Hybrid binding, transaction mutation, cross-chain replay, downgrade and signature-stripping rejection; fuzzing and resource exhaustion controls |
| QS-04 | Secure key generation, wallet backup/restore, signing, encryption and recovery; no private material in logs or artifacts |
| QS-05 | Historical chain replay, legacy wallet ownership and balances, migration scenarios and independently verified conservation of funds |
| QS-06 | Per-chain activation-boundary, mixed-version, reorg, rejection and restart/recovery tests; no unexpected consensus or monetary changes |
| QS-07 | Transaction size, mempool, fees, block limits, verification CPU/memory and hostile-input denial-of-service measurements |
| QS-08 | Treasury, mining, staking where applicable, explorer and wallet integration; actual network acceptance and accounting reconciliation |
| QS-09 | Independently qualified transport authentication and key establishment where deployed; no downgrade or misleading privacy claims |
| QS-10 | Reproducible artifacts, review/sign-off, operational runbooks, evidence-linked 24–48 hour sustained operation and controlled recovery on the appropriate network |

All applicable gates must pass independently for each currency. N/A requires documented approval; missing, failed or unknown mandatory evidence blocks the relevant security release or activation. Testnet/regtest, standalone module tests and another currency's PASS are not production evidence.

## 5. Profundus release and disclosure

Profundus is the first intended shared release generation for Quantum Shield integration. Qualification is a critical release priority across the six currencies, subject to independent readiness. Record the pinned module revision, exact integrated source and binary checksums, test conditions, results, reviewer, remaining risk and activation status in the ERH/evidence and currency records.

Track separately: research/design, module implementation, module qualification, integrated currency qualification, release approval, consensus activation and actual migration of protected outputs. Do not label a currency quantum-resistant or quantum-safe merely because a module is compiled, included, tested in isolation or available on GitHub. Public descriptions must specify the precise protections deployed, their scope and outstanding legacy risks.

No mainnet activation or live-node cutover is authorised by this document. Existing independently approved releases are not retroactively represented as Quantum Shield-qualified. Security issues must be triaged, responsibly disclosed and corrected through reviewed shared-module releases and independent currency qualification.

## 6. References and traceability

- [GS-MOD-001 — Modular-first engineering](MODULAR_FIRST_ENGINEERING.md)
- [GS-LS-001 — Independence and long-term survival](PROJECT_INDEPENDENCE_DECENTRALISATION_LONG_TERM_SURVIVAL.md)
- [ERH — Shared module register, MOD-06](SHARED_MODULE_REGISTER.md)
- [Quantum Shield source repository](https://github.com/Xnuva-Blockchain-Project/Xnuva-QuantumShield)
- NIST [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)

**Initial status:** requirements adopted; no QS gate is marked PASS by this document. Production activation remains outstanding until separately evidenced and approved.
