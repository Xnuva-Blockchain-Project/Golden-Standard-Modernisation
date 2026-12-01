# GS-MIN-001 — Mining resilience and network availability

Adopted: 1 December 2026. Status: mandatory engineering and per-currency qualification policy; no production qualification, release or consensus activation is implied.

## 1. Scope and governing principle

Applies to Aurzola (AUZV/ERA), Denzuve (DZUV/TAO), Duprezo (DPZE/XNUV), Sestovi (SEZQ/ZUS), Asveru (ASVR/HOPE), and the separate prospective Numoneta (NUMT/AMLToken) revival. Include existing proof-of-work and hybrid proof-of-work/proof-of-stake networks. Preserve each network's own consensus and monetary policy.

Reliability first. Release second. The network must remain usable under abrupt changes in hash power and potentially adversarial participation, without privileged operators, address-based exclusion, compulsory mining quotas or confiscation of valid rewards. No guarantee of a particular miner's income or absolute freedom from temporary competing blocks is possible.

## 2. Incident basis and evidence discipline

Aurzola Phoenix Q08C/Q08D (1 December 2026) reported a rapid burst of historical Scrypt blocks on 29 November 2026: heights 14,201–14,218 shared one coinbase reward destination; difficulty rose from approximately 0.0005959 at height 14,202 to 39.0529 at 14,218 (65,536-fold, over 168 seconds of block timestamps). The independent header/proof and difficulty audit passed for these 18 blocks. The node subsequently reported a stale tip, while treasury miner journals showed repeated RPC failures and legacy RPC queue saturation. No competing tip was observed in the inspected node. The reward address was not found in the inspected treasury configuration files; ownership and intent are unconfirmed. Treat this as a suspected mining-induced availability incident, not proof of sabotage, a particular operator, an invalid block or a network-wide fork.

Evidence status P (checkpoint-reported); underlying private logs and independent review remain required for V. Do not publish private operational logs, credentials, wallet material or unsupported allegations. Preserve validated history and all legitimate ownership. The incident is motivation for defensive engineering, not authorisation for a rollback or difficulty override.

## 3. Mandatory engineering requirements

| ID | Requirement | Required behaviour |
|---|---|---|
| MIN-01 | Historical continuity | Preserve genesis, validated historical blocks, accumulated work, balances, keys, issuance, maturity and existing consensus until an independently approved forward activation. |
| MIN-02 | Difficulty resilience | Research and qualify difficulty adjustment under sudden hash-power entry, departure, repeated oscillation and prolonged inactivity. Compare against the legacy rule using reproducible simulations and adversarial fixtures. No arbitrary target reductions or local consensus overrides. |
| MIN-03 | Safe stale-tip recovery | Distinguish fully validated but inactive chains from incomplete synchronization, unknown higher-work headers, reindexing and invalid history. Any exceptional local mining permission must be default-off, bounded, explicit, auditable and fail closed on changed parent, insufficient work, loss of required connectivity or failed validation. Never force IBD false, forge timestamps, weaken PoW or bypass normal block validation. Verify peer corroboration independently; mere connection count does not prove canonicality. |
| MIN-04 | CPU-accessible participation | Where approved, use pinned, qualified shared RandomX components and independent coin adapters. Evaluate CPU performance and concentration risks; RandomX does not guarantee ASIC immunity, fair reward distribution or difficulty resilience. No operator/IP/address limits or special mining privileges. |
| MIN-05 | Mining health | Measure current template parent, freshness, algorithm, target, hashing progress, accepted/rejected/stale submissions and confirmed wallet rewards. Running process or historical network-hashrate estimate alone is not proof of current useful work. |
| MIN-06 | RPC and recovery | Test bounded retries with backoff/jitter, request timeouts, queue saturation, authentication renewal, peer loss and restart. Avoid retry storms; stop obsolete work, report actionable faults, recover only on verified readiness and respect explicit operator pauses. Isolate affected coin/services where possible; do not weaken validation or expose credentials. |
| MIN-07 | Treasury accounting | Reconcile each development, game, faucet and other configured reward destination against canonical coinbase outputs, maturity, actual wallet credits and ledger records. Distinguish unconfirmed, immature, mature, orphaned and spent rewards. Handle duplicate/reorg events idempotently and quarantine mismatches. Scheduler ACTIVE is not mining success; failed reads must not create allocations. |
| MIN-08 | Cross-version acceptance | Verify freshly produced blocks against independently maintained compatible legacy and modern nodes before claiming compatibility. Compare identical heights, hashes, previous hashes, difficulty, chainwork, UTXO/monetary accounting and relevant wallet credits; stop the controlled qualification miner on disagreement and preserve evidence. Do not claim all older versions can accept future consensus changes. |
| MIN-09 | Monitoring and response | Detect unusual block intervals, retarget changes, stale tips, template failure, queue pressure, peer/header divergence and missing expected accounting. Alert with context and evidence, not attribution. Use coin-specific thresholds and baseline rates; no automatic blacklisting or consensus changes. |
| MIN-10 | Modular-first integration | Prefer reusable mining, monitoring, recovery and accounting components with coin-specific adapters. Pin exact revisions, review dependencies, and independently qualify each integration under GS-MOD-001 and GS-OPS-001. |

