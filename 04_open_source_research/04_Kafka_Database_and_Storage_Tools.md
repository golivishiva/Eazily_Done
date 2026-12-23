
# Kafka, Database and Storage Tools Research

## 1. Introduction

The Video KYC System needs a way to communicate between services, store application information, and securely store large media files.

This document compares the proposed tools for these responsibilities.

## 2. Apache Kafka

**Purpose:** Event streaming and communication between backend services.

**Where we use it:**

- Notify services when a KYC application is submitted.
- Communicate document processing results.
- Communicate face detection results.
- Communicate liveness results.
- Notify the verification service.

**Advantages:**

- Supports asynchronous communication.
- Supports multiple consumers.
- Stores events in topics.
- Supports scalable event processing.

**Disadvantages:**

- Requires setup and configuration.
- Monitoring and maintenance are needed.
- Can be unnecessary for a very small application with simple workflows.

**License:** Apache 2.0.

**Recommendation:** Recommended if the project needs independent processing services and event-based communication.

Official links:

- https://kafka.apache.org/
- https://kafka.apache.org/documentation/

## 3. Python Kafka Client

### confluent-kafka

**Purpose:** Connect Python applications to Kafka.

**Where we use it:**

- Publish events from FastAPI.
- Consume events in Python processing services.

**Advantages:**

- Python integration.
- High-performance client based on librdkafka.
- Supports producer and consumer operations.

**Disadvantages:**

- Requires a running Kafka cluster or broker.
- Requires understanding of producer, consumer, topics, and offsets.

**License:** Apache 2.0 for the Python client source distribution.

Installation:

```bash
pip install confluent-kafka
```

Documentation:
https://docs.confluent.io/kafka-clients/python/current/overview.html

Repository:
https://github.com/confluentinc/confluent-kafka-python

## 4. PostgreSQL

**Purpose:** Store structured application information.

**Where we use it:**

- Customer application details.
- KYC application ID.
- OCR results.
- Face and liveness processing results.
- Verification status.
- Timestamps and audit-related metadata.

**Advantages:**

- Reliable relational database.
- Supports SQL.
- Supports relationships between tables.
- Provides transactions and indexing.

**Disadvantages:**

- Requires database administration.
- Large media files should not normally be stored directly in database tables.

**License:** PostgreSQL License.

**Recommendation:** Recommended for structured KYC application data.

Official link:
https://www.postgresql.org/

License:
https://www.postgresql.org/about/licence/

## 5. Object Storage

**Purpose:** Store large files separately from the database.

**Where we use it:**

- Customer videos.
- Audio recordings.
- Identity document images.
- Other uploaded media.

**Why object storage?**

Video and audio files can be large. Keeping them in object storage helps avoid putting large binary files into Kafka messages or ordinary application database records.

**Examples:**

- S3-compatible object storage.
- Cloud object storage services.
- A secured storage server for a development environment.

**Important requirements:**

- Private access by default.
- Encryption.
- Access permissions.
- Retention and deletion policies.
- Secure file references.

## 6. Snowflake – Optional Analytics

**Purpose:** Data warehousing and analytics.

**Possible use:**

- Reporting.
- Aggregated application statistics.
- Operational analytics.

**Important:** Snowflake is a proprietary managed data platform, not an open-source database.

**Recommendation:** Not required for the first version. Consider it only if the project needs a separate analytics platform.

Official link:
https://www.snowflake.com/

## 7. Comparison

| Tool            | Purpose                    | Recommendation                             |
| --------------- | -------------------------- | ------------------------------------------ |
| Apache Kafka    | Event communication        | Recommended if using event-driven services |
| confluent-kafka | Python Kafka client        | Recommended for Python                     |
| PostgreSQL      | Structured data            | Recommended                                |
| Object Storage  | Video, audio and documents | Recommended                                |
| Snowflake       | Analytics                  | Optional, not open source                  |

## 8. Important Architecture Rule

Do not send complete video, audio, or identity document files inside Kafka messages.

Instead:

1. Upload the file to secure object storage.
2. Save the file reference.
3. Publish a Kafka event containing the application ID and required file reference.
4. Allow an authorized consumer service to retrieve the file.

Example event:

```json
{
  "application_id": "KYC1001",
  "event_type": "kyc-submitted",
  "video_uri": "secure-storage/video/KYC1001"
}
```

The example URI is illustrative, not a real storage address.

## 9. Final Recommendation

For the initial project:

- Apache Kafka for event communication.
- confluent-kafka for Python integration.
- PostgreSQL for structured information.
- Secure object storage for large media files.
- Snowflake only if analytics requirements justify it.
