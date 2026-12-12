# GS-MOD-001 — Shared module register

**Book II — [Engineering Reference Handbook (ERH)](../books/ERH/README.md), ERH-02.**
This is a maintained engineering inventory, not a normative standard.
Its companion GSH policy remains GS-MOD-001.

**Baseline: 2 December 2026 (MOD-01–17). Updated 12 December 2026: MOD-18–19 GUI repositories verified to exist; exact consumer pins and evidence to be reconciled. Current register: 19 core/build module repositories.**

Companion register to [GS-MOD-001](MODULAR_FIRST_ENGINEERING.md).
Applies to Uminta (UMTA), Aurzola (AUZV), Denzuve (DZUV), Duprezo (DPZE), Sestovi (SEZQ),
Asveru (ASVR) and Numoneta (NUMT). Applicability varies
by currency. The register does not authorize consensus changes, issuance
changes, releases or live activation.

For visual relationships and lifecycle flows, see the [system flow diagrams](SYSTEM_FLOW_DIAGRAMS.md).

## Existing independent repositories (MOD-01–08)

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

## Newly separated independent repositories (MOD-09–17)

Original packages remain preserved in Aurzola under
`programme/module-extraction/package/` on their staging branches.
On 2 December 2026, all nine were published as independent public repositories.
The published commit trees match their original qualified package trees exactly;
initial commit messages preserve source provenance. These are verified import
revisions, not production-approved dependency selections.

