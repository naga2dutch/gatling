# Payments Performance Test Suite (Gatling Java DSL)

## Overview

This repository contains a **Gatling Java DSL–based performance test suite** for payment initiation flows, covering:

*   **SICT / Instant payments (INST)**
*   **MICT (Multi Instruction Credit Transfers)**
*   **MASS‑SICT (Mass payments)**

The suite is designed with:

*   **Clear object‑oriented boundaries**
*   **Strict separation of concerns**
*   **Java DSL–compliant usage of Gatling**
*   **Realistic ISO‑20022–style payload generation**

The architecture intentionally avoids Scala‑DSL assumptions and works within the **constraints and guarantees of Gatling Java DSL**.

***

## Architecture and Sequence Diagrams

Architecture and Sequence Diagrams describing the runtime execution flow of the payment performance tests can be found in docs/architecture.md
The diagrams focus on control flow and responsibility boundaries, not low‑level implementation details.

***

## High‑Level Design Principles

### 1. Separation of Concerns

Each responsibility lives in exactly one place:

| Concern                                 | Layer        |
| --------------------------------------- | ------------ |
| Scenario flow & orchestration           | `scenario`   |
| Business configuration (who, what type) | `model`      |
| Data feeding (CSV, entity data)         | `feeder`     |
| Payload preparation                     | `action`     |
| JSON fragment construction              | `payload`    |
| HTTP execution                          | `action`     |
| Execution wiring                        | `simulation` |

***

### 2. Object‑Oriented Design Principles

The project applies classic OO principles:

*   **Single Responsibility Principle**
    *   Factories build JSON only
    *   Scenarios define flow only
    *   Actions orchestrate Gatling DSL steps only
*   **Open–Closed Principle**
    *   Adding a new payment type requires extending `PaymentType`
    *   Existing scenarios and factories remain unchanged
*   **Explicit Configuration**
    *   Payment behavior is defined by `PaymentContext`, not hidden session keys
*   **Immutable Configuration**
    *   Context objects are immutable once created

***

### 3. Gatling Java DSL First‑Class Constraints

This project **fully respects** Java DSL limitations:

✅ Feeders are only consumed via `feed()`  
✅ No imperative iteration over feeders  
✅ All batching logic is done via `repeat()` in DSL  
✅ Factories only read from `Session`  
❌ No `iterator()`, `next()`, or `Batchable` usage

This ensures correctness and future compatibility.

***

## Project Structure

src/
└── test/
    ├── java/
    │   ├── actions/            # PaymentInitiation, PaymentStatus etc.
    │   ├── feeders/            # Entity and queue feeder logic
    │   ├── helpers/            # ServiceDiscovery, paymentIdStore (queue)
    │   ├── models/             # Domain models (PaymentService, Context, Enums)
    │   ├── payload/            # payload factory 
    │   ├── scenarios/          # Business flows (INST, MICT, etc.)
    │   └── simulations/        # Load orchestration (TPS, users, duration)
    └── resources/
        ├── config/             # configuration files (inst-routes)
        ├── data/               # Test data / feeder files
        │   ├── creditor/       # creditor Entity accounts
        │   └── debtor/         # debtor Entity accounts
        ├── payloads/           # JSON payload templates
        └── gatling.conf        # Runtime configuration (no secrets)
docs/
    └── SequenceDiagrams.md     # control flow and responsibilies

***

## Package Responsibilities

### `model`

**Pure domain objects** (no Gatling dependencies)

*   `PaymentType`
    *   INST / MICT / MASS‑SICT
    *   Defines local instrument code and batching semantics
*   `PaymentContext`
    *   Binds debtor entity, creditor entity, payment type, and payment count
*   `Entity`
    *   Enumerates logical parties (debtor / creditor populations)

Why here:

> These classes represent **business intent**, not execution mechanics.

***

### `feeder`

**All CSV‑based and entity data feeding**

*   `EntityFeeder`
    *   Provides debtor data
    *   Provides creditor data
    *   Provides shared/common attributes

