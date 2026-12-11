# Shared engineering standards

Part of [Book I — Golden Standard Handbook (GSH)](../books/GSH/README.md).
For architectural explanations, module inventory, implementation references
and evidence navigation, see [Book II — Engineering Reference Handbook (ERH)](../books/ERH/README.md). The ERH does not supersede these standards.

This area defines universal release gates for every coin, miner, wallet, node, and treasury integration. It is independent of any one consensus implementation.

## Mandatory staged release engineering

Adopted 2026-12-11: [GS-REL-001 / GSH-12](STAGED_RELEASE_ENGINEERING.md) mandates alpha-first distribution and stage-specific review for all seven currencies; full production gates remain binding. [ERH-07](../books/ERH/STAGED_RELEASE_PLAYBOOK.md) records the Uminta lessons and practical checklist.

## Mandatory Quantum Shield and cryptographic resilience

Adopted 2026-12-03: [GS-SEC-001 — Quantum Shield and cryptographic resilience](QUANTUM_SHIELD_CRYPTOGRAPHIC_RESILIENCE.md) establishes critical QS-01–QS-10 qualification requirements for all six currencies, beginning with Profundus. Shared post-quantum authentication, safe historical migration, independent per-currency qualification and accurate security disclosure are mandatory. No implementation PASS or mainnet activation is implied.

## Selective internal naming and identity standardisation

Adopted 2026-11-30: [GS-ARCH-001](SELECTIVE_INTERNAL_NAMING.md) requires neutral descriptive names only for genuinely non-identifying infrastructure, distinct currency identities, compatibility protection and preserved provenance. No blanket replacement. Aurzola TR2 (Phoenix) remains focused on functional production qualification; deep renaming is deferred to TR3 (Profundus), the intended first reference implementation. This supersedes conflicting Aurzola-specific sequencing in the earlier deferred roadmap below; other safeguards remain in force.

## Mandatory modular-first engineering

Adopted 2026-11-29: [GS-MOD-001 — Modular-first engineering standard](MODULAR_FIRST_ENGINEERING.md) establishes shared qualified modules as the default across all six currencies, subject to historical consensus compatibility, independent per-coin qualification and documented exceptions. Improve shared components rather than duplicate generic implementations. No release or activation is implied.

## Shared module register — 2 December 2026

The [shared module register](SHARED_MODULE_REGISTER.md) records 17 shared
engineering modules: eight independent repositories and nine Profundus
export packages on separate staging branches. Source snapshots and
scoped qualification evidence are recorded separately from release approval.

## System flow diagrams and modular architecture

See the [six system flow diagrams](SYSTEM_FLOW_DIAGRAMS.md) for the ecosystem, module relationships, safe integration, release gates, improvement propagation and runtime recovery. Architectural intent is distinguished from qualification evidence.

## Optional node privacy for the public

For beginner-friendly Tor, SOCKS5 proxy and VPN setup, per-coin compatibility warnings, and independent leak-testing requirements, see the [public node privacy guide](NODE_PRIVACY_TOR_SOCKS5.md). **No coin has been declared Tor-qualified merely because its source advertises proxy settings.**

## Mandatory SOCKS5 proxy compatibility for future modernisations

Every modernised node release must pass the [proxy compatibility release gate](MANDATORY_PROXY_COMPATIBILITY_RELEASE_GATE.md): a real SOCKS5 P2P connection, independent peer validation, no silent direct-P2P fallback when the proxy is configured, restart/recovery and evidence-linked sign-off. Tor v3 peer/onion functionality is separately qualified before it can be advertised. **These are future release requirements; current clients have not been independently proxy-qualified.**

## Project Independence, Decentralisation and Long-Term Survival

The permanent [long-term independence standard](PROJECT_INDEPENDENCE_DECENTRALISATION_LONG_TERM_SURVIVAL.md) sets a 16-point per-coin checklist for reproducible builds, permissionless nodes, monetary integrity, infrastructure independence, successor maintainers and founder-absence testing. It is a **new engineering obligation, not a claim that any coin has already qualified**.

## Independent software development and release ownership

