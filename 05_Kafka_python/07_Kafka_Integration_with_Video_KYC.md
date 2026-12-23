
# Kafka Integration with Video KYC System

## 1. Introduction

This document explains how Apache Kafka can be integrated into our AI-Powered Video KYC System using Python.

Kafka will help different backend services exchange processing events.

## 2. Why Kafka Is Useful in Video KYC

Our application contains different processing modules:

- Customer application service.
- Document OCR service.
- Face detection service.
- Liveness detection service.
- Verification service.

These services need to communicate with each other.

Kafka can distribute events between these services.

## 3. Proposed Kafka Topics

| Topic                   | Purpose                       |
| ----------------------- | ----------------------------- |
| kyc-submitted           | Customer submits application  |
| kyc-document-processed  | OCR processing completed      |
| kyc-face-result         | Face detection completed      |
| kyc-liveness-result     | Liveness processing completed |
| kyc-verification-result | Final verification completed  |

These are proposed names. The team can modify them based on the final design.

## 4. Complete Event Flow

### Step 1: Customer Submits KYC

The customer submits information through the React frontend.

FastAPI receives the request.

### Step 2: Backend Stores Data

The backend:

- Stores application details in PostgreSQL.
- Uploads video, audio, and documents to secure object storage.
- Generates an application ID.

### Step 3: Producer Sends an Event

FastAPI acts as a Kafka producer.

It sends an event to:

`kyc-submitted`

Example:

```json
{
  "event_id": "EVT1001",
  "application_id": "KYC1001",
  "event_type": "kyc-submitted",
  "status": "SUBMITTED"
}
```

### Step 4: Processing Services Consume Events

The required services receive the event.

Examples:

- Document service processes the identity document.
- Face service analyzes video frames.
- Liveness service evaluates possible spoofing.

A service can publish its result to the appropriate topic.

### Step 5: Verification Service

The verification service collects the required results.

It applies the project's verification rules.

Possible results:

- Verified.
- Rejected.
- Manual Review.

### Step 6: Final Event

The verification service sends an event to:

`kyc-verification-result`

Example:

```json
{
  "event_id": "EVT1005",
  "application_id": "KYC1001",
  "event_type": "kyc-verification-result",
  "status": "MANUAL_REVIEW"
}
```

### Step 7: Dashboard

The backend stores the final status.

The admin dashboard displays the application result.

## 5. Integration Architecture

```mermaid
flowchart TD
    A[React Frontend] --> B[FastAPI Backend]
    B --> C[PostgreSQL]
    B --> D[Secure Object Storage]
    B --> E[Kafka Producer]
    E --> F[kyc-submitted Topic]
    F --> G[Document Consumer]
    F --> H[Face and Liveness Consumers]
    G --> I[Document Result Topic]
    H --> J[Face and Liveness Result Topics]
    I --> K[Verification Service]
    J --> K
    K --> L[Verification Result Topic]
    L --> M[Backend]
    M --> C
    M --> N[Admin Dashboard]
```

## 6. Important Event Design

Every event should contain useful information.

Recommended fields:

| Field          | Purpose                                |
| -------------- | -------------------------------------- |
| event_id       | Unique event identifier                |
| application_id | Connects events to one KYC application |
| event_type     | Identifies the event                   |
| timestamp      | Records when the event happened        |
| status         | Indicates the processing status        |
| correlation_id | Connects related processing operations |

Example:

```json
{
  "event_id": "EVT2001",
  "application_id": "KYC1001",
  "event_type": "kyc-document-processed",
  "timestamp": "2026-12-23T10:00:00Z",
  "status": "COMPLETED",
  "correlation_id": "CORR1001"
}
```

## 7. Important Integration Rules

### Keep Kafka Messages Small

Do not send full video, audio, or identity document files through Kafka.

Store large files in secure object storage.

Send only the required file reference and metadata in Kafka events.

### Use Unique Event IDs

Each event should have a unique identifier to help identify duplicates.

### Handle Duplicate Events

Consumers should be designed to avoid performing the same operation twice when an event is delivered again.

### Handle Failed Processing

Use retries and a dead-letter topic for messages that cannot be processed successfully.

### Protect Customer Information

Avoid including unnecessary personal or sensitive information in Kafka messages.

Use secure authentication and authorization for Kafka access.

## 8. Important Technical Consideration

Kafka provides message delivery and event storage capabilities. It does not automatically guarantee that an entire multi-service KYC workflow completes exactly once.

Our application must handle:

- Duplicate events.
- Failed processing.
- Service restarts.
- Retry logic.
- Processing status tracking.

## 9. Expected Benefits

- Independent service processing.
- Better communication between modules.
- Easier scaling.
- Event-based workflow.
- Improved handling of processing failures.

## 10. Conclusion

Kafka can act as the communication layer between different services in our Video KYC System.

FastAPI can publish events, Python consumers can process them, and PostgreSQL can maintain the application status.

This is a proposed integration design and should be confirmed with the project team.
