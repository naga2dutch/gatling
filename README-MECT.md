# MECT Integration — Change Summary & Developer Guide

## Overview

This document describes the integration of **MECT (Multi-Entity Credit Transfer)** batch logic into the Gatling Java DSL performance test suite. The original logic was a **LoadRunner (VuGen) Java action script** implementing the full MECT E2E payment flow. It has been fully refactored into the project's existing layered architecture.

---

## What is MECT?

MECT is a batch payment type where a single debtor initiates multiple credit transfers to different creditors within one ISO-20022 `pain.001.001.10` XML file. Key characteristics:

| Property | Value |
|---|---|
| Payment scheme | Multi-Entity Credit Transfer |
| Payload format | XML — `pain.001.001.10` |
| Batch booking | `true` |
| Local instrument | `INST` |
| Initiation mechanism | Sidecar file-upload service |
| Success terminal state | `ACCC` (Accepted Credit/Charges) |
| Failure terminal states | `RJCT` (Rejected), `PAEX` (Payment Execution partial) |

---

## What Changed

### From LoadRunner VuGen → Gatling Java DSL

The original LoadRunner script was a monolithic `action()` method (~500 lines) mixing:
- TLS/SSL context setup
- XML payload string building
- File I/O
- HTTP calls with `java.net.http.HttpClient`
- Polling loop with `Thread.sleep`
- Rejection inquiry pagination
- Timing calculations

All of this is now split across the proper architectural layers.

---

## New & Modified Files

### Model Layer

#### `models/PaymentType.java` *(modified)*
- Added **`MECT`** enum variant with:
  - Sidecar initiation endpoint (`sidecarHost` session key)
  - Transactions inquiry endpoint (`/v2/omaap/payments/list/transactions?offset=0&limit=500`)
  - Standard recovery endpoint
  - `isBatch() = true` (BtchBookg enabled)
  - `isXmlPayload() = true`
  - `tenantProduct() = "MECT"`
- Added two new **abstract methods** to the enum:
  - `boolean isXmlPayload()` — distinguishes XML from JSON initiation (all existing types implement it as `false`)
  - `String tenantProduct()` — returns the `omaap.tenant.product` label value

#### `models/PaymentStatus.java` *(modified)*
- Added **`ACCP`** — Accepted Conditionally Pending (release checkpoint)
- Added **`ACCC`** — Accepted Credit/Charges (final success for MECT batch)
- Updated **`isTerminal()`** to include `ACCC` alongside `ACSC`, `RJCT`, `PAEX`

---

### Helper Layer

#### `helpers/RejectionCategorizer.java` *(new)*
Stateless helper that classifies ISO-20022 rejection reason codes:

| Category | Default Codes |
|---|---|
| **TECHNICAL** | `TM01`, `SM01` |
| **FUNCTIONAL** | `AC02`, `AC04` |
| **UNKNOWN** | anything else |

Configurable via system properties:
```
-Dmect.technical.error.codes=TM01,SM01
-Dmect.functional.error.codes=AC02,AC04
```

Produces an immutable `Summary` object with per-category totals and per-code breakdowns.

#### `helpers/PaymentStateMachine.java` *(modified)*
- Added `ACCC` terminal state handling for MECT, MICT, and MSICT payment types
- Added `MECT` to the `PAEX` batch type check

---

### Payload Layer

#### `payload/MectXmlPayloadFactory.java` *(new)*
Stateless factory that builds the complete `pain.001.001.10` XML document from the Gatling session. Produces a Document element containing one PmtInf block with BtchBookg = true, per-creditor CdtTrfTxInf entries, and ING supplementary data (INGSplmtryData with INGInstrId, channel, tenant product, feedback destination).

Session keys consumed: `msgId`, `creDtTm`, `nbOfTxs`, `ctrlSum`, `initgPtynm`, `pmtInfId`, `reqdExctnDt`, `debtorNm`, `dbtrAcctIban`, `channel`, `inginstrId`, `creditors[]`

---

### Action Layer

#### `actions/MectInitiationActions.java` *(new)*
Handles MECT-specific order creation:

1. Calls `MectXmlPayloadFactory.build()` to produce the XML string
2. Writes XML to a JVM temp file (`Files.createTempFile`)
3. URL-encodes the temp file path
4. POSTs to the sidecar endpoint (`?name=<encoded-path>`)
5. Extracts `orders[0].orderId` from the JSON response
6. Saves `ingInstrId` to session and registers with `PaymentFileStore`
7. Cleans up the temp file

> **Sidecar URL**: Resolved from `sidecarHost` session key. Default: `http://localhost:8080`.

#### `actions/MectRecoveryPollingActions.java` *(new)*
Polls the recovery endpoint until terminal state or 5-minute timeout. For each poll, extracts timestamps for all lifecycle statuses (`ACCP`, `ACSP`, `ACSC`, `ACCC`, `PAEX`, `RJCT`).

**Computed timing metrics** (stored in session as `metric_<name>` in milliseconds):