Why separate:

> Feeders are data sources. They should not leak into factories or scenarios.

***

### `payload`

**Pure JSON construction logic**

*   `CdtTrfTxInfFactory`
    *   Builds `cdtTrfTxInf[]` for INST & MICT
*   `MassCdtTrfTxInfFactory`
    *   Builds massive `cdtTrfTxInf[]` for MASS‑SICT

Characteristics:

*   Stateless
*   Session‑driven
*   No Gatling DSL calls
*   No feeders

Why separate:

> Factories should be **unit‑testable without Gatling**.

***

### `actions`

**Gatling DSL orchestration**

*   `PaymentPreparationActions`
    *   Computes:
        *   `nbOfTxs`
        *   `ctrlSum`
        *   `txAmount`
        *   `BtchBookg`
        *   `lclInstrmCd`
    *   Collects N creditors for batch payments using:
        *   `repeat(...)`
        *   `feed(...)`
    *   Invokes payload factories

*   `PaymentInitiationActions`
    *   Executes HTTP request
    *   Renders final request body
    *   Sends initiation call

Why separate:

> Preparation and execution evolve at different speeds and have different concerns.

***

### `scenario`

**Reusable scenario blueprints**

*   `AbstractPaymentScenario`
    *   Defines the canonical execution order
    *   Enforces preparation before initiation
*   `SictPaymentScenario`
    *   Single instant payments (batch size 1)
*   `MictPaymentScenario`
    *   Multiple transactions, different creditors
*   `MassSictPaymentScenario`
    *   Large batch variants

Why separate:

> Scenarios express **business use‑cases**, not technical steps.

***

### `simulation`

**Entry point(s) for Gatling**

*   `PaymentsSimulation`
    *   Assembles scenarios
    *   Defines load profiles
    *   Controls execution model

Why separate:

> Simulations wire scenarios together; they should contain no business logic.

***

## Supported Payment Flows

### SICT (Instant / INST)

*   One debtor
*   One creditor
*   One transaction
*   `lclInstrm = INST`
*   `BtchBookg = false`

Used for:

*   Low‑latency instant payments
*   Baseline throughput testing

***

### MICT

*   One debtor
*   Multiple different creditors
*   Moderate batch sizes
*   `lclInstrm = MCT`
*   `BtchBookg = true`

Used for:

*   Corporate multi‑beneficiary payments

***

### MASS‑SICT

*   One debtor
*   Many different creditors
*   Large batch sizes
*   `lclInstrm = MSCT`
*   `BtchBookg = true`

Used for:

*   Payroll
*   Supplier runs
*   Stress and capacity testing

***
## Configuration & Secrets

### gatling.conf

`gatling.conf` is not yet committed to the repository because key vault is not yet available

***

## How to Run a Test

### Prerequisites

*   Java 11+
*   Maven or Gradle
*   Gatling OSS (Java DSL) or Docker image from PREP
*   Docker in case Docker image from PREP is used

### Run all simulations locally

```bash
docker run -it -v ${PWD}/:/usr/bin/sut \
  --entrypoint /bin/sh \
  p20040globalroadrunneracr.azurecr.io/k6_global_roadrunner_image:stable
cd usr/bin/sut
mvn gatling:test
```

### Run a specific simulation

```bash
mvn gatling:test -Dgatling.simulationClass=simulation.PaymentsSimulation
```

***

## Simulations and Scenarios

### `PaymentsSimulation`

Defines one or more load profiles, for example:

*   Ramp SICT users
*   Steady MICT batch throughput
*   Spiked MASS‑SICT load

Scenarios can be combined or isolated depending on test goals.

***

## Extending the Framework

### Add a New Payment Type

1.  Extend `PaymentType`
2.  Add a new scenario class
3.  Reuse existing preparation + factories

### Add a New Payload Variant

1.  Add a new factory in `payload`
2.  Plug it into `PaymentPreparationActions`

### Add New Entities

1.  Extend `Entity`
2.  Add CSV data
3.  No code changes elsewhere

***
