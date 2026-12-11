# GS-REL-001 — Staged release engineering and community qualification

**Adopted:** 11 December 2026 | **GSH-12** | Owner-directed policy across Uminta, Aurzola, Numoneta, Denzuve, Duprezo, Sestovi and Asveru.

## 1. Mandatory alpha-first lifecycle

Aim for production quality from inception. Every newly modernised cryptocurrency, including the Numoneta historical revival, must pass through a deliberately classified public alpha before official production release, even if no production obstacles are found. Alpha is a positive engineering milestone, not a failed production release. No automatic advancement or calendar-driven approval.

This later amendment distinguishes experimental distribution from full production declaration. Existing G0–G8, Quantum Shield, proxy, mining, continuity, operational and other applicable production requirements remain mandatory for official production and separately authorised activation. Earlier text requiring full production evidence before any public distribution is superseded only to the extent of a documented, independently reviewed alpha scope under this standard. No safety-critical requirement is waived; an alpha label is not permission to expose users to a known critical defect.

## 2. Alpha readiness and scope

Before publication, establish the exact candidate's canonical chain identity, historical continuity and ownership, coin-specific monetary and consensus compatibility, safe wallet operation, applicable mining/staking and security integration, trustworthy package provenance, native startup/shutdown and independent public-network acceptance for offered packages. Evaluate security-critical paths and known failures; do not release known critical defects or unresolved material safety uncertainties. Where proxy functionality is exposed, establish safe failure/no silent direct fallback before encouraging its use; no unqualified privacy or security claims. Broader production proxy coverage and sustained-operation evidence may remain open only where the alpha scope and user safeguards are independently reviewed. No automatic transfer of a module or another currency's PASS.

Retain functioning wallets, mining, staking and protected features where applicable unless a specific demonstrated safety reason requires restriction. Disclose real mainnet funds, possible permanent loss, backup precautions, limits and outstanding evidence. No implied investment offer, guaranteed reward, activated swap or production readiness. Keep existing production infrastructure stable; use isolated acceptance environments and separately authorised live participation. Do not reset chains or bypass activation, recovery, production declaration or consensus safeguards.

## 3. Evidence and review discipline

Agree scope, exact source, expected results and approval gates before major work. Independent review remains mandatory. Dot and, where commissioned, Gemini examine the relevant evidence and distinguish confirmed critical defects, noncritical defects, missing production evidence, theoretical risks and enhancements. Require specific affected source, evidence, impact and proportionate corrective action; uncertainty about serious harm remains a blocker until resolved or safely excluded. Preserve accepted scoped evidence; repeat only affected assertions when a material change, contradictory evidence or a genuine gap warrants it. Do not reopen completed campaigns merely because a new release stage starts.

Use shared qualified modules, pinned revisions and common infrastructure. Each coin must independently demonstrate its integration, historical replay/continuity, monetary rules, network acceptance and applicable recovery. Aurzola stays pure PoW; Numoneta retains separately reconciled historical ownership and restitution. No routine upstream rebases or speculative redesign.

## 4. Distribution and approval

Reuse the Uminta GitHub build and packaging approach: Ubuntu x86-64, Windows x86-64, macOS Apple Silicon ARM64 where supported. Pin transitive dependencies, preserve manifests and hashes, verify package contents and native runtime, and test the actual offered archives on supported systems. Record application source, packaging source, embedded version, release tag, OS, exact downloadable SHA-256 and evidence. Avoid needless branches or recompilation; changes require scope justification and affected retesting. A platform-specific blocker need not hold an independently ready platform. Decide signing/notarization early; do not bypass platform security or imply unverified signing. Any nonstandard distribution must be explicitly disclosed and reviewed.

Require independent alpha readiness disposition and explicit owner approval of the exact release scope before publication. Record any historical owner exception accurately; do not equate it with independent approval or treat it as precedent waiving a gate. Verify published pre-release, tag, asset hashes and links. Update README, installation, security reporting, evidence register and website; verify actual deployment and preserve rollback. See [ERH-07](../books/ERH/STAGED_RELEASE_PLAYBOOK.md).

## 5. Community acceptance and production progression

Invite successful reports and defects, protect sensitive information and triage private vulnerabilities. Keep an evidence-linked outstanding-gate register. Use ordinary voluntary alpha operation to collect missing production evidence when safe, including real network acceptance, maturity/spendability, protected payments, applicable stake principal/rewards, fee and treasury accounting, explorer integration, restart/recovery, proxy resilience, desktop usability and sustained final candidate operation. Hazardous or adversarial tests stay isolated. Community reports are evidence leads, not automatic PASS or a substitute for independent verification.

Production requires all applicable Golden Standard gates, exact final artifact acceptance (including applicable 24–48h sustained evidence), reviewed security assurance, independently recorded GO and explicit owner approval. If compiled identity or other relevant content changes, qualify affected final-artifact assertions. No fixed alpha duration or download count confers readiness.

## 6. Current programme and recall

Uminta Christmas Alpha v0.1.0-alpha.1 was published 11 December 2026. Official production remains open. Sequence: Aurzola, Numoneta, Denzuve, Duprezo, Sestovi, Asveru, subject to owner direction. Each advances independently. At the start of every new release/modernisation handover, read this standard and ERH-07, the current currency register, and applicable GSH gates. These are authoritative repository references, not a reliance on conversational memory.

[Uminta published alpha](https://github.com/Xnuva-Blockchain-Project/Uminta/releases/tag/v0.1.0-alpha.1) · [Engineering register](https://github.com/Xnuva-Blockchain-Project/Uminta/blob/main/UMINTA-ENGINEERING-REGISTER.md) · [GS-SEC-001](QUANTUM_SHIELD_CRYPTOGRAPHIC_RESILIENCE.md) · [GS-MOD-001](MODULAR_FIRST_ENGINEERING.md)
