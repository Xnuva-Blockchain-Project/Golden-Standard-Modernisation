# GS-MOD-001 — Modular-first engineering standard

Adopted: 29 November 2026. Status: mandatory engineering policy; not qualification evidence.

## 1. Scope and precedence

Apply to all seven currencies: Uminta (UMTA), Aurzola (AUZV), Denzuve (DZUV), Duprezo (DPZE), Sestovi (SEZQ), Asveru (ASVR) and Numoneta (NUMT).

An applicable, independently qualified shared project module takes precedence over duplicate standalone implementations. The modular framework is the default architecture for new development, repairs and modernisation, not an optional convenience. Existing modern clients are not exempt.

This precedence never overrides historical consensus, monetary policy, blockchain identity, existing ownership, security or mandatory release gates. Where equivalence or applicability is unproven, preserve the working implementation and qualify the shared alternative in isolation. Record and review any temporary exception, its reason, owner, evidence and conditions for retirement. No forced integration of experimental modules.

## 2. Common components

| Area | Required approach |
|---|---|
| RandomX | Shared engine with coin-specific consensus adapters and preserved historical algorithms |
| Localisation | Shared catalogues, deterministic generation and coin-owned presentation identity |
| CPU mining | Shared mining framework; preserve native reward rules and separate qualification |
| Wallet and GUI | Shared functional, safety and presentation components where applicable |
| Network privacy | Common Tor/SOCKS5 integration and mandatory per-coin leak/compatibility gates |
| Builds and packaging | Shared reproducible build, packaging and dependency verification tooling |
| Treasury | Shared accounting interfaces with coin-specific issuance and maturity rules |
| Explorer | Shared EZHScan integration interfaces and independent chain accounting |
| Qualification | Shared Golden Standard requirements, fixtures where suitable and evidence format |
| Branding | Common Roman heritage design and approved denomination conventions, without protocol changes |

Existing component-specific standards remain authoritative for detailed requirements. This list sets architecture direction, not a claim that every module already exists or is qualified.

### Authoritative module inventory

Maintain the dated [shared module register](SHARED_MODULE_REGISTER.md)
as the inventory companion to this standard. Repository or staging
existence does not establish qualification or universal applicability.

The [system flow diagrams](SYSTEM_FLOW_DIAGRAMS.md) show the architecture and required integration and release flow. They supplement, not replace, this standard.

## 3. Improve the module, not the fork

If a currency has a superior implementation, inspect its provenance, preserve a verified baseline, and evaluate the improvement for the shared module. Integrate only after review, compatibility and regression evidence. Other currencies adopt reviewed, pinned module revisions through their own independent qualification. Avoid silent duplication, unpinned dependencies, automatic production upgrades and coin-specific forks of generic code.

## 4. Integration and evidence gates

- Inventory existing functionality, protocol constants, dependency versions and licence obligations before replacement.
- Preserve coin-specific adapters for genesis, block identifiers, historical PoW/PoS, difficulty, seed schedules, signing domains, address encodings, wallet formats, issuance, maturity and network identity. Never flatten distinct consensus rules for architectural uniformity.
- Pin exact module revisions and verify source provenance, licences, checksums, deterministic offline builds and rollback paths.
- Compare old and new implementations with known vectors, boundary cases, malformed inputs and historical replay where applicable. Verify byte-level equivalence for consensus-sensitive paths, plus independent network, wallet, recovery and adverse-condition tests.
- Module qualification is not coin qualification. Each exact integrated release candidate must pass its applicable Golden Standard gates, including sustained operation, and receive separate approval before release or activation.
- Record component version, adapter, evidence, unresolved defects and deviations in each coin's engineering register. Preserve original references and previously published artifacts.

## 5. Development sequencing and independence

Prepare future coin source, tests and module integration on GitHub where practical while another coin undergoes workstation qualification. Do not consume resources or change environments required by ongoing qualification. Static inspection and committed tests are not executed PASS evidence.

This policy does not change the existing release sequence, deferred Transition Release 2 internal source-identity policy, or separate Numoneta revival gates. It does not authorise monetary changes, mainnet activation, production migration or release. Retain independent blockchains and release ownership, upstream attribution, and selective security backports.

## 6. Cumulative development and continuity

Before a new batch, identify the furthest verified repository baseline and inspect existing implementations, open branches, module versions and evidence. Reuse or extend qualified work rather than repeat it. Record exceptions and their justification.

Maintain a repository-based engineering register with exact commit and module references, completed scope, executed evidence, outstanding defects and the next unfinished batch. Chat summaries are navigation aids, not authoritative qualification records. Distinguish designed, implemented, integrated, executed-tested and production-qualified states. Never infer a PASS from committed tests or a prior estimate.

Select new and affected tests using the actual change and dependency impact. Reuse prior results only where source, relevant dependencies, configuration and environment remain applicable; preserve the original evidence reference. Run broader regression when shared dependencies, consensus, security, recovery or release gates require it. This provision does not waive any Golden Standard release gate.

At handover, reconcile branch ancestry and outstanding work, preserve verified checkpoints and avoid destructive history changes. Continue from the furthest appropriate verified baseline; keep experimental branches isolated until integration is qualified.

## 7. Mandatory module-first preflight — 12 December 2026

Before any new currency development, modernisation, maintenance or corrective batch:

1. Consult the shared module register and independent module repositories. Inspect the reference client's dependency acquisition, build scripts, CMake integration, exact pins and evidence. A missing vendored path is not evidence that an independent module is absent.
2. Use Uminta as the hybrid PoW/PoS reference and Aurzola as the pure PoW reference. Use Wallet-GUI for applicable hybrid presentation and Xnuva-PoW-GUI-Module for applicable pure PoW presentation. Never import donor consensus or monetary parameters merely to match the reference.
3. Prefer direct integration of the reviewed pinned module to copying or rewriting shared functionality. Distinguish module-owned code from necessary native host adapters. Document any unavoidable duplication or incompatible interface, review it, and plan retirement of the exception.
4. Maintain a per-consumer dependency manifest with repository, immutable revision, acquisition path, build target, interface contract, evidence references and differences. A module's presence is not proof it is linked or used.
5. Correct reusable defects centrally where applicable; review the shared change, pin the resulting revision and assess each affected consumer. No automatic live upgrades or unilateral consensus changes.
6. Inherit applicable executed evidence for unchanged qualified source and relevant dependencies/configuration. Focus new testing on modified code, adapters, historical compatibility, new integration boundaries and required release gates. Do not repeat entire qualification programmes without a documented technical or mandatory-gate reason.
7. Reuse shared packaging and localisation. Retain modernised coin artwork; where missing, temporarily use the shared Uminta splash layout with correct currency identity and dynamic version, deferring bespoke artwork until before production release.
8. Record module preflight and exceptions at each handover and independent review. Do not declare integration complete from source commits alone; verify the actual build and applicable operational gates.

This amendment preserves all existing Golden Standard requirements, including independent review, historical continuity, operational evidence and explicit release/activation approvals. It does not itself qualify a module or authorise a release.

**Seven independent currencies. One engineering standard. One modular philosophy.**

**Reliability first. Release second.**
