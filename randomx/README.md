# RandomX — shared modular PoW qualification

RandomX is the common *engineering module* to be qualified for the five-coin programme. This section describes its reusable interface tests; actual network consensus is still coin-specific. XNUVA already has RandomX-related operations, which must be reviewed rather than treated as automatically compatible with the new engine.

## Module contract and regression boundaries

1. Pin module repository, commit, supported toolchains, build flags and vendored dependency SHA-256 hashes.
2. Confirm hash determinism, light/full mode parity, memory allocation/failure cleanup, cache/VM lifecycle, thread safety and resource limits.
3. Require contextual block header/seed and epoch selection with no implicit network activation.
4. Test algorithm transition at heights activation-1, activation, activation+1 and seed epochs; validate wrong-seed, wrong-target, overflow and malformed headers.
5. Verify mining nonce exhaustion, job cancellation, chain-tip changes and fallback error handling.
6. Exercise context across `submitblock`, block import, `-reindex`, restart, P2P headers, presync and redownload.
7. Prove real independent peer sync and rejection of malicious headers; instrument DoS and CPU/memory exhaustion paths.
8. Keep every coin's original chainparams, difficulty, coinbase/PoS, money supply and wallet rules independent of the PoW module.
9. Release the module only after its own security review; qualifying the engine does **not** qualify the integrating coin.

See [the canonical 35-item migration checklist](checklist.md) and the [coin records](../coins/README.md). The source for the common code is [Xnuva-RandomX-Engine](https://github.com/Xnuva-Blockchain-Project/Xnuva-RandomX-Engine), subject to separately verified version pinning; this document does not claim the engine repository's present code is fully qualified.

**Status notation:** P = checkpoint-reported scoped PASS (review of underlying artefacts outstanding), V = independently verified and reviewed, O = open/not qualified, B = blocked/failed, N/A = independently justified and approved. Do not mark a test V solely from a conversation or copied log. Never transplant a pass from one coin to another.

## RX-PARALLEL-001 — Resource-efficient multicore validation (28 November 2026)

Status: OPEN — investigation approved; implementation and qualification outstanding. Aurzola remains the immediate production qualification priority.

Aurzola Batch I reported completion of 29,997 generated headers, followed by prolonged serial light-mode validation. On the development Ryzen 7 1700 (8 physical cores, 16 logical CPUs), a single validation thread remained CPU-active despite spare memory and unrestricted affinity. The adapter already uses a thread-local cache keyed by the complete seed. Exact validation progress and the relative costs of hashing, cache transitions and repeated verification remain unmeasured. No final PASS or production defect is inferred from these observations.

### Mandatory design and qualification requirements

- Investigate reusable acceleration in Xnuva-RandomX-Engine, not five divergent implementations. Retain a fully functional bounded light-memory sequential path for low-resource nodes; full-memory and multicore operation must be optional, resource-aware and independent of consensus acceptance. No mandatory hardware upgrade.
- Benchmark light and full modes with 1, 2, 4, 8 and 16 workers where supported. Measure wall time, throughput, CPU time, peak RSS, dataset/cache creation, energy where measurable, and impact on other node services. Include short batches, large historical batches, competing peers and seed churn; report hardware and exact source/binary pins. Do not assume linear scaling or set arbitrary performance targets before baseline measurement.
- Parallelise only work with authenticated seed context. Preserve ordered ancestry, difficulty and target checks, epoch boundaries and atomic all-or-nothing state advancement. Never authenticate a new seed from an unverified epoch. Require exact sequential/parallel acceptance and digest parity, including wrong seed, invalid target, malformed headers, forks and reorganisations.
- Bound workers, memory, concurrent datasets, queues and peer-triggered work globally; test denial-of-service, allocation failure, cancellation, shutdown, concurrent sessions, race detection and recovery. Never share mutable VMs between workers. Dataset lifetime and seed identity must be protected. Full-memory datasets cost roughly 2 GiB per active seed plus cache and VM overhead; multiple seeds and worker allocations can increase peak memory.
- Document tradeoffs: CPU contention, instantaneous power and thermal load, memory bandwidth, dataset setup costs, diminishing returns, concurrency complexity and potential centralisation. Provide configurable conservative resource budgets and verify low-memory nodes remain viable. Compare total energy where feasible rather than assuming higher instantaneous power means higher total energy.
- Provide observable validation progress and repeatable benchmarks without exposing private peer or wallet data. Preserve genuine PoW checking; do not bypass or weaken tests to achieve speed. Retain short-epoch rollover coverage alongside any longer test-only epoch.
- Require independent module qualification, then separate per-coin integration and real peer sync qualification before release of acceleration. Record results and justified performance thresholds before sign-off; no existing mandatory release gate is waived. No mainnet activation, monetary change or production deployment authorised by this entry.


## Numoneta — separate future adapter

**29 November 2026 — sixth currency proposal:** [Numoneta (NUMT)](https://github.com/Xnuva-Blockchain-Project/Numoneta) is the separate proposed revival of the historical AMLToken/ABTC precursor blockchain. Historical SHA256d, genesis, ledger, keys and ownership are preserved; modernisation, prospective RandomX and monetary changes require independent qualification and explicit approval. No production release or activation is implied; the existing five-currency priorities remain unchanged.
