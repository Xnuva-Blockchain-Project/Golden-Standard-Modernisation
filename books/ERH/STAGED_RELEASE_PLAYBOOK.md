# ERH-07 — Staged release playbook and Uminta lessons

**11 December 2026.** Practical companion to [GSH-12 / GS-REL-001](../../standards/STAGED_RELEASE_ENGINEERING.md). This guide cannot waive normative requirements.

## Lessons to carry forward

| Uminta lesson | Repeatable action |
|---|---|
| Repeated historical qualification | Maintain scoped accepted/open/blocked evidence, map source deltas to affected assertions, close only gaps. |
| Review scope expansion | Agree acceptance gates early; require concrete evidence and minimal correction; distinguish alpha from production. |
| Branch and rebuild churn | Prefer a consolidated main, narrow justified changes, pinned builds and retained binary hashes. |
| macOS dependency drift and packaging | Lock dependency versions and checksums before CI; isolate subprocess input, verify active dependency versions, confine symlinks, audit bundled libraries and signatures. Decide notarization/support before offering the platform. |
| Packaging and runtime disconnected | Build once per relevant source, preserve artifacts, test exact final archives on native runners including public-network join separately from offline smoke tests. |
| Outer vs inner archive hashes | Record the actual public download digest separately from CI artifact container digest. |
| Evidence expiry | Retain checksummed build/runtime manifests and logs before Actions expiry, protect secrets. |
| Publication UI and wrong asset | Use release asset upload area, not Markdown attachment area; confirm tag, target, pre-release flag and all exact filenames; verify public release API after publication. |
| Stale docs and private repository raw links | Update public docs with release milestone; deliver authenticated hosting-ready files, verify deployment and rollback. |
| Infrastructure exposure | Preserve permanent nodes/wallets/mining; separate development, disposable testing and real-network acceptance. |

## Reusable release checklist

Copy into the currency register; each item needs status, evidence link, exact identity, reviewer and open risk as applicable.

- [ ] Read GSH-12, applicable GSH gates and current coin register.
- [ ] Preserve canonical genesis/history, ownership, backups and monetary rules; reconcile coin-specific consensus and module integration.
- [ ] Identify accepted historical evidence and affected gaps; agree independent review scope.
- [ ] Resolve critical safety defects and material uncertainties; record alpha/production disposition separately.
- [ ] Pin build and packaging dependencies, compile only when needed; retain source, manifest, runtime and archive hashes.
- [ ] Verify exact offered packages: native startup/shutdown, wallet and applicable mining/staking/security integration, public sync and canonical identity; assess exposed proxy safety.
- [ ] Verify supported desktop versions and platform signing limitations; exclude unsafe or unready platform.
- [ ] Record real-funds warnings, backup/recovery, known limits, version/build identity, checksums and public/private reporting routes.
- [ ] Obtain independent alpha review and explicit owner approval; publish as pre-release, not official production.
- [ ] Verify published assets and digest equality; update main README, INSTALL, SECURITY, engineering register, website/news/downloads and verify hosting.
- [ ] Collect community reports and safe operational evidence; triage, reconcile and keep outstanding production gate register current.
- [ ] Obtain independent final GO and owner approval on exact production candidate after all applicable gates pass.

## Reuse starting points

Uminta is the reference, not a transferable certification. Inspect its [.github/workflows](https://github.com/Xnuva-Blockchain-Project/Uminta/tree/main/.github/workflows), [alpha guide](https://github.com/Xnuva-Blockchain-Project/Uminta/blob/main/docs/ALPHA_TESTING.md), [engineering register](https://github.com/Xnuva-Blockchain-Project/Uminta/blob/main/UMINTA-ENGINEERING-REGISTER.md), [release](https://github.com/Xnuva-Blockchain-Project/Uminta/releases/tag/v0.1.0-alpha.1), [portable packaging run](https://github.com/Xnuva-Blockchain-Project/Uminta/actions/runs/48835241890) and [native runtime run](https://github.com/Xnuva-Blockchain-Project/Uminta/actions/runs/48839463646). Hosted runtime was offline; do not misrepresent it as exact-package public sync. The first alpha's owner-approved non-notarized macOS distribution and outstanding independent final package approval are documented historical exceptions, not standard PASS results.

For Aurzola use pure-PoW GUI and legacy consensus/activation boundaries. For Numoneta independently reconcile historical restitution and ownership. For hybrid currencies preserve applicable staking. Keep scope coin-specific and use the same release evidence format.

## Handover minimum

Record current objective (alpha or official production), canonical repository/main SHA, deployed baseline versus candidate, accepted/open gates, exact binary hashes, next narrowly authorised action, known limits, reviewer decision and owner approval. Start future sessions from GSH-12 and ERH-07 rather than reconstructing policies from old chats.
