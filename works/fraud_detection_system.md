# Catching Fraud as It Happens: A Simulated Fraud Injection, Detection and Alerting Pipeline

*An event-driven data engineering project that simulates payment transactions, injects fraud scenarios, captures database changes with CDC, processes them in AWS, and alerts stakeholders by email.*

[**Source code on GitHub**](https://github.com/MohanDhakal/Fraud-Detection-Pipeline.git)

---

## Table of Contents

1. [Introduction](#introduction)
2. [What the System Demonstrates](#what-the-system-demonstrates)
3. [Architecture at a Glance](#architecture-at-a-glance)
4. [Understanding the Fraud Scenarios](#understanding-the-fraud-scenarios)
5. [Configuring the Simulation](#configuring-the-simulation)
6. [Part One: The Transaction Side (Local Environment)](#part-one-the-transaction-side-local-environment)
7. [Part Two: The Cloud Side (AWS)](#part-two-the-cloud-side-aws)
8. [Understanding the Data](#understanding-the-data)
9. [Processing Windows and Scheduling](#processing-windows-and-scheduling)
10. [Email Alerts](#email-alerts)
11. [Running It Well: Operational Considerations](#running-it-well-operational-considerations)
12. [Limitations and Future Enhancements](#limitations-and-future-enhancements)
13. [Conclusion](#conclusion)

---

## Introduction

When a customer's account is compromised, every minute counts. The sooner suspicious activity reaches a monitoring system, the sooner someone can investigate and resolve it, ideally before the customer ever notices and reports it.

This project explores that idea end to end. It simulates the transaction lifecycle of a payment service provider (PSP), bank, or other fintech organization, then builds a pipeline that detects suspicious activity and notifies the right people.

The setup works like this:

- A **local Docker-based environment** plays the role of the organization's transaction-processing system. Each instance is named randomly, such as `DC1`, `DC2` or `PSP1`, `PSP2`.
- **Simulated customers** continuously generate transactions, which are stored in a PostgreSQL database.
- **Debezium** captures every change in PostgreSQL and streams it through Kafka Connect to a CDC consumer.
- The consumer ships the change events to **Amazon S3**, which represents a centralized cloud environment run by a monitoring or governing body.
- In AWS, the raw events are transformed into an analytics-friendly format, **Amazon Athena** queries them for potentially fraudulent transactions, and **AWS Lambda** evaluates the results and sends alerts through **Amazon SES**.

> **Project scope:** This is a simulation with rule-based detection. It demonstrates the data engineering, CDC, cloud processing, and alerting workflow. It is **not** a production-grade fraud decision engine.

---

## What the System Demonstrates

The pipeline showcases the following capabilities:

- Generating a continuous stream of simulated customer transactions.
- Injecting configurable fraud scenarios into otherwise normal traffic.
- Publishing transaction events through Apache Kafka using Avro serialization.
- Persisting transactions in PostgreSQL.
- Capturing database changes from PostgreSQL Write-Ahead Logs (WAL) using Debezium and Kafka Connect.
- Transferring CDC events to Amazon S3 as raw JSON.
- Transforming raw CDC records into compressed Parquet files with an AWS Glue job.
- Querying time-bounded transaction data with Amazon Athena.
- Tracking processing-window state in Amazon DynamoDB.
- Triggering scheduled processing and sending email alerts with Amazon EventBridge and Amazon SES.

---

## Architecture at a Glance

The system has two halves, separated deliberately:

| Side | Where it runs | Responsibility |
|---|---|---|
| **Transaction side** | Local Docker environment (one per PSP/DC) | Generate, publish, store, and capture transactions |
| **Monitoring side** | AWS (centralized) | Store, transform, analyze, and alert |

This separation mirrors a realistic arrangement in which many independent fintech entities feed data to a single monitoring body.

<figure>
  <img src="./fraud_injection_and_detection.png" alt="Transaction flow diagram">
  <figcaption>Fig. 1: Transaction flow, from generation to CDC.</figcaption>
</figure>


---
<figure>
  <img src="./cloud_flow.png" alt="Cloud data flow diagram">
  <figcaption>Fig. 2: Data flow in the cloud from multiple PSPs/DCs (each a standalone fintech entity).</figcaption>
</figure>

## Understanding the Fraud Scenarios

The simulation groups suspicious activity into three categories. Each category can contain multiple weighted scenarios, and a scenario can combine several indicators.

### Account Takeover

A third party uses an account as though they were its legitimate owner. Possible indicators:

- The transaction originates from a location significantly different from the customer's usual one.
- The transaction uses an unusual IP address.
- The transaction comes from a device other than the customer's registered device.
- Transactions approach configured limits, letting the attacker reach a target amount quickly.

### Velocity Attack

Unusually frequent activity over a short period:

- Multiple transactions are generated in quick succession.
- The number of transactions exceeds the customer's usual activity pattern.

### SIM Swap

Suspicious activity following a change or misuse of the customer's SIM identity. In this simulation, the indicators are:

- Transactions originating from a device different from the customer's usual device.
- Amounts that exceed, or sit close to, the configured minimum or maximum limits.

> **A note on interpretation:** These are simulation rules, not definitive proof of fraud. A real deployment would evaluate indicators alongside customer history, device intelligence, authentication signals, and operational review.

---

## Configuring the Simulation

Three settings control how the simulation behaves.

### Transaction throughput

Throughput sets how fast transactions are generated on behalf of a PSP. A value of `0.1` means roughly one transaction every ten seconds.

### Fraud injection probability

This is the probability that a generated transaction is selected for fraud injection.

- **Range:** `0.0` to `1.0`
- **Example:** `0.01` means a 1% injection probability.

### Scenario weights

Each fraud category can hold several scenarios with relative weights. A higher-weighted scenario is more likely to be selected than a lower-weighted one, subject to the generator's selection logic.

---

## Part One: The Transaction Side (Local Environment)

Every transaction passes through four stages before it leaves the PSP environment.

### Stage 1: Generate transactions

`TransactionBuilder` reads the generator configuration (for example, `producer.yaml`) and picks a customer from the simulated customer pool. It then uses the relevant service builder to create a transaction for a payment service.

Transactions are modeled with an Avro-compatible schema. A simplified Python-style example:

```python
class Transaction(AvroModel):
    id: str
    customer: Customer
    amount: Decimal
    timestamp: datetime
    location: LocationLatLong
    ip_address: str
    service_obj: Services
    currency: str
    device_id: str
    is_fraud: bool = False
    fraud_type: str | None = None
```

The exact Avro model and field constraints should stay aligned with the schema used by both the producer and the consumer.

### Stage 2: Publish to Kafka

`TransactionProducer` serializes each generated transaction using the Avro schema and publishes it to the Kafka topic:

```text
transactions
```

This topic is the stream consumed by the database writer.

### Stage 3: Persist in PostgreSQL

A Kafka consumer subscribes to the `transactions` topic and writes each record to the PostgreSQL `transactions` table. This gives the simulated PSP a durable transaction store.

### Stage 4: Capture changes with Debezium

PostgreSQL records every database change in its Write-Ahead Log (WAL). Debezium reads the WAL through the PostgreSQL connector and publishes change events to Kafka through Kafka Connect. These events are then available to any downstream consumer.

The CDC topic used by Kafka Connect is:

```text
public.transaction
```

---

## Part Two: The Cloud Side (AWS)

The cloud workflow turns raw CDC events into queryable data, then uses scheduled processing to detect and report suspicious activity.

### Stage 1: Land and transform the raw data

The CDC consumer stores raw JSON events in an S3 bucket, organized by PSP and year-month so records can be managed and queried by source and time period.

```text
s3://<bucket-name>/transactions/
└── <psp>/
    └── <year_month>/
        └── <cdc-event-files>.json
```

An **AWS Glue ETL job** reads the raw records, extracts the required fields from the Debezium event structure, converts encoded or typed values into usable ones, and writes the result as Parquet files to a separate S3 prefix. Typical transformations include:

- Decoding the transaction amount into its numeric decimal value.
- Converting the transaction timestamp from its source representation into a proper timestamp.
- Extracting fields from the Debezium `after` object.
- Retaining the CDC operation and any other fields needed for filtering and analysis.
- Writing compressed, columnar Parquet output for efficient analytics.

```text
s3://<bucket-name>/transactions-transformed/
└── psp=<psp>/
    └── year_month=<YYYY-MM>/
        └── <parquet-files>.parquet
```

The output prefix and partition-column names must match the Glue job and the Athena table definitions.

**Amazon EventBridge Scheduler** invokes the transformation workflow on a schedule. In the described setup, the Glue job runs around the first minute of each hour.

### Stage 2: Query with Athena

Amazon Athena queries the transformed Parquet data in S3. A database and external table point at the transformed data, partitioned by PSP and year-month so queries scan less data.

The current detection use case retrieves transactions for a defined processing window, though Athena could also support further analytics such as customer spending patterns, given suitable data models.

A conceptual query:

```sql
SELECT
    transaction_id,
    customer_id,
    amount,
    currency,
    transaction_timestamp,
    location_name,
    ip_address,
    device_id,
    service_name,
    is_fraud,
    fraud_type
FROM transaction_analytics.transformed_transactions
WHERE transaction_timestamp >= TIMESTAMP '<window-start>'
  AND transaction_timestamp <  TIMESTAMP '<window-end>';
```

This query is illustrative. Replace the database, table, and column names with those defined in your deployed Glue/Athena catalog. If a PSP filter is supplied, the query can also filter on the PSP partition.

### Stage 3: Process results with Lambda

AWS Lambda runs the fraud-processing workflow:

1. Receives the processing-window parameters.
2. Queries Athena for transactions in that time range.
3. Evaluates the returned records against the pipeline's detection criteria.
4. Uses DynamoDB to track the processing state of the window.
5. Sends an alert through Amazon SES when suspicious transactions are found.

Tracking window state matters for handling retries and avoiding duplicate or overlapping work. The exact state transitions and conditional-write logic should match the deployed Lambda code.

### Stage 4: Schedule and notify

EventBridge Scheduler coordinates the whole workflow. It invokes the Glue transformation job and the Lambda fraud-processing function for the relevant window, and Lambda sends email notifications through SES when the configured detection conditions are met.

Recipient addresses must be configured and verified as required by the SES account and its operating mode.

---

## Understanding the Data

### An example Debezium CDC event

A Debezium event typically contains the previous and current row values, source metadata, the operation type, and timestamps. The following shortened, illustrative example is based on the project description:

```json
{
  "before": null,
  "after": {
    "id": "b20a6a6d-292f-4648-92e5-b4f9f24d187b",
    "customer_id": "602de09e-3988-4482-a7b0-4e34a1b1c5f9",
    "amount": "AS6U",
    "timestamp": 1785769889606000,
    "location_name": "Biratnagar (Morang)",
    "ip_address": "72.177.72.170",
    "currency": "NPR",
    "device_id": "8a5b7e54-4a8a-4de3-8f23-04112b078f7c",
    "is_fraud": null,
    "fraud_type": null,
    "service_name": "wallet_load",
    "msisdn": "9826017082",
    "email": "customer@example.com"
  },
  "source": {
    "connector": "postgresql",
    "db": "fraud_detection",
    "schema": "public",
    "table": "transaction"
  },
  "op": "c",
  "ts_ms": 1795965300570
}
```

Actual values and fields depend on the connector configuration and source schema.

### CDC operation types

| Code | Meaning |
|---|---|
| `c` | Create / insert |
| `u` | Update |
| `d` | Delete |
| `r` | Read event, commonly associated with snapshots |

The pipeline should decide explicitly which operations matter for its analytics. For instance, a transaction analytics query might include inserts and updates while excluding deletes.

### Why Parquet?

Raw JSON is valuable for retaining source events, but Parquet suits analytical queries better. As a columnar format, it reduces the data read when a query selects only some columns, and it supports compression.

Keeping raw and transformed data under separate prefixes also preserves the original CDC records for reprocessing and troubleshooting.

---

## Processing Windows and Scheduling

### Time windows

Fraud detection runs over bounded time windows. For example, an hourly schedule can process the transactions of the previous completed hour. A window is identified by its start and end timestamps:

```text
window_start <= transaction_timestamp < window_end
```

An **inclusive start and exclusive end** ensures adjacent windows never select the same boundary transaction.

### The scheduler payload

EventBridge Scheduler passes the processing parameters the Lambda function expects. An illustrative payload:

```json
{
  "psp": "psp1",
  "start_ms": 1795964400000,
  "end_ms": 1795968000000
}
```

Use the actual PSP name and time boundaries of the target window. If the PSP is optional in your implementation, omit it or pass whatever value the Lambda handler expects.

---

## Email Alerts

When the processing function finds suspicious transactions, it sends an email through Amazon SES to the configured stakeholders. An alert can include:

- The PSP or source entity.
- The processing-window start and end.
- The number of suspicious transactions.
- Transaction identifiers.
- Relevant fraud indicators and transaction details.
- A reference to the investigation or reporting process, if available.

---

## Running It Well: Operational Considerations

### Data and processing practices

1. **Keep raw data.** Retain raw CDC events separately from transformed data so transformations can be rerun.
2. **Use consistent timestamps.** Confirm the source timestamp unit and timezone before converting. Never mix seconds, milliseconds, microseconds, and nanoseconds.
3. **Align partitions and catalog metadata.** S3 folder names, Glue output, Athena partition definitions, and query filters must share one partition scheme.
4. **Make ETL rerunnable.** A retry should not create conflicting or duplicate output for the same input range. Use a deliberate overwrite, deduplication, or commit strategy.
5. **Control processing windows.** Use consistent start-inclusive/end-exclusive boundaries, and persist state with conditional writes where concurrency is possible.
6. **Handle Kafka offsets carefully.** Commit offsets only according to the consumer's durability and retry strategy, so failed uploads are not silently lost.

### Security, monitoring, and cost

7. **Secure AWS access.** Use least-privilege IAM roles or profiles for S3, Glue, Athena, DynamoDB, Lambda, EventBridge, and SES.
8. **Protect customer data.** Use synthetic data for simulation, avoid logging secrets or unnecessary personal data, and apply suitable encryption and access controls.
9. **Monitor failures.** Track Kafka consumer lag, CDC connector health, S3 upload errors, Glue job failures, Athena query failures, Lambda errors, and SES delivery outcomes.
10. **Control costs.** Review S3 storage, Glue runtime, Athena scanned bytes, Lambda invocations, and CloudWatch log retention.

### Implementation checklist

Before relying on the pipeline, verify that:

- [ ] The PostgreSQL table name and Debezium topic name match the connector configuration.
- [ ] The amount-decoding logic matches the serialization format used in the CDC records.
- [ ] Timestamp conversion is correct for the PostgreSQL source type and Debezium's event representation.
- [ ] Athena queries filter on the intended **transaction** timestamp, not an unrelated CDC event timestamp.
- [ ] The scheduler passes the exact parameter names the Lambda handler expects.
- [ ] The Glue job completes successfully before Lambda queries the corresponding transformed data.
- [ ] The SES sender identity and recipient permissions are configured for the account's SES environment.

---

## Limitations and Future Enhancements

This is a simulated, rule-based pipeline. The following are potential extensions, not claims about what is currently implemented:

- Richer customer baselines for transaction frequency, location, device, and spending behavior.
- Configurable detection thresholds and rule versioning.
- A dedicated investigation dashboard and alert history.
- Dead-letter handling and replay tooling for failed Kafka or cloud processing.
- Better notification idempotency and delivery tracking.
- Automated data-quality checks between raw and transformed layers.
- Monitoring dashboards and operational alarms.
- Machine-learning models evaluated alongside the rule-based approach.
- Authentication, authorization, encryption, and production-grade secrets management before any use of real customer data.

---

## Conclusion

The Fraud Detection and Alerting System demonstrates an end-to-end data pipeline for simulated fintech transactions. It combines transaction generation, configurable fraud injection, Kafka event streaming, PostgreSQL persistence, Debezium CDC, S3 storage, Glue transformation, Athena analytics, Lambda processing, DynamoDB state management, and SES email notifications.

By separating the transaction-producing environment from the centralized analytics and alerting environment, it shows how CDC and cloud-native data services can work together to make transaction data available for scheduled fraud analysis and timely stakeholder notification.

Although the implementation is a simulation built on predefined fraud scenarios, it offers a foundation for experimenting with scalable ingestion, reliable processing, and near-real-time fraud monitoring patterns.

---

## Repository

The source code and implementation live here: **[GitHub: Fraud Detection Pipeline](https://github.com/MohanDhakal/Fraud-Detection-Pipeline.git)**

For setup instructions, environment variables, deployment configuration, and the latest implementation details, refer to the repository's source files and configuration.