## 4. Qualification matrix

All applicable cases must be executed on the exact candidate in isolated reproducible environments before controlled live qualification. Record initial parameters, observed behaviour, resource usage, logs, expected and actual results, and independent reference comparisons.

| Case | Minimum acceptance criterion |
|---|---|
| Steady and burst hash-power traces | Compare block-time distributions, target trajectories and recovery times against legacy; document acceptable bounds before testing, including risk to small miners. |
| Abrupt arrival/departure and repeated hash hopping | Simulate multiple magnitudes and durations, including the reported 65,536-fold trajectory as a reference stress case; document liveness, overshoot, oscillation and time to recovery without privileged assistance. |
| Timestamp abuse and arithmetic boundaries | Test identical, irregular, future and manipulated timestamps within and outside consensus bounds, compact target rounding/overflow, minimum/maximum targets and retarget/activation boundaries. Require deterministic reference parity. |
| Stale but fully validated vs incomplete chain | Positive recovery and negative tests for wrong genesis/anchor/parent/work, missing scripts, competing/higher-work headers, loading, no peers, disabled opt-in, expired permission and changed parent during template creation or submission. No permanent weakening of normal synchronization. |
| RPC and miner faults | Inject HTTP errors, saturation, hanging requests, expired credentials, stale templates, rejected blocks and restart; confirm bounded recovery, no false success, no resource runaway and no wallet/accounting corruption. |
| Treasury and reorg | Verify destination ownership and canonical reward credit, maturity, accounting continuity, duplicate suppression, rollback/reconciliation and explicit pause behaviour. |
| Cross-version and activation | Pre-activation consensus parity with legacy, rejection of invalid proofs, independent replay and acceptance of live compatible blocks, deterministic activation boundaries and documented upgrade requirements. For hybrid chains include PoS interaction, stake validity and cap enforcement. |
| Full integrated qualification | All applicable registered regressions, actual mainnet acceptance and wallet credit where authorised, treasury/explorer checks where applicable, controlled restart/recovery and 24–48h monitored operation on the final candidate. Record failures and unresolved risks; no inherited PASS by association. |

## 5. Consensus changes and emergency recovery

Difficulty-algorithm changes, emergency minimum-difficulty rules, PoW switches or seed changes may alter block validity. They require separate specification, historical replay, adversarial tests, activation-boundary and mixed-version analysis, coordinated upgrade planning and explicit approval. No silent or premature activation, rollback, re-genesis or alteration of historical ownership. Preserve the existing valid chain while investigating a live incident. An emergency local recovery mechanism is not a production-wide consensus policy; exact-parent temporary permissions must expire or become inapplicable when the verified parent changes. Qualify permanent reusable recovery separately.

