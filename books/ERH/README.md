# Book II — Engineering Reference Handbook (ERH)

**XNUVA Blockchain Project | Engineering Library | Book II**

**Established: 2 December 2026**

The ERH is the technical reference book: how the modular ecosystem is
structured, how components relate and how engineers trace development,
integration, operation and evidence. It serves all seven independent
currencies and their applicable supporting applications.

The ERH is descriptive and evidence-linked. The [Golden Standard Handbook
(GSH)](../GSH/README.md) remains authoritative for mandatory engineering
rules, qualification, release and activation decisions.

## Contents

| Chapter | Subject | Maintained reference |
|---|---|---|
| ERH-01 | System architecture and six lifecycle flow diagrams | [System flow diagrams](../../standards/SYSTEM_FLOW_DIAGRAMS.md) |
| ERH-02 | Shared module catalogue — 17 registered modules in 17 independent repositories | [Shared module register](../../standards/SHARED_MODULE_REGISTER.md) |
| ERH-03 | Common PoW architecture, RandomX contracts, seed/epoch and multicore qualification | [RandomX reference](../../randomx/README.md) · [Test checklist](../../randomx/checklist.md) |
| ERH-04 | Node privacy, Tor, SOCKS5 and VPN operator guidance | [Node operator guide](../../standards/NODE_PRIVACY_TOR_SOCKS5.md) |
| ERH-05 | Currency-specific architecture, historical continuity, checkpoints and qualification records | [Six currency engineering records](../../coins/README.md) |
| ERH-06 | Test evidence, checksums, audit trail and sign-off templates | [Evidence and checksums](../../evidence/README.md) |
| ERH-07 | Staged release playbook, Uminta lessons and reusable checklist | [Release playbook](STAGED_RELEASE_PLAYBOOK.md) |

## Technical reference roadmap

Future chapters may document detailed module interfaces, chain-specific
adapter contracts, build and packaging processes, wallet and Quantum
Shield architecture, mining and treasury interfaces, application
integration, recovery runbooks, and developer onboarding. These are
proposed reference areas, not claims of completed implementations.
Record exact source revisions, dependencies, tested configurations,
limitations and the corresponding GSH requirements.

## Maintenance

The ERH owns the living architecture diagrams and module register.
Existing reference files are deliberately linked in place so URLs,
relative links and historical citations remain valid. New ERH-only
chapters may be placed here; update the table of contents and relevant
cross-references. Do not maintain duplicate authoritative copies.

The 17-repository baseline is a dated count, not a ceiling. Distinguish
staged packages, standalone qualification, integrated qualification
and live activation. Never infer production status from reference
diagrams or repository existence. Each currency retains its own
consensus, ledger, wallet, monetary policy and release decisions.

[Book I — Golden Standard Handbook (GSH)](../GSH/README.md) |
[Return to the engineering library](../../README.md)
