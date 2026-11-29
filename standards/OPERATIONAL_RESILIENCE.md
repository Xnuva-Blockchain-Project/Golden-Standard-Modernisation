# GS-OPS-001 — Graphical responsiveness and interrupted-operation recovery

Adopted 29 November 2026. Mandatory per-coin engineering and qualification requirements; no release sign-off. Applies to the five independent currencies and prospective Numoneta if revived.

## Responsive operation

The graphical responsiveness requirements in handbook section 18 remain mandatory. Keep the interface responsive during sync, rescan, mining, index rebuilding and migration; do not perform avoidable blocking I/O or lock waits on the GUI thread. Preserve correctness, transaction history, balances and status updates. Exercise loaded wallets, not only empty ones. Record event-loop delays, user-visible stalls, recovery and controlled shutdown; repeated unexplained freezes block release. Graphical redesign is separate and deferred.

## Interrupted operation and recovery

Test only with isolated disposable data, protected verified backups and no live production keys. Never deliberately interrupt production infrastructure for qualification. Test abrupt process termination, controlled VM power-loss simulation, interrupted initial sync, reindex/rescan, application upgrade and wallet migration; include disk-space exhaustion and truncated or corrupt database fixtures. Distinguish a safe controlled error requiring recovery from automatic recovery. Never promise recovery of unflushed data or repair by discarding valid history.

On restart verify canonical genesis, tip and chainwork at a common height, wallet ownership, transaction inventory and balances, mature/immature rewards, index completeness, and relevant treasury/explorer accounting. Compare to a separately verified reference; preserve evidence, logs and original backups. If integrity is uncertain, fail closed and provide a clear recovery path rather than silently reset, overwrite or accept a divergent chain. Native reindex/replay and independently verified backup restore are separate qualified options. Confirm application rollback does not imply database downgrade compatibility.

Record exact source/binary checksums, platform, fixture, interruption point, expected and actual behaviour, time to recovery, post-restart reconciliation and independent reviewer. Repeat applicable regression suites and 24–48h sustained operation on the final candidate. No unexplained loss of keys, funds, accepted history or incorrect accounting is acceptable. All prior Golden Standard gates remain in force.