| ID | Independent repository | Original snapshot | Responsibility |
|---|---|---|---|
| MOD-09 | [PoW Consensus Transition](https://github.com/Xnuva-Blockchain-Project/Xnuva-PoW-Consensus-Transition) | [`82c1010e938e`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/82c1010e938e22b0dd10b7d0202fbad264965260/programme/module-extraction/package) | Algorithm selection and seed-height transition arithmetic |
| MOD-10 | [Contextual Seed Tracker](https://github.com/Xnuva-Blockchain-Project/Xnuva-Contextual-Seed-Tracker) | [`570c9f1b4bad`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/570c9f1b4badb143c2b7adcea4606b066dbb0df1/programme/module-extraction/package) | Verified-header seed tracking and batch state |
| MOD-11 | [Difficulty Retarget Arithmetic](https://github.com/Xnuva-Blockchain-Project/Xnuva-Difficulty-Retarget-Arithmetic) | [`850d7a75cea4`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/850d7a75cea474365c32d47b5daaf201bf0916e1/programme/module-extraction/package) | Historical target scaling |
| MOD-12 | [PoW Target and Chainwork](https://github.com/Xnuva-Blockchain-Project/Xnuva-PoW-Target-Chainwork) | [`7f520a51ab79`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/7f520a51ab797551274a6f299e21526d98f05fcf/programme/module-extraction/package) | Compact target checks and per-block work |
| MOD-13 | [Blockchain Ancestry](https://github.com/Xnuva-Blockchain-Project/Xnuva-Blockchain-Ancestry) | [`d81d7c53e17f`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/d81d7c53e17f227a4288968b137642657cd9af35/programme/module-extraction/package) | Ancestor, locator and common-ancestor traversal |
| MOD-14 | [Atomic Amount Arithmetic](https://github.com/Xnuva-Blockchain-Project/Xnuva-Atomic-Amount-Arithmetic) | [`fddff0e502c4`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/fddff0e502c41240b9fb0a8ad0fc61af061e1fc1/programme/module-extraction/package) | Bounded atomic arithmetic and decimal conversions |
| MOD-15 | [Fee Ratio Arithmetic](https://github.com/Xnuva-Blockchain-Project/Xnuva-Fee-Ratio-Arithmetic) | [`7d47165d5ced`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/7d47165d5cedbb2a8bab9aa122b9a5d46bc73a1e/programme/module-extraction/package) | Signed wide multiplication and division |
| MOD-16 | [Transaction Structure Validation](https://github.com/Xnuva-Blockchain-Project/Xnuva-Transaction-Structure) | [`4f1d44fdaece`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/4f1d44fdaece4a6672f78fd31fc97e85139fd8d5/programme/module-extraction/package) | Output checks, uniqueness, locks, ordinary value conservation |
| MOD-17 | [Merkle Commitment Infrastructure](https://github.com/Xnuva-Blockchain-Project/Xnuva-Merkle-Commitment) | [`0e58c69f58e2`](https://github.com/Xnuva-Blockchain-Project/Aurzola/tree/0e58c69f58e251939aec120b95b6222d680c0fe6/programme/module-extraction/package) | Historical reduction, mutation detection and inclusion paths |

## M02–M03 — exact source transfer evidence

Each row records the immutable published revision and exact matching Git tree.
The original source snapshot is linked above. No staging branch was deleted.

| ID | Published commit | Matching tree SHA-1 |
|---|---|---|
| MOD-09 | [`90a7e24085f518e76ca8c81a8f03dd4260b9423c`](https://github.com/Xnuva-Blockchain-Project/Xnuva-PoW-Consensus-Transition/commit/90a7e24085f518e76ca8c81a8f03dd4260b9423c) | `753716a520f3475bef5a2d3e390a2cc852c0631e` |
| MOD-10 | [`354fa5a52b104c15d285661640e40156843299df`](https://github.com/Xnuva-Blockchain-Project/Xnuva-Contextual-Seed-Tracker/commit/354fa5a52b104c15d285661640e40156843299df) | `3a1f750666075086263edeb658d106fb2d1fd174` |
| MOD-11 | [`ff8eb84d0fd20b530e46a3ba3daa6b3e355231de`](https://github.com/Xnuva-Blockchain-Project/Xnuva-Difficulty-Retarget-Arithmetic/commit/ff8eb84d0fd20b530e46a3ba3daa6b3e355231de) | `fb784f62ff3c7c0bfaec6ae1d27033d50ab8e383` |
| MOD-12 | [`c3b95fd4b83ca7753548ba9e4d702ae5d28c3cf2`](https://github.com/Xnuva-Blockchain-Project/Xnuva-PoW-Target-Chainwork/commit/c3b95fd4b83ca7753548ba9e4d702ae5d28c3cf2) | `80ed60dc7b76fa9f039055fe17f8c7db59937d23` |
| MOD-13 | [`29d6f59c9948460068421066cd9802359dd5e3d3`](https://github.com/Xnuva-Blockchain-Project/Xnuva-Blockchain-Ancestry/commit/29d6f59c9948460068421066cd9802359dd5e3d3) | `2f5d06b59afc065a6f1b2e47d4db71f57e8557ee` |
| MOD-14 | [`9383bc0d15608cb4a787a8034db15928ae5be907`](https://github.com/Xnuva-Blockchain-Project/Xnuva-Atomic-Amount-Arithmetic/commit/9383bc0d15608cb4a787a8034db15928ae5be907) | `20d25dd0ed806afcb51a1664eefdd14ebab287aa` |
| MOD-15 | [`92035486797f1a3a95850db610d45663dc877ee2`](https://github.com/Xnuva-Blockchain-Project/Xnuva-Fee-Ratio-Arithmetic/commit/92035486797f1a3a95850db610d45663dc877ee2) | `2a1827f2c8e5a7383809d99ec1331dc1c1ffc141` |
| MOD-16 | [`ffe41e3f192659cba361d9f80c8d5b73f87d85f8`](https://github.com/Xnuva-Blockchain-Project/Xnuva-Transaction-Structure/commit/ffe41e3f192659cba361d9f80c8d5b73f87d85f8) | `62509c5bb130145f4f088fbb39942b1163777592` |
| MOD-17 | [`1ca06017b4e6773e5cd6be22668e4781c8d82c14`](https://github.com/Xnuva-Blockchain-Project/Xnuva-Merkle-Commitment/commit/1ca06017b4e6773e5cd6be22668e4781c8d82c14) | `fe850c42f6df9a43e10a30131215dbe33f7f7f6e` |

[F3Y staged standalone build, test, installation and downstream consumer qualification](https://github.com/Xnuva-Blockchain-Project/Aurzola/actions/runs/46935085351)
passed at Aurzola commit `5dc1170ce4530cb78798bec1800e80e7cc88d98b`.
Exact tree equality carries that evidence to the identical imported contents;
it is not a fresh build in the destination repositories or a qualification of
new dependency wiring in any currency. MOD-10 depends on MOD-09 and MOD-16
on MOD-14. Pinning and per-consumer integration remain outstanding.

## GUI modules — MOD-18–19 (12 December 2026)

| ID | Independent repository | Responsibility | Reference consumer |
|---|---|---|---|
| MOD-18 | [Wallet-GUI](https://github.com/Xnuva-Blockchain-Project/Wallet-GUI) | Shared hybrid wallet GUI components | [Uminta Qt build integration](https://github.com/Xnuva-Blockchain-Project/Uminta/blob/main/core/src/qt/CMakeLists.txt) |
| MOD-19 | [Xnuva-PoW-GUI-Module](https://github.com/Xnuva-Blockchain-Project/Xnuva-PoW-GUI-Module) | Shared pure PoW GUI components | Aurzola (exact pin and integration evidence to reconcile) |

Repository existence verified. Uminta's Qt build explicitly includes the Wallet-GUI module at the externally acquired modules/wallet-gui path and invokes xnuva_add_wallet_gui. A missing vendored copy is not a missing module. Exact dependency pins, acquisition workflows, interface coverage and applicable qualification evidence must be recorded before adoption. No blanket PASS is asserted.

For future development and maintenance, consult GS-MOD-001 section 7 before implementing overlapping functionality. This register is not permission to alter historical consensus or remove native host adapters.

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
- M01–M03 completed for MOD-09–17: repositories created, exact source trees
  imported, and provenance verified; retain original staging evidence.
- M04 pending: integrate exact reviewed dependency revisions into each
  applicable currency without changing historical rules.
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
inventory, not a ceiling or a claim that all 19 are production-ready.
