# GS-ARCH-001 — Selective internal naming and identity standardisation

Adopted: 30 November 2026. Status: standing engineering policy; implementation deferred, qualification open (O).

## 1. Scope and principle

Apply to Aurzola (AUZV), Denzuve (DZUV), Duprezo (DPZE), Sestovi (SEZQ), Asveru (ASVR) and the separate prospective Numoneta (NUMT) revival, subject to its own revival gates. Complement GS-MOD-001 and GS-LS-001.

**Standardise what is common. Individualise what identifies a currency. Preserve compatibility and provenance. Avoid unnecessary renaming.**

Use neutral, descriptive engineering names for genuinely non-identifying infrastructure. Do not impose a universal brand prefix or use xnuva, xbp or xnuvabp as a blanket replacement for inherited identifiers. This does not change the existing umbrella organisation name, module repository names, historical records or public attribution.

## 2. Classify before renaming

| Class | Meaning | Required treatment |
|---|---|---|
| A | Non-identifying shared infrastructure | Prefer existing descriptive names; standardise genuinely equivalent generic components across currencies. |
| B | Currency-specific identity or behaviour | Retain distinct currency-owned names, parameters and release ownership. |
| C | Compatibility-sensitive or persistent identity | Preserve existing semantics and identifiers unless a separately reviewed compatibility and migration plan proves safety. |
| D | Historical provenance and attribution | Preserve original licences, copyright, Git ancestry, legitimate upstream technical references and historical records. |

An identifier can have more than one role; apply the stricter protection. Where classification is uncertain, leave it unchanged pending review. A directory name alone does not establish that its contents are generic.

## 3. Illustrative naming rules (not a rename manifest)

| Inherited example | Possible neutral name | Condition |
|---|---|---|
| share/bitcoin/ | share/core/ | Only for non-identifying resources; audit install paths, resource lookups and co-installation first. |
| bitcoin_crypto | core_crypto | Only if genuinely generic and target/export names do not collide. |
| bitcoin_util | core_util | Only if genuinely generic. |
| bitcoin_common | core_common | Only after separating any currency-specific responsibilities. |
| TAO_ENABLE_RANDOMX | ENABLE_RANDOMX | Only after reviewing build scripts, cache variables and compatibility. |

Keep descriptive names already in use (e.g. crypto/, util/, mining_engine and migration_engine where appropriate). Do not rename a component merely to achieve superficial uniformity. Shared source naming does not imply shared binaries, identical consensus or automatic integration. Where neutral names collide in a combined build or installation, use target scoping or currency-specific names as appropriate.

Currency-specific core directories, application executables, installed resources, package IDs, service names, wallet/data locations, configuration, network identity, consensus adapters, monetary rules and coin-specific tests remain distinguishable. Preserve historical protocol and storage identifiers (including genesis, signing domains, address prefixes, network magic and serialization). This policy authorises no consensus, monetary, wallet or network changes.

## 4. Reusable methodology and qualification

1. Inventory actual inherited paths, identifiers, references, ownership, dependencies and compatibility implications; record class, proposed action, rationale and evidence in a reviewed register.
2. Develop a reusable, explicit allowlisted mapping or conversion methodology for Class A; parameterise legitimate Class B differences. Never perform indiscriminate global replacement. Preserve Classes C and D unless a separate authorised compatibility change applies.
3. Separate mechanical renames from behavioural changes; pin the baseline, preserve recoverable source and record exact diffs. Audit build graphs, scripts, generated files, packaging, translations, resource lookup, platform integration and co-installation.
4. Verify clean builds, complete test inventory and regression coverage, historical replay, protocol and wallet equivalence, independent network acceptance and all applicable Golden Standard release gates on each exact candidate. Record exceptions and rollback. Reusable methodology or shared-module PASS is not transferable coin qualification.

## 5. Programme sequencing — Aurzola

Aurzola TR1 (Frankenstein) is the historical experimental baseline. TR2 (Phoenix) is the functional and reliability-focused production programme. Complete its agreed features and all existing release gates before beginning deep internal renaming. Residual internal inherited names are acceptable in Phoenix where they do not impair safety, functionality or the required public-facing currency identity.

TR3 (Profundus) is the separately scoped deep internal identity and architectural standardisation programme. Aurzola is the intended first practical reference for this methodology, subject to separate development entry and independent qualification. Reuse the method for the other currencies at their appropriate authorised milestones; do not change their current priorities or Numoneta's separate revival gates.

This dated amendment supersedes conflicting Aurzola-specific source-renaming sequencing and reference-implementation provisions in the earlier GS-LS-001 section 7 roadmap. Other safeguards and independent evolution requirements remain in force. No source refactor, release, production deployment or activation is authorised by this documentation alone.

## 6. Common major-release generation naming — adopted 3 December 2026

Every new major software generation MUST have a single project-wide release name, used across all six currencies: Aurzola (AUZV), Denzuve (DZUV), Duprezo (DPZE), Sestovi (SEZQ), Asveru (ASVR) and Numoneta (NUMT). The canonical public designation is "<Currency> <Generation>", for example Denzuve Profundus. Profundus is the common designation for the current deep-modernisation generation; use the same convention for subsequent major generations.

Use the generation name consistently in development programmes, release notes, operator-facing documentation and release identification. Record the actual currency-specific software version, source commit, build identity and qualification status alongside it. Minor updates, patches and release candidates retain the parent generation name with their own version and status; they do not create a new generation.

Shared generation naming is not proof of identical features, binary equivalence, simultaneous release, qualified integration, or mainnet activation. Currency-specific release gates, historical compatibility, monetary policy, network identity, and Numoneta's separate revival gates remain mandatory. Never relabel existing historical artifacts or imply that an unreleased generation is deployed. Record each currency's actual deployed generation separately from its development target.

**Reliability first. Release second. Integrity always.**