Adopted 2026-11-25: after each qualified transition, maintain independent project code, versioning and releases, with selective upstream security backports rather than routine Bitcoin Core rebases. See [GS-LS-001, section 6](PROJECT_INDEPENDENCE_DECENTRALISATION_LONG_TERM_SURVIVAL.md#6-independent-software-evolution-and-release-ownership). Existing release gates, chain continuity and transition scope remain unchanged.

## Independent evolution reaffirmed — 29 November 2026

[GS-LS-001 section 8](PROJECT_INDEPENDENCE_DECENTRALISATION_LONG_TERM_SURVIVAL.md#8-independent-evolution--reaffirmation-and-implementation-rule) confirms no future routine Bitcoin Core rebases or wholesale replacement. Review useful upstream features and security fixes selectively; document provenance, compatibility and qualification. The existing pinned transition foundation and release gates remain unchanged.

## Mandatory mining resilience and network availability

Adopted 2026-12-01: [GS-MIN-001 — Mining resilience and network availability](MINING_NETWORK_RESILIENCE.md) establishes mandatory MIN-01–MIN-10 across all six currencies: difficulty resilience, safe stale-tip recovery, CPU-accessible permissionless mining, RPC and mining health, treasury reconciliation, cross-version acceptance and independent qualification. Aurzola Phoenix Q08C/Q08D motivate this standard; the miner's identity and intent remain unconfirmed. No consensus change, release or activation is authorised.

## Mandatory operational resilience

[GS-OPS-001](OPERATIONAL_RESILIENCE.md) requires GUI responsiveness under load and safe recovery after interrupted operation, simulated power loss, upgrades and database recovery. These are qualification obligations, not verified results.

## Deferred source identity and architectural independence — Transition Release 2

Adopted 2026-11-26: complete the first transition releases of all five cryptocurrencies before implementing systematic internal source rebranding. See [GS-LS-001, section 7](PROJECT_INDEPENDENCE_DECENTRALISATION_LONG_TERM_SURVIVAL.md#7-source-identity-and-architectural-independence--transition-release-2) for the four-phase roadmap, migration scope, compatibility safeguards and per-coin qualification requirements. This is a deferred roadmap, not authorisation to rename current Transition Release 1 sources. Preserve upstream attribution and all existing release gates.

## Mandatory website deployment and recovery

Adopted 2026-11-27: [GS-WEB-001 — Website deployment and recovery](WEBSITE_DEPLOYMENT_RECOVERY.md) establishes W01–W12 for all project websites and applicable production integrations. **No verified backup — no deployment. No verified rollback procedure — no deployment.** Preserve the actual hosted baseline outside the public root and in an independent recovery copy; never rely on hosting trash or confuse development source with hosting-ready artifacts. Existing release gates remain in force.

## Autonomous infrastructure recovery and read-only explorers

Added 2026-11-24 following the EZHScan five-chain deployment. Apply these requirements to node-dependent services (explorers, miners, treasury workers and other scheduled integrations) without changing consensus:

- Inventory persistent services, timers and dependencies. Verify boot enablement and runtime state separately; socket activation and timer-triggered oneshot services need not themselves be enabled.
- Boot ordering is not readiness. Handle temporarily unavailable nodes, renewed authentication credentials, lost encrypted links and downstream service outages with bounded retry/backoff; preserve explicit operator pauses. Classify integrity failures separately and quarantine conflicts rather than weakening checks.
- Use least-privilege service identities and private authenticated transport. A client RPC allowlist is not equivalent to daemon-side authorization. Keep secrets outside the webroot and repository; immediately rotate exposed credentials and verify rejection of old credentials.
- Resume from the last committed, verified chain anchor. Never automatically rewind or accept divergent history to recover availability. A standby must independently pass genesis, tip and anchor checks; redundant node sources do not by themselves make the indexing worker redundant.
- Public read-only services must distinguish indexed data from the live chain, flag stale/incomplete coverage and never label partial address accounting or net issuance as verified balances or circulating supply. A functioning API is not evidence of independent consensus validation.
- Preserve rollback and protected staging. Require actual controlled restart/reboot, outage recovery, continuity verification and 24–48h monitored stability before full operational sign-off. Boot configuration alone is not recovery qualification.

**EZHScan evidence scope:** initial ingestion from all five networks, public PHP endpoints and persistent startup configuration were operator-reported (P). Actual reboot/outage recovery, sustained stability, complete historical accounting, security closure and standby failover remain open (O). No cryptocurrency release or modernisation gate is satisfied by explorer deployment.

## Project identity and transparency

See the [project identity and transparency standard](PROJECT_IDENTITY_TRANSPARENCY.md) for canonical blockchain identifiers, public no-coin-sales disclosures and AI research accuracy regression checks. Source-declared identifiers must be distinguished from live-node verification.

## Common graphical wallet splash standard

Adopted 2026-11-25 for Denzuve (DZUV), Aurzola (AUZV), Sestovi (SEZQ), Asveru (ASVR) and Duprezo (DPZE). Use the [existing XNUVA splash renderer](https://github.com/Xnuva-Blockchain-Project/Xnuva/blob/ea8c780bd4d8423a6e415c69df260a76f760c8b0/src/qt/splashscreen.cpp) as the visual and behavioural reference: 960 × 540 logical canvas (16:9), coin-specific artwork and identity, consistent XNUVA Blockchain Project attribution, dynamic binary version and network label, and readable live startup/progress messages in a bottom-left status panel. Preserve startup cancellation and shutdown behaviour. Keep artwork source and provenance with the project; avoid stale hard-coded versions, misleading network labels and inherited third-party coin artwork.

Use logical coordinates consistently and verify high-DPI scaling, text fit, missing-art fallback, normal and isolated-test network labels, loading progress, cancellation and clean shutdown on each coin's actual candidate. Adapt the reference where required for toolkit compatibility or correctness; copying code or a successful compilation does not establish visual or functional qualification. This is a presentation standard, not permission to modify consensus, migrate wallets or deploy to production. All existing release gates remain in force.

### Unified Roman heritage visual identity — 29 November 2026

Adopted 2026-11-29: use the approved Aurzola golden Aureus-inspired splash artwork as the shared visual design reference for all five cryptocurrencies. Retain the existing common splash renderer requirements above (960 × 540 logical canvas, 16:9, dynamic version/network labels and readable startup status). The master artwork may have higher resolution; do not confuse image pixel dimensions with logical display dimensions.

| Cryptocurrency | Roman inspiration | Colour palette | Distinctive graphics |
|---|---|---|---|
| Aurzola (AUZV) | Aureus | Rich gold and black | Laurel wreath and Colosseum |
| Denzuve (DZUV) | Denarius | Silver and midnight blue | Roman temples and marble columns |
| Sestovi (SEZQ) | Sestertius | Golden brass and burgundy | Roman eagle and triumphal arch |
| Duprezo (DPZE) | Dupondius | Antique bronze and emerald green | Roman shield and aqueduct |
| Asveru (ASVR) | As | Copper and charcoal | Roman fortress and oak leaves |

Use a large metallic coin emblem on the left, classical Roman typography on the right, the coin name, CORE, ticker and consistent XNUVA Blockchain Project attribution. Vary the metal, palette, architecture and ornamental motifs to make the currencies immediately distinguishable. Create matching master emblems, application icons and Linux, Windows and macOS resources, with clearly distinguishable test-network icons. Preserve approved artwork and provenance, including checksums of source and derived assets, in each project's records. Confirm readability of the live startup panel, scaling and network indicators in the exact candidate.

Aurzola's master emblem and splash design are approved as the visual reference; resource integration and runtime qualification remain open. Retain the existing artwork and artifacts in Denzuve v0.9.0-alpha; adopt the unified design at its next release, subject to independent qualification. Apply the design to Sestovi, Duprezo and Asveru during their respective rebranding programmes. Their artwork remains to be created and approved.

**Numoneta (NUMT) — sixth visual-family member, separate revival programme.** Apply the same visual design language and common splash renderer standard to Numoneta Core (future AMLToken/ABTC revival). Its approved identity is inspired by Roman monetary terms *nummus* and *moneta*, with an antique-bronze palette. Proposed distinguishing accents are deep teal and Roman mint/coin-striking imagery, subject to artwork approval; these distinguish it from Duprezo's bronze and emerald shield/aqueduct identity. The Numoneta emblem and splash remain to be created and approved. See the [Numoneta foundation](https://github.com/Xnuva-Blockchain-Project/Numoneta/blob/main/README.md). Inclusion in the visual family does not change the existing five-currency modernisation priorities, historical preservation requirements or separate Numoneta revival gates.

This is a presentation-only decision. It does not authorise a release, mainnet activation, consensus or monetary change, or replacement of already published binaries. Existing independent qualification gates and programme sequencing remain unchanged.

## Modular localisation and branding preservation

Adopted 2026-11-25. Maintain reusable localisation infrastructure in the independent [Localisation repository](https://github.com/Xnuva-Blockchain-Project/Localisation), with common language catalogues, coin-owned presentation identity and coin-specific extensions. Pin reviewed module versions for independent reproducible offline builds. Retain Qt TS/QM compatibility, inherited attribution, contexts, disambiguation, placeholders and language-specific plural forms. Reject conflicting keys and unreviewed translations; use correctly branded English fallback. Never perform blind runtime substitution. Identity metadata is presentation-only and must not control consensus, monetary arithmetic, wallet serialization, network ports or payment URI handling.

Use Princeps (singular) and Principes (plural) for the smallest denomination across the five future branded clients, without altering denomination arithmetic or issuance. Preserve historical identifiers and legitimate upstream attribution. Separate branding commits from functional changes, and retain verified local and remote recovery points.

The Denzuve foundation is experimental: 11 foundation checks reported PASS, 100 inherited catalogues retained, 15 changed GUI keys mapped with 804 old-key matches and zero reported collisions. The generator, migration, schema and catalogue validation, Qt integration and runtime localisation qualification remain open. The standalone repository was populated at [9241b8e8969961217a688b46176518cc9c2470a0](https://github.com/Xnuva-Blockchain-Project/Localisation/commit/9241b8e8969961217a688b46176518cc9c2470a0) (K17H1, 2026-11-25; evidence status P). All 100 inherited catalogue SHA-256 checks passed against committed Git objects, 11/11 standalone foundation checks passed, 113 new files were published, and local and remote commit identifiers matched. Original licences and Denzuve's existing translation pipeline were preserved. Both local working trees were reported clean. This is a preservation baseline, not a qualified localisation module. Do not treat shared-module results as per-coin release qualification.

Complete the rebrand before the final registered regression run; repeat all relevant component and application tests on the exact candidate, including previously passing tests. No release or mainnet activation before all existing gates are satisfied.

## Historical cryptographic identity and inherited regression adaptation

Added 2026-11-25 following Denzuve K19A–K19C. Mandatory for each coin's transition; evidence from Denzuve is not transferable qualification.

- Inventory historical signed-message domains, serialization, address and WIF prefixes, compression flags and wallet formats from preserved legacy source and binaries. Presentation rebranding must not change these protocol constants. Independently verify message hashes, compact signatures and recovered public keys; test wrong-domain and altered-message rejection and actual legacy executable interoperability. Never infer historical identity from upstream branding.
- Qualify independent reference implementations against established vectors before adapting fixtures. Preserve private scalars, public-key hashes, scripts and compression flags; use only public synthetic keys in published fixtures. Test cryptographic provider availability against known digest vectors without changing global machine configuration.
- Preserve negative parser semantics: a foreign prefix must not mask an intended threshold, whitespace, script-size, nesting or checksum rejection. Preserve valid and deliberately invalid checksum distinctions and independently check script payloads, Merkle roots and control blocks. Review serialization and error selection at runtime.
- Separate supported-network address policy from generic script recognition and consensus activation. Retain inherited vectors and explicitly account for unsupported networks/features; verify native-prefix rejection where appropriate. Do not enable witness, snapshot or other features merely to satisfy upstream tests. Preserve raw cryptographic coverage.
- Derive test fixtures from native subsidy, maturity, difficulty and contextual proof-of-work rules. Preserve production block-creation guards, historical chain ancestry and RandomX seed selection. Never substitute block identifier hashes for contextual proof-of-work hashes, lower chainwork requirements or suppress failures merely to obtain green tests.
- Recover complete failure logs and classify root causes before patching. Preserve exact diffs, dependency pins, original executable hashes and recovery manifests. Separate source preparation from executed regression evidence. Repeat all registered tests and relevant component/adversarial checks on the final exact candidate. Record exclusions and unresolved failures; no release or activation while gates remain open.

Denzuve evidence (P): historical TaoCoin message domain differed from inherited Bitcoin domain; independently reproduced the inherited compact signature, generated a historical-domain vector and verified cross-domain discrimination. The source restoration and fixture corrections remain uncompiled. Historical binary interoperability, runtime parser behavior and all other release gates remain open. Original compiled candidate: 131 PASS / 25 FAIL / 1 SKIPPED of 157 registrations.

## Mandatory release gates

- Preserve genesis, historical blocks, balances, signing formats, and wallet recovery.
- Pin and verify source SHA, build flags, binary SHA-256, chain tip, network parameters and original backups.
- Qualify historical replay, deterministic issuance, independent P2P acceptance, invalid block rejection and wallet spendability.
- Record evidence for miner/staker rewards, maturity, fees, reorgs and any dependent game treasury.
- Prove restart and interrupted recovery, independent node operation, 24–48h monitored stability, clean build and rollback.
- Treat a missing gate or blocked test as a release blocker, including activation planning.
- Require independent evidence for mandatory SOCKS5 proxy compatibility (PX-01–PX-22) on the exact modernised release-candidate binary.

See the [full v1.16 baseline](../GOLDEN_STANDARD_CRYPTO_MODERNISATION.md) for the exact requirements (especially sections 1–15). Future updates should be maintained in modular documents with clear change history; keep the frozen v1.16 source for provenance.

**Status notation:** P = checkpoint-reported scoped PASS (review of underlying artefacts outstanding), V = independently verified and reviewed, O = open/not qualified, B = blocked/failed, N/A = independently justified and approved. Do not mark a test V solely from a conversation or copied log. Never transplant a pass from one coin to another.