For a stalled chain, distinguish readiness recovery from the real cost of finding a valid proof at the unchanged target. Do not promise that mining resumes merely because the template gate opens. If independently verified peers disagree, stop controlled local mining and investigate rather than forcing a chain choice. If the existing network cannot recover under its current rules, escalate to a separately governed protocol research/upgrade decision; do not improvise a hard fork.

## 6. Release and evidence governance

Record P/V/O/B/N/A in each currency's engineering register, with source commit, binary SHA-256, module pins, fixtures, peer/reference evidence, test output, reviewer and remaining risks. N/A requires documented independent approval. P is not V; committed code or a passing isolated module is not a production release. All prior Golden Standard requirements remain mandatory; resolve applicable failures and obtain separate explicit release/activation approval. The Aurzola temporary recovery candidate [c3188c21](https://github.com/Xnuva-Blockchain-Project/Aurzola/commit/c3188c212d59bc2c02d021ee39f39773b6f899a1) is an engineering checkpoint, not proof of successful network recovery or a qualified reusable solution.

Related: [GS-MOD-001](MODULAR_FIRST_ENGINEERING.md), [GS-OPS-001](OPERATIONAL_RESILIENCE.md), [GS-LS-001](PROJECT_INDEPENDENCE_DECENTRALISATION_LONG_TERM_SURVIVAL.md), [RandomX qualification](../randomx/checklist.md), [evidence register](../evidence/README.md).

**Permissionless mining. Resilient networks. Preserved historical ownership.**

## 7. Phoenix release scope amendment — 1 December 2026

Project owner has directed that the mining-resilience weakness be addressed within Aurzola Transition Release 2 (Phoenix), even if production release must be delayed. Do not defer the permanent difficulty-resilience solution to a subsequent release or treat the temporary exact-parent recovery permission as sufficient. Phoenix is the first intended reference implementation of the shared [Difficulty Resilience research module](https://github.com/Xnuva-Blockchain-Project/Xnuva-Difficulty-Resilience).

The release register now includes R047–R053: temporary recovery qualification, comparative difficulty research, deterministic implementation and historical parity, separately approved coordinated activation planning, repeated adversarial tests, operational and treasury monitoring, and final integrated release evidence. See [Phoenix TR2 requirements amendment](https://github.com/Xnuva-Blockchain-Project/Aurzola/blob/023b229c3f16da4c156357b784a848dbc259ad4f/programme/docs/AURZOLA-TR2-REGISTER.md#1-december-2026--phoenix-mandatory-resilience-amendment).

Treat repeated disruption as an anticipated adversarial scenario, not a proven allegation against an identified party. Use isolated simulations and test networks, not deliberate disruption of public mainnet. Production remains HOLD. Scope approval is not approval of a difficulty algorithm, parameters, activation height, protocol fork, or mainnet deployment. Preserve all previous safeguards and per-currency qualification.

### Phoenix constraint clarification — 1 December 2026

The owner has explicitly directed that Phoenix retain the existing difficulty adjustment algorithm. R048–R050 are revised in [the Aurzola TR2 requirements register](https://github.com/Xnuva-Blockchain-Project/Aurzola/blob/b5fe6c2d544223131e0b41bb0683230fb6ba415a/programme/docs/AURZOLA-TR2-REGISTER.md) to require qualification of unchanged difficulty arithmetic, consensus-neutral mining readiness and operational resilience, and the previously planned forward-only RandomX transition subject to its existing gates. Do not introduce a replacement algorithm, changed retarget interval, adjustment bound, difficulty parameter or minimum-difficulty exception in Phoenix. Alternative difficulty research remains offline and non-activating. This supersedes any implication in section 7 that a replacement algorithm must be integrated in TR2.

This is not a waiver of MIN-01–MIN-10 or the Phoenix resilience release gate. Measure the remaining limitation: at unchanged difficulty, recovery still requires sufficient real proof-of-work, and no local recovery mechanism can guarantee a short outage under arbitrary hash-power withdrawal. If predeclared resilience requirements cannot be met, retain HOLD, report the limitation and seek a new explicit decision; do not silently change consensus or relax qualification. No mainnet activation is approved by this clarification.