| Metric | Calculation |
|---|---|
| `Time_01_CreateOrder` | `ACCP_ts - CreDtTm` |
| `Time_02_ReleaseOrder` | `ACSP_ts - ACCP_ts` |
| `Time_03_ConfirmOrder` | `ACSC_ts - ACSP_ts` |
| `Time_07_PaymentExecution` | `PAEX_ts - ACSC_ts` |
| `Time_03_RejectOrder` | `RJCT_ts - ACSP_ts` |
| `Total_E2E_MECT` | `ACCC_ts - CreDtTm` |
| `Total_E2E_PAEX_MECT` | `PAEX_ts - CreDtTm` |
| `Total_E2E_RJCT_MECT` | `RJCT_ts - CreDtTm` |

Sets session keys `mectTerminalStatus` and `mectIsRejected` for downstream use.

#### `actions/MectInquiryActions.java` *(new)*
Triggered **only** when `mectIsRejected = true` (PAEX or RJCT).

- POSTs a filtered inquiry to `/v2/omaap/payments/list/transactions`
- Filter body targets the specific `ingInstrId` with RJCT reason codes
- Paginates via `_links.next.href` until no more pages
- Extracts rejection codes at both transaction-level and payment-info-level
- Uses `RejectionCategorizer` to produce a structured summary
- Stores totals in session: `mect_totalTechnical`, `mect_totalFunctional`, `mect_totalRejections`, `mect_rejectionCodes`

---

### Scenario Layer

#### `scenarios/MectPaymentScenario.java` *(new)*
Extends `AbstractPaymentScenario`. Full execution chain:

```
ServiceDiscovery (INITIATION + INQUIRY + RECOVERY)
  → feed commonData
  → feed debtor data
  → PaymentPreparationActions.prepare()            [sets msgId, creDtTm, creditors[]]
  → MectInitiationActions.initiate()               [XML build → sidecar → orderId]
  → MectRecoveryPollingActions.pollUntilTerminal()  [ACCC/PAEX/RJCT or timeout]
  → MectInquiryActions.runIfRejected()             [paginated inquiry on PAEX/RJCT only]
```

Group name: `MECT-BATCH`

---

### Load Model Layer

#### `loadmodel/ScenarioFactory.java` *(modified)*
Added `case MECT:` to route load model entries with `paymentType: MECT` to `MectPaymentScenario`.

---

## How to Configure MECT in a Load Model

Add an entry to your load model YAML (e.g. `regressionSingleBatches.yaml`):

```yaml
loadmodel:
  - paymentType: MECT
    debtor: NL
    creditor: NL
    trx: 10          # number of transactions per batch
    rate: 5m          # one batch every 5 minutes
    duration: 2h
    delaySeconds: 60
```

### Sidecar Host

The sidecar base URL is resolved from the **`sidecarHost`** session key.
Default value: `http://localhost:8080` (set automatically if not present in session).

To override, add `sidecarHost` to `commonData.csv`:

```csv
amount,channel,initgPtynm,commoningtenant,adrLine,cityName,rmtInf,sidecarHost
0.01,Portal,Perf Test,MECT,Amsterdam,Eindhoven,LoadTest,http://my-sidecar:8080
```

### Rejection Error Code Classification

Override default code sets via JVM system properties at test launch:

```bash
mvn gatling:test \
  -Dmect.technical.error.codes=TM01,SM01,NARR \
  -Dmect.functional.error.codes=AC02,AC04,AC06
```

---

## Architecture Comparison

| Concern | LoadRunner Script | Gatling Repo (After) |
|---|---|---|
| SSL / TLS | Manual `SSLContext` + `KeyManagerFactory` | `BaseSimulation.httpProtocol` (shared) |
| XML payload | Inline `StringBuilder` in `action()` | `MectXmlPayloadFactory` (stateless, testable) |
| File I/O | Inline in `action()` | `MectInitiationActions` |
| HTTP calls | `java.net.http.HttpClient` | Gatling DSL `http()` |
| Polling loop | `while` + `Thread.sleep` | Gatling `asLongAs().on()` |
| Timing | Inline `Instant.parse` diffs | `MectRecoveryPollingActions.computeTimingMetrics()` |
| Rejection inquiry | Inline pagination loop | `MectInquiryActions` |
| Rejection categorisation | Inline `if (techErrorSet.contains(code))` | `RejectionCategorizer` |
| Configuration | `lr.eval_string("{param}")` | Gatling session / CSV feeders |
| Reporting | `lr.set_transaction(...)` | Gatling session metrics + SLF4J logging |

---

## Gatling DSL Compliance

This integration follows all existing project constraints:

- Feeders only consumed via `feed()` and `repeat()` — never imperatively
- All HTTP calls use Gatling DSL `http()` builders
- State transitions use `asLongAs()` — no `Thread.sleep`
- Factories are stateless and have no Gatling dependencies
- Scenarios express business use-cases, not technical steps
- `PaymentContext` carries all configuration — no hidden session keys
