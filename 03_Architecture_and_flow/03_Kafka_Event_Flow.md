
# Kafka Event Flow

## 1. Introduction

Apache Kafka is a distributed event streaming platform.

In our Video KYC project, Kafka can help different backend services communicate through events.

For example, when a customer submits a KYC application, one service can publish an event. Other services can receive that event and start their processing tasks.

## 2. Why Kafka Is Used

- Helps services communicate asynchronously.
- Handles large numbers of events.
- Supports multiple consumers.
- Provides message storage and replay capabilities.
- Helps build scalable and reliable processing workflows.

## 3. Important Kafka Components

### Producer

A producer sends messages to a Kafka topic.

Example: Backend sends a KYC submission event.

### Consumer

A consumer reads messages from a Kafka topic.

Example: Document processing service receives a KYC event.

### Topic

A topic is a named location where Kafka stores events.

Example: `kyc-submitted`.

### Broker

A broker is a Kafka server that stores and manages topic data.

### Partition

A partition divides a topic into smaller parts to support parallel processing.

### Offset

An offset is the position of a message inside a partition.

### Consumer Group

A consumer group allows multiple consumers to share the work of reading a topic.

## 4. Proposed Kafka Topics

| Topic                   | Purpose                             |
| ----------------------- | ----------------------------------- |
| kyc-submitted           | New KYC application submitted       |
| kyc-document-processed  | Document OCR processing completed   |
| kyc-face-result         | Face detection completed            |
| kyc-liveness-result     | Liveness analysis completed         |
| kyc-verification-result | Final verification result available |

These topic names are proposed for the project.

## 5. Kafka Event Flow

1. Customer submits a KYC application.
2. Backend stores the application details.
3. Backend publishes a `kyc-submitted` event.
4. Document processing service receives the event.
5. Face detection and liveness services process the media.
6. Each service publishes its result event.
7. Verification service collects the results.
8. Final verification status is stored in the database.
9. Dashboard displays the status.

## 6. Kafka Flow Diagram

```mermaid
flowchart TD
    A[React Frontend] --> B[Python FastAPI Backend]
    B --> C[Store Application and Media]
    C --> D[Kafka Producer]
    D --> E[kyc-submitted Topic]
    E --> F[Document Processing Consumer]
    E --> G[Face and Liveness Consumer]
    F --> H[Processing Result Events]
    G --> H
    H --> I[Verification Service]
    I --> J[Final Verification Event]
    J --> K[PostgreSQL Database]
    K --> L[Admin Dashboard]
```

## 7. Example Kafka Event

```json
{
  "application_id": "KYC1001",
  "event_type": "kyc-submitted",
  "status": "SUBMITTED",
  "video_uri": "secure-storage/video/KYC1001",
  "document_uri": "secure-storage/docs/KYC1001"
}
```

This is an illustrative event. In an actual implementation, use authenticated access to the stored files rather than placing the video or document itself inside the Kafka message.

## 8. Python Kafka Library

We can use the Python library:

`confluent-kafka`

Installation:

```bash
pip install confluent-kafka
```

Official documentation:

https://docs.confluent.io/kafka-clients/python/current/overview.html

## 9. Important Implementation Points

- Use a unique application ID to connect related events.
- Include event IDs and timestamps.
- Handle duplicate events safely.
- Configure retries and error handling.
- Use a dead-letter topic for messages that repeatedly fail.
- Do not send large video or audio files directly through Kafka.
- Store media in secure object storage and send only references in Kafka events.

## 10. Expected Benefits

- Better communication between backend services.
- Independent processing of KYC tasks.
- Easier scaling of individual services.
- Improved handling of asynchronous processing.

## 11. References

- https://kafka.apache.org/documentation/
- https://kafka.apache.org/quickstart
- https://docs.confluent.io/kafka-clients/python/current/overview.html
