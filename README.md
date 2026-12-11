# XNUVA Blockchain Project — Engineering Library

**Two companion books · established 2 December 2026**

| Book | Purpose |
|---|---|
| [Book I — Golden Standard Handbook (GSH)](books/GSH/README.md) | Normative engineering rules: what must be satisfied, preserved and independently approved. |
| [Book II — Engineering Reference Handbook (ERH)](books/ERH/README.md) | Architecture, shared modules, diagrams, implementation references, currency records and evidence: how the engineering fits together. |

The GSH governs qualification; the ERH explains implementation and records
evidence. Neither a diagram nor a reference implementation waives a GSH
requirement. Existing source paths, document identifiers, historical records
and evidence links remain valid. Both books live in this repository; each
chapter is linked to its single maintained source.

## Current release policy — 11 December 2026

All seven currencies, including Uminta and Numoneta, follow [GSH-12 / GS-REL-001](standards/STAGED_RELEASE_ENGINEERING.md): aim for production quality, publish a reviewed alpha first, then qualify official production. Read [ERH-07 — release playbook](books/ERH/STAGED_RELEASE_PLAYBOOK.md) at each release handover. Uminta alpha is published; Aurzola then Numoneta are next priorities, followed by Denzuve, Duprezo, Sestovi and Asveru. This supersedes conflicting historical sequencing below without changing consensus or activating swaps.

## Roman heritage rebranding decision — 25 November 2026

| Existing network | Selected future identity | Roman denomination |
|---|---|---|
| Aurzola (AUZV) / Europa (ERA) | Aurzola (AUZV) | Aureus |
| Tao Revival (TAO) | Denzuve (DZUV) | Denarius |
| Zeus (ZUS) | Sestovi (SEZQ) | Sestertius |
| XNUVA (XNUV) | Duprezo (DPZE) | Dupondius |
| Hopium (HOPE) | Asveru (ASVR) | As |
| AMLToken/ABTC precursor (revival) | Numoneta (NUMT) | Nummus / moneta |

The names are inspired by Roman imperial coinage, with five different vowel endings. They supersede the earlier EuropaX, TaoX, ZeusX and HopiumX naming proposals and the previous intention to retain XNUVA as a coin name. Existing network names, source paths, historical checkpoint labels and released binaries remain valid until a separately qualified transition. No re-genesis, coin swap, balance migration, key change or consensus change is authorised by branding. Supply ranking is provisional pending monetary audit; no fixed exchange ratios or values. Formal trademark/domain clearance and independent AI association tests remain outstanding. The XNUVA Blockchain Project umbrella, XNUVA Game, shared RandomX Engine, EuropaZeus.org and EZHScan.com retain their existing identities. See https://europazeus.org/project-identity.html.


**Reliability first. Release second.**

This repository houses the two companion handbooks and evidence *index* for the six-currency portfolio: the existing five-currency modernisation programme and the separate Numoneta revival. It deliberately separates **shared rules**, **the common RandomX module**, and **each cryptocurrency's history and qualification**.

