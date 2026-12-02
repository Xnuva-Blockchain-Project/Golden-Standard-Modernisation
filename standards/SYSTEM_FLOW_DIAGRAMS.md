# System flow diagrams and modular architecture

**Book II — [Engineering Reference Handbook (ERH)](../books/ERH/README.md), ERH-01.**
Reference diagrams; mandatory rules remain in [Book I — GSH](../books/GSH/README.md).

**GS-MOD-001 companion — 2 December 2026**

These diagrams explain the engineering architecture of the XNUVA Blockchain
Project. The [shared module register](SHARED_MODULE_REGISTER.md) is the
authoritative inventory and evidence index. The [modular-first standard](MODULAR_FIRST_ENGINEERING.md)
governs integration; the [Golden Standard release gates](../GOLDEN_STANDARD_CRYPTO_MODERNISATION.md#9-golden-standard-release-gates)
remain mandatory.

**Reading the diagrams:** solid arrows show logical flow or a required
engineering step; dotted arrows show policy, optional applicability or
a planned integration. Arrows do not establish live deployment or
qualification. Each currency has its own chain, keys, monetary rules,
network and release authority. The handbook is an engineering policy,
not a runtime controller.

## 1. Ecosystem overview

```mermaid
flowchart TB
    GSH["Golden Standard Handbook<br/>Engineering policy and evidence"]
    MODULES["Shared engineering modules<br/>17 independent repositories"]
    ADAPTER["Currency-specific integration<br/>Pinned modules and native policy adapters"]
    subgraph COINS["Six independent blockchains"]
        direction LR
        AUZV["Aurzola<br/>AUZV"]
        DZUV["Denzuve<br/>DZUV"]
        DPZE["Duprezo<br/>DPZE"]
        SEZQ["Sestovi<br/>SEZQ"]
        ASVR["Asveru<br/>ASVR"]
        NUMT["Numoneta<br/>NUMT — separate revival"]
    end
    subgraph APPS["Supporting ecosystem — independently qualified"]
        direction LR
        EZH["EZHScan<br/>Read-only indexing"]
        ET["ExchangeTrade<br/>Exchange and escrow"]
        MERC["Mercator<br/>Marketplace"]
        PASS["Passantum<br/>Chess and rewards"]
        TRE["Treasury and mining<br/>Per-currency accounting"]
        FAUCET["Bull-v-Bear<br/>Faucet"]
    end
    GSH -.-> MODULES
    GSH -.-> ADAPTER
    MODULES --> ADAPTER
    ADAPTER -.-> AUZV
    ADAPTER -.-> DZUV
    ADAPTER -.-> DPZE
    ADAPTER -.-> SEZQ
    ADAPTER -.-> ASVR
    ADAPTER -.-> NUMT
    COINS -. "Chain-specific interfaces" .-> APPS
```

Shared code does not imply a shared ledger, common consensus, common
treasury custody or centrally controlled network. Supporting applications
must independently qualify each enabled currency adapter. Numoneta is
included in the architecture but remains a separate historical revival.
ExchangeTrade's separate non-monetary data ledger is not a seventh currency.

## 2. Shared module architecture

Every registered module appears once. Grouping is functional, not a claim
that every module links to every other module. All seventeen labels identify independent repositories (MOD-01–17).
MOD-09–17 were imported from the original qualified staging snapshots.

```mermaid
flowchart TB
    subgraph CONS["Consensus and network resilience"]
        direction TB
        M01["MOD-01 RandomX Engine"]
        M05["MOD-05 Proof-of-Stake Engine"]
        M08["MOD-08 Difficulty Resilience"]
        M09["MOD-09 PoW Consensus Transition"]
        M10["MOD-10 Contextual Seed Tracker"]
        M11["MOD-11 Difficulty Retarget Arithmetic"]
        M12["MOD-12 PoW Target and Chainwork"]
        M09 --> M10
    end
    subgraph TX["Chain and transaction infrastructure"]
        direction TB
        M13["MOD-13 Blockchain Ancestry"]
        M14["MOD-14 Atomic Amount Arithmetic"]
        M15["MOD-15 Fee Ratio Arithmetic"]
        M16["MOD-16 Transaction Structure Validation"]
        M17["MOD-17 Merkle Commitment Infrastructure"]
        M14 --> M16
    end
    subgraph PLATFORM["Security, operation and presentation"]
        direction TB
        M02["MOD-02 Localisation"]
        M03["MOD-03 Binary Builder"]
        M04["MOD-04 Mining Module"]
        M06["MOD-06 Quantum Shield"]
        M07["MOD-07 Migration Module"]
    end
    ADAPTER["Currency-owned adapter boundary<br/>Genesis, chain identity, consensus, issuance,<br/>activation, address and wallet compatibility"]
    CONS -. "Applicable qualified components" .-> ADAPTER
    TX -. "Applicable qualified components" .-> ADAPTER
    PLATFORM -. "Applicable qualified components" .-> ADAPTER
    ADAPTER --> CORE["Independent currency core, node and wallet"]
```

The two solid module-to-module arrows are the explicit package relationships:
MOD-10 consumes MOD-09 and MOD-16 consumes MOD-14. Other runtime and
build dependencies require their own reviewed dependency manifests.
The PoS engine is only applicable to independently qualified hybrid
networks; RandomX activation and Quantum Shield protection remain
chain-specific. Historical Merkle infrastructure must not be mistaken
for a new Quantum Shield commitment format.

## 3. Module-to-currency integration

```mermaid
flowchart TD
    A["Module source and provenance"] --> B["Standalone build, tests and install"]
    B --> C["Downstream import and independent consumer fixture"]
    C --> D{"Module qualified for intended scope?"}
    D -->|No| FIX["Correct defect and retain evidence"]
    FIX --> B
    D -->|Yes| PIN["Pin reviewed exact revision"]
    PIN --> AD["Coin-specific adapter<br/>Preserve native historical rules"]
    AD --> BUILD["Build isolated currency candidate"]
    BUILD --> COMP["Historical replay and compatibility checks"]
    COMP --> GS["Per-currency Golden Standard gates"]
    GS --> DEC{"All mandatory gates satisfied?"}
    DEC -->|No or unknown| HOLD["HOLD — correct and requalify affected gates"]
    HOLD --> AD
    DEC -->|Yes| REVIEW["Independent release review"]
    REVIEW --> APPROVE{"Explicit release approval?"}
    APPROVE -->|No| STOP["Retain qualified candidate"]
    APPROVE -->|Yes| RELEASE["Approved distribution"]
    RELEASE -. "Separate approval if consensus changes" .-> ACT["Forward-only activation qualification"]
```

A module PASS is not a currency PASS. The nine separated packages have
passed staged installation and downstream fixture qualification (F3Y),
with exact source-tree equality verified at publication. New pinned
currency integrations and their affected qualification remain outstanding.
Aurzola R3Q integrated test success does not transfer to other currencies
or to later R4 source changes. Live activation requires its own
network-specific qualification and approval.

## 4. Golden Standard release flow

```mermaid
flowchart TD
    START["Freeze exact source, binary and recovery baseline"] --> G0["G0 — Baseline"]
    G0 --> G1["G1 — Historical consensus"]
    G1 --> G2["G2 — Wallet continuity and spendability"]
    G2 --> G3["G3 — Independent network acceptance"]
    G3 --> G4["G4 — Economics and maturity"]
    G4 --> G5["G5 — Dependent systems, where applicable"]
    G5 --> G6["G6 — Recovery and restart"]
    G6 --> G7["G7 — Sustained operations<br/>Normally 24–48 hours minimum"]
    G7 --> ALL{"Every applicable gate passed?"}
    ALL -->|No or unknown| HOLD["Release HOLD"]
    HOLD --> REPAIR["Document cause, repair and reopen affected gates"]
    REPAIR --> G0
    ALL -->|Yes| G8["G8 — Independent review and operator approval"]
    G8 --> APPROVAL{"Approved?"}
    APPROVAL -->|No| HOLD
    APPROVAL -->|Yes| REL["Release within approved scope"]
```

The sequence is a logical evidence progression, not a requirement to repeat
unaffected tests or prevent parallel test execution. Additional applicable
standards, including proxy compatibility and mining resilience, remain
mandatory. A justified N/A requires approval. Release and forward-only
consensus activation are separate decisions.

## 5. Modular improvement propagation

```mermaid
flowchart TD
    FIND["Improvement discovered in any currency"] --> REVIEW["Review provenance, scope and native compatibility"]
    REVIEW --> GENERIC{"Genuinely reusable?"}
    GENERIC -->|No| NATIVE["Keep in currency-specific adapter"]
    GENERIC -->|Yes| MODULE["Improve the existing shared module"]
    MODULE --> TEST["Independent contract and regression qualification"]
    TEST --> RESULT{"Pass?"}
    RESULT -->|No| MODULE
    RESULT -->|Yes| PIN["Publish reviewed module revision"]
    PIN --> SELECT["Select applicable independent currency"]
    SELECT --> ADOPT["Integrate pinned revision in isolated candidate"]
    ADOPT --> GATES["Qualify that currency under GSH"]
    GATES --> DEC{"Release approved?"}
    DEC -->|No| HOLD["Keep working production baseline"]
    DEC -->|Yes| RELEASE["Currency-specific release"]
    RELEASE -. "New evidence and improvements" .-> FIND
```

Do not propagate a coin-specific rule into generic code or force a
synchronised upgrade of all networks. Shared security improvements
may be reviewed once at module level, but each exact consumer remains
responsible for its own integration.

## 6. Runtime operational and recovery flow

```mermaid
flowchart TD
    MINER["Permissionless miner<br/>Or qualified PoS staker where applicable"] --> NODE["Currency node<br/>Native candidate and consensus validation"]
    NODE --> ACCEPT{"Independent network accepts block?"}
    ACCEPT -->|No| REJECT["Reject or classify stale/orphan<br/>No reward credit"]
    ACCEPT -->|Yes| CHAIN["Accepted chain tip and block identity"]
    CHAIN --> WALLET["Wallet records eligible reward"]
    WALLET --> MAT["Chain-specific maturity and confirmations"]
    MAT --> SPEND["Spendable balance"]
    SPEND -. "Authorized credit, where applicable" .-> TRE["Treasury bridge and ledger<br/>Idempotent reconciliation"]
    CHAIN --> EXPLORER["Read-only explorer indexing<br/>Tip and reorg reconciliation"]
    TRE -.-> APPS["Qualified dependent applications"]
    NODE --> MON["Monitoring and restart/recovery"]
    WALLET --> MON
    EXPLORER --> MON
    TRE --> MON
    MON --> CHECK{"Continuity and accounting verified?"}
    CHECK -->|Yes| NODE
    CHECK -->|No| SAFE["Pause affected operations<br/>Preserve evidence and restore verified state"]
    SAFE --> CHECK
```

Explorer indexing follows accepted chain data independently of reward
maturity; an indexed reward is not necessarily spendable. A reorg must
reconcile wallet, treasury and explorer state without duplicate credit.
Recovery must not bypass consensus or overwrite original backups.
This is a target operating model, not proof of live deployment.

## Maintenance and evidence

Update these diagrams whenever the module register or architectural
boundaries change. Keep module IDs and currency identifiers aligned with
the register. Review every new arrow for its actual meaning and
applicability. Preserve the distinction between staged code, qualified
module, qualified integrated candidate and live activated functionality.

The diagrams are explanatory aids, not release approval, proof of
consensus equivalence, or production qualification. For the dated
inventory and exact source evidence see the [shared module register](SHARED_MODULE_REGISTER.md).
