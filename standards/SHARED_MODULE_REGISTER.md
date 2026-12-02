# GS-MOD-001 — Shared module register

**Book II — [Engineering Reference Handbook (ERH)](../books/ERH/README.md), ERH-02.**
This is a maintained engineering inventory, not a normative standard.
Its companion GSH policy remains GS-MOD-001.

**Baseline: 2 December 2026. Scope: 17 shared engineering modules (8 independent repositories + 9 staged export packages).**

Companion register to [GS-MOD-001](MODULAR_FIRST_ENGINEERING.md).
Applies to Aurzola (AUZV), Denzuve (DZUV), Duprezo (DPZE), Sestovi (SEZQ),
Asveru (ASVR) and Numoneta (NUMT, separate revival). Applicability varies
by currency. The register does not authorize consensus changes, issuance
changes, releases or live activation.

For visual relationships and lifecycle flows, see the [system flow diagrams](SYSTEM_FLOW_DIAGRAMS.md).

## Independent repositories (8)

Repository existence verified on GitHub. Links are repository locations,
not qualified version pins. Standalone and per-consumer qualification
must be evidenced separately; no blanket PASS is assigned.

| ID | Module / repository | Responsibility |
|---|---|---|
| MOD-01 | [RandomX Engine](https://github.com/Xnuva-Blockchain-Project/Xnuva-RandomX-Engine) | Pinned PoW engine; chain-specific activation and seed adapters |
| MOD-02 | [Localisation](https://github.com/Xnuva-Blockchain-Project/Localisation) | Shared language resources and coin-specific presentation |
| MOD-03 | [Binary Builder](https://github.com/Xnuva-Blockchain-Project/Binary-Builder) | Build and artifact preparation tooling |
| MOD-04 | [Mining Module](https://github.com/Xnuva-Blockchain-Project/Xnuva-Mining-Module) | Reusable mining infrastructure |
| MOD-05 | [Proof-of-Stake Engine](https://github.com/Xnuva-Blockchain-Project/Xnuva-Proof-of-Stake-Engine) | Reusable PoS foundation; independent hybrid-network qualification |
| MOD-06 | [Quantum Shield](https://github.com/Xnuva-Blockchain-Project/Xnuva-QuantumShield) | Post-quantum protection research and implementation; production activation outstanding |
| MOD-07 | [Migration Module](https://github.com/Xnuva-Blockchain-Project/Xnuva-Migration-Module) | Migration infrastructure; preserve chain and wallet ownership |
| MOD-08 | [Difficulty Resilience](https://github.com/Xnuva-Blockchain-Project/Xnuva-Difficulty-Resilience) | Network availability and difficulty resilience; preserve each chain's rules |

## Profundus staged export packages (9)

All packages are preserved in the Aurzola repository, under
`programme/module-extraction/package/` on separate staging branches.
The immutable links identify the reviewed inventory snapshot, not a
production-approved dependency revision. No new repositories created yet.

| ID | Module / staging branch | Snapshot commit | Responsibility |
|---|---|---|---|
| MOD-09 | [PoW Consensus Transition](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/modules/pow-consensus-transition) | [`82c1010e938e`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/82c1010e938e22b0dd10b7d0202fbad264965260/programme/module-extraction/package) | Algorithm selection and seed-height transition arithmetic |
| MOD-10 | [Contextual Seed Tracker](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/modules/pow-contextual-seed-tracker) | [`570c9f1b4bad`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/570c9f1b4badb143c2b7adcea4606b066dbb0df1/programme/module-extraction/package) | Verified-header seed tracking and batch state |
| MOD-11 | [Difficulty Retarget Arithmetic](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/modules/pow-retarget-arithmetic) | [`850d7a75cea4`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/850d7a75cea474365c32d47b5daaf201bf0916e1/programme/module-extraction/package) | Historical target scaling |
| MOD-12 | [PoW Target and Chainwork](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/modules/pow-target-work) | [`7f520a51ab79`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/7f520a51ab797551274a6f299e21526d98f05fcf/programme/module-extraction/package) | Compact target checks and per-block work |
| MOD-13 | [Blockchain Ancestry](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/modules/chain-ancestry) | [`d81d7c53e17f`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/d81d7c53e17f227a4288968b137642657cd9af35/programme/module-extraction/package) | Ancestor, locator and common-ancestor traversal |
| MOD-14 | [Atomic Amount Arithmetic](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/modules/atomic-amount-arithmetic) | [`fddff0e502c4`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/fddff0e502c41240b9fb0a8ad0fc61af061e1fc1/programme/module-extraction/package) | Bounded atomic arithmetic and decimal conversions |
| MOD-15 | [Fee Ratio Arithmetic](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/modules/fee-ratio-arithmetic) | [`7d47165d5ced`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/7d47165d5cedbb2a8bab9aa122b9a5d46bc73a1e/programme/module-extraction/package) | Signed wide multiplication and division |
| MOD-16 | [Transaction Structure Validation](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/modules/transaction-structure) | [`4f1d44fdaece`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/4f1d44fdaece4a6672f78fd31fc97e85139fd8d5/programme/module-extraction/package) | Output checks, uniqueness, locks, ordinary value conservation |
| MOD-17 | [Merkle Commitment Infrastructure](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/modules/merkle-commitment) | [`0e58c69f58e2`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/0e58c69f58e251939aec120b95b6222d680c0fe6/programme/module-extraction/package) | Historical reduction, mutation detection and inclusion paths |

## Evidence and limits

Aurzola Profundus R3Q integrated baseline
[`38ed2511b4a4575a7ae8b38b1f77d4c3a851235b`](https://github.com/Xnuva-Blockchain-Project/Aurzola/commit/38ed2511b4a4575a7ae8b38b1f77d4c3a851235b):
[core run 46828616663](https://github.com/Xnuva-Blockchain-Project/Aurzola/actions/runs/46828616663) and
[GUI run 46828616737](https://github.com/Xnuva-Blockchain-Project/Aurzola/actions/runs/46828616737) concluded success.
This covers the tested Aurzola core configuration and targeted contracts
and native suites, not independent exported package installations,
all platform builds or other currencies. Full evidence review remains
required under the Golden Standard. R4 identity changes remain staged
and are not covered by R3Q PASS. Quantum Shield candidate smoke tests
are not live protected output or spending qualification.

## Register maintenance and extraction checklist

- Keep stable module IDs, exact repository/branch and reviewed commit, licence,
  dependency pins, supported consumers, qualification and outstanding defects.
- Create independent repositories for the nine staged packages during the
  development-machine session, retaining source provenance and licences.
- Verify clean standalone configure/build/test/install, downstream import,
  dependency resolution and a second isolated consumer or fixture.
- Record per-currency integration, historical equivalence, network acceptance,
  accounting, recovery and sustained operation before any production approval.
- Never replace a working implementation merely to claim modularity.
- Review and update the register whenever a module is added, merged, retired
  or independently qualified; do not count internal subcomponents twice.

## Counting boundary

This register counts shared core and build infrastructure, not currencies,
application projects (ExchangeTrade, Mercator, Passantum, EZHScan, etc.),
the Golden Standard handbook or the Market Value Engine (separate ecosystem
service). Internal Quantum Shield subcomponents and identity helpers are
not additional independently registered modules. The count is a dated
inventory, not a ceiling or a claim that all 17 are production-ready.