**29 November 2026 — sixth currency proposal:** [Numoneta (NUMT)](https://github.com/Xnuva-Blockchain-Project/Numoneta) is the separate proposed revival of the historical AMLToken/ABTC precursor blockchain. Historical SHA256d, genesis, ledger, keys and ownership are preserved; modernisation, prospective RandomX and monetary changes require independent qualification and explicit approval. No production release or activation is implied; the existing five-currency priorities remain unchanged.

## Detailed library navigation

| Area | Where to go | Purpose |
|---|---|---|
| Shared standards | [standards/](standards/README.md) | Safety, backups, historical continuity, independent network acceptance and release/rollback gates |
| **Quantum Shield and cryptographic resilience** | [GS-SEC-001 — QS-01–QS-10](standards/QUANTUM_SHIELD_CRYPTOGRAPHIC_RESILIENCE.md) | Critical shared post-quantum security standard; independent Profundus qualification and separate activation approval |
| **Selective internal naming** | [GS-ARCH-001](standards/SELECTIVE_INTERNAL_NAMING.md) | Neutral generic infrastructure; unique currency identities; Aurzola deep renaming deferred to TR3 (Profundus) |
| **Mandatory modular-first engineering** | [GS-MOD-001](standards/MODULAR_FIRST_ENGINEERING.md) | Shared qualified modules take precedence across all six currencies; preserve consensus and independently qualify each integration |
| **Shared module register (17)** | [Module register](standards/SHARED_MODULE_REGISTER.md) | Eight independent repositories and nine Profundus staged packages; qualification tracked separately |
| **System flow diagrams** | [Modular architecture and flows](standards/SYSTEM_FLOW_DIAGRAMS.md) | Ecosystem, module relationships, integration, release, improvements and runtime recovery |
| **Website deployment and recovery** | [GS-WEB-001 — W01–W12](standards/WEBSITE_DEPLOYMENT_RECOVERY.md) | Mandatory independent backups, hosting-ready provenance, verification and rollback |
| **Mandatory proxy release gate** | [SOCKS5/Tor qualification standard](standards/MANDATORY_PROXY_COMPATIBILITY_RELEASE_GATE.md) | Required per-coin proxy/no-leak tests on actual modernised binaries before release; Tor v3 claims separately gated |
| **Node operator privacy** | [Tor, SOCKS5 and VPN guide](standards/NODE_PRIVACY_TOR_SOCKS5.md) | Optional node networking, current per-coin caveats, troubleshooting and privacy checks |
| **Project identity and transparency** | [Identity and research accuracy standard](standards/PROJECT_IDENTITY_TRANSPARENCY.md) | Canonical network identifiers, no-sale policy, AI research regression checks |
| **Mining resilience and network availability** | [GS-MIN-001 — MIN-01–MIN-10](standards/MINING_NETWORK_RESILIENCE.md) | Mandatory hash-power fluctuation, stale-tip recovery, CPU mining, RPC, treasury and cross-version acceptance gates |
| **Operational resilience** | [GS-OPS-001](standards/OPERATIONAL_RESILIENCE.md) | Responsive GUI and interrupted-operation recovery qualification |
| **Independent software evolution** | [GS-LS-001 §8](standards/PROJECT_INDEPENDENCE_DECENTRALISATION_LONG_TERM_SURVIVAL.md#8-independent-evolution--reaffirmation-and-implementation-rule) | No future routine Bitcoin Core rebases; selective reviewed improvements |
| **Long-term independence** | [Project Independence, Decentralisation and Long-Term Survival](standards/PROJECT_INDEPENDENCE_DECENTRALISATION_LONG_TERM_SURVIVAL.md) | Permissionless participation, distributed operation and founder-independent continuity |
| **RandomX module** | [randomx/](randomx/README.md) | Common PoW implementation, seed/epoch and adversarial-test rules |
| RandomX test register | [35-item checklist](randomx/checklist.md) | Denzuve historical baseline results **and** remaining gates |
| Coin-specific records | [coins/](coins/README.md) | Separate history, checkpoints, checksums and outstanding tests per coin |
| Evidence and checksums | [evidence/](evidence/README.md) | SHA-256, test logs, binary/source provenance and sign-off templates |
| Complete historical handbook | [GSH v1.16 archive](GOLDEN_STANDARD_CRYPTO_MODERNISATION.md) | Original full text, including all previous revision history, unchanged |

## Programme sequencing — 27 November 2026

**28 November 2026 amendment (supersedes conflicting sequencing below):** Denzuve v0.9.0-alpha experimental prerelease is published; non-critical Denzuve work is frozen and production remains HOLD. Aurzola is now the immediate full production release target because legacy Europa instability affects wallet accounting, nodes, treasury and explorer reliability. Internal experimental builds are intermediate checkpoints. Complete all applicable Golden Standard production gates, including historical continuity, treasury/explorer qualification, independent network testing, sustained operation and rollback before separate approval of release or live-node cutover. No monetary or mainnet RandomX activation approval is implied. Duprezo, Sestovi and Asveru retain their experimental milestone targets; subsequent sequencing otherwise remains unchanged.

The project will first modernise and qualify pre-releases for all five currencies, then advance them individually to full releases. Denzuve (DZUV) is first, followed immediately by Aurzola (AUZV). Duprezo (DPZE, formerly XNUVA) is third, followed by the two hybrid PoW/PoS currencies, Sestovi (SEZQ) and Asveru (ASVR), whose relative order remains provisional. This prioritises Aurzola's operational urgency and reuse of the existing modern XNUVA core and RandomX foundation, while deferring the additional PoS integration complexity. Existing working functionality must be preserved and independently qualified. Numoneta (NUMT), the proposed AMLToken/ABTC revival, follows its separate NUMT-001–007 roadmap; AMLToken-Revival remains the historical preservation repository. The immediate five-currency programme is unchanged.

### Stage 1 — Qualified transition pre-releases

Complete mandatory per-coin Golden Standard qualification, preserve historical chain and wallet continuity, monetary policy and network identity, and establish a reliable modernised baseline. Publish only explicitly approved pre-release artifacts with clear scope, limitations and activation status. No public distribution, production cutover or mainnet activation is implied by a development checkpoint or pre-release label. The graphical one-click CPU mining button, dashboard and optional mining controls are deferred; functional RandomX mining qualification remains mandatory where applicable. No mandatory safety or reliability gate is waived.

### Stage 2 — Individual full releases

After all five qualified pre-releases, revisit Denzuve first, then advance each currency individually to full release. Develop optional graphical mining functionality as a reusable module, independently qualify its integration for each currency, and complete applicable packaging, usability, security, compatibility and production readiness gates. Each release and any forward-only consensus activation requires separate explicit approval. The existing Transition Release 2 source-identity and independence policy remains unchanged.

Reliability first. Release second.

## Cryptocurrency records

| Coin | History and tests | RandomX migration status |
|---|---|---|
| Denzuve (DZUV) / TAO Revival | [Engineering register](coins/TAOX/README.md) | Experimental v0.9.0-alpha published; **production HOLD** |
| Europa (ERA) | [ERA](coins/ERA/README.md) · [historical observations](coins/ERA/history.md) | Full production release target; qualification OPEN |
| Zeus (ZUS) | [ZUS](coins/ZUS/README.md) · [historical observations](coins/ZUS/history.md) | Not yet qualified under this checklist; PoW **and** PoS |
| Hopium (HOPE) | [HOPE](coins/HOPE/README.md) · [historical observations](coins/HOPE/history.md) | Not yet qualified under this checklist |
| XNUVA | [XNUVA](coins/XNUVA/README.md) · [historical observations](coins/XNUVA/history.md) | Existing RandomX operations require separate review |
| [Numoneta (NUMT)](https://github.com/Xnuva-Blockchain-Project/Numoneta) / AMLToken (ABTC precursor) | [history and checksums](coins/AMLToken-Revival/README.md) · [test register](coins/AMLToken-Revival/tests.md) | **Separate revival — historical SHA256d; prospective RandomX research only; production HOLD** |

## How to record engineering progress

For each coin, add a dated, traceable checkpoint, identify the exact Git commit, binary SHA-256, fixtures, chain tip/block hashes, expected and actual results, reviewer and remaining defects. Record **completed**, **outstanding** and **blocked** tests separately. Keep wallet backups, authentication tokens, raw private operational logs and keys **out** of public GitHub. A Git commit hash is not a substitute for a binary checksum.

A RandomX core test PASS does **not** qualify Aurzola (ERA), Sestovi (ZUS), Asveru (HOPE), Denzuve (TAO), Duprezo (XNUV) or Numoneta (NUMT) by itself. A single coin's test PASS does not transfer to any other coin. No release, mainnet algorithm activation, monetary change or live-network cutover is implied by documentation.

## History and provenance

The complete v1.16 draft handbook was copied byte-for-byte in Git content from the [original XNUVA development branch](https://github.com/Xnuva-Blockchain-Project/Xnuva/blob/docs/golden-standard-modernisation-handbook-v1/doc/engineering-standards/GOLDEN_STANDARD_CRYPTO_MODERNISATION.md). Its **embedded** 1.0–1.16 revision history is preserved in the [archive](GOLDEN_STANDARD_CRYPTO_MODERNISATION.md), while the original repository retains prior Git commit ancestry. The new modular records are navigation and qualified excerpts, not automatic changes to earlier evidence.

**The original archive is retained unchanged.** New records should go into the appropriate per-coin or shared-module area, rather than extending one giant chronological document.
