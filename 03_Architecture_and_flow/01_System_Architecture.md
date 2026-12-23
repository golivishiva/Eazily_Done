
# SYSTEM ARCHITECTURE

## AI-Powered Video KYC System

### 1. Overview

The proposed system follows a modular architecture where different components perform independent responsibilities.

The frontend communicates with the backend through APIs. The backend coordinates video processing, AI verification, document processing, event communication and database operations.

### 2. Architecture Layers

#### Layer 1: Presentation Layer

Technology: React.js

Responsibilities:

- Customer login.
- Customer registration.
- Camera and microphone access.
- Video and audio recording.
- Identity document upload.
- Verification status display.
- Admin dashboard.

#### Layer 2: Backend Layer

Technology: Python FastAPI

Responsibilities:

- API management.
- Authentication.
- Customer information management.
- File upload handling.
- AI service coordination.
- Kafka integration.
- Database communication.

#### Layer 3: AI Processing Layer

Technologies:

- OpenCV
- YOLO
- Dedicated Liveness Model
- PaddleOCR

Responsibilities:

- Face detection.
- Video frame processing.
- Liveness detection.
- Document text extraction.
- Customer information matching.

#### Layer 4: Media Processing Layer

Technologies:

- FFmpeg
- OpenCV
- GStreamer (optional)

Responsibilities:

- Video processing.
- Audio processing.
- Frame extraction.
- Media format handling.

#### Layer 5: Event Streaming Layer

Technology: Apache Kafka

Responsibilities:

- Publish application events.
- Consume processing events.
- Coordinate asynchronous communication.
- Support independent services.

#### Layer 6: Storage Layer

Technologies:

- PostgreSQL
- Secure Object Storage

Responsibilities:

- Store application information.
- Store verification results.
- Store customer media and documents securely.

#### Layer 7: Analytics Layer

Technology: Snowflake (optional)

Responsibilities:

- Reporting.
- Historical data analysis.
- Verification statistics.
- Business intelligence.

### 3. Architecture Diagram

```mermaid
flowchart TD
    A[Customer] --> B[React Frontend]
    B --> C[FastAPI Backend]

    C --> D[Video and Audio Processing]
    C --> E[Document Processing]

    D --> F[OpenCV and YOLO]
    D --> G[Liveness Model]
    E --> H[PaddleOCR]

    F --> I[Verification Results]
    G --> I
    H --> I

    I --> J[Kafka Producer]
    J --> K[Apache Kafka]
    K --> L[Kafka Consumers]

    L --> M[PostgreSQL]
    C --> N[Secure Object Storage]
    M --> O[Admin Dashboard]
    M --> P[Snowflake Analytics]
```

### 4. Architecture Benefits

- Independent modules.
- Easier maintenance.
- Flexible technology selection.
- Asynchronous communication.
- Better scalability.
- Easier integration and testing.

### 5. Architecture Status

This is the proposed architecture. Final implementation details will be decided after framework evaluation and team discussions.

```

## File 2: `02_Application_Workflow.md`

<CodeBlock language="markdown" editable>
# APPLICATION WORKFLOW
## Customer Video KYC Process

### 1. Customer Login
Customer opens the application and logs in.

### 2. Application Creation
Customer provides personal details and starts a KYC application.

### 3. Media Capture
The browser requests camera and microphone permissions.

Customer video and audio are captured.

### 4. Document Upload
Customer uploads the required identity documents.

### 5. Media Storage
Backend securely stores the uploaded media and documents.

### 6. AI Processing
The backend coordinates the following services:

- Face detection using OpenCV and YOLO.
- Liveness verification using a dedicated model.
- Document text extraction using PaddleOCR.

### 7. Result Generation
Each processing service generates its result.

### 8. Kafka Event Communication
Backend services publish relevant events through Kafka.

### 9. Database Update
Consumers process events and update the application status in PostgreSQL.

### 10. Dashboard
Authorized managers view the application details and verification results.

### Workflow Diagram

```mermaid
flowchart TD
    A[Customer Login] --> B[Create KYC Application]
    B --> C[Capture Video and Audio]
    C --> D[Upload Identity Documents]
    D --> E[Secure Media Storage]
    E --> F[AI Processing]
    F --> G[Face Detection]
    F --> H[Liveness Detection]
    F --> I[OCR Processing]
    G --> J[Verification Results]
    H --> J
    I --> J
    J --> K[Kafka Event]
    K --> L[Backend Consumer]
    L --> M[PostgreSQL]
    M --> N[Manager Dashboard]
```

### Expected Outcome

A structured KYC verification summary with processing results and final application status.

```

## File 3: `03_Kafka_Event_Flow.md`

<badge color="success">Your important architecture file</badge>

<CodeBlock language="markdown" editable>
# KAFKA EVENT FLOW
## Apache Kafka in Video KYC

### 1. Purpose

Apache Kafka is proposed as the event streaming platform for communication between independent backend services.

It allows services to exchange events without requiring direct synchronous communication for every operation.

### 2. Main Kafka Components

Producer:
Publishes messages to Kafka topics.

Consumer:
Reads messages from Kafka topics.

Topic:
A named category where events are stored.

Broker:
A Kafka server that stores and serves events.

Partition:
A subdivision of a Kafka topic that supports parallel processing.

Offset:
A position number that identifies a message within a partition.

Consumer Group:
A group of consumers that work together to process topic partitions.

### 3. Proposed Kafka Events

| Topic | Event |
|---|---|
| kyc-submitted | Application submitted |
| kyc-document-processed | Document processing completed |
| kyc-face-result | Face analysis completed |
| kyc-liveness-result | Liveness result generated |
| kyc-verification-result | Verification result generated |

### 4. Example Event

```json
{
  "event_id": "EVT1001",
  "application_id": "KYC1001",
  "event_type": "liveness_completed",
  "status": "passed",
  "timestamp": "2026-12-23T10:00:00Z"
}
```

### 5. Event Processing

1. FastAPI receives the customer application.
2. Backend publishes an application event.
3. Kafka Producer sends the event.
4. Kafka stores it in the configured topic.
5. Consumer reads the event.
6. Appropriate service processes it.
7. Processing result is published.
8. Another consumer updates PostgreSQL.

### 6. Important Design Considerations

- Use unique event IDs.
- Avoid sending large video files through Kafka.
- Store media in object storage.
- Send media references and application IDs in events.
- Handle duplicate events safely.
- Configure retries and error handling.
- Monitor consumer lag.
- Define suitable partition keys.
- Protect sensitive information.

### 7. Expected Benefits

- Asynchronous communication.
- Independent service processing.
- Better scalability.
- Event history and replay capabilities.
- Improved service decoupling.

```

## File 4: `04_Data_Flow_and_Integration.md`

<CodeBlock language="markdown" editable>
# DATA FLOW AND SERVICE INTEGRATION

## 1. Introduction

This document explains how information moves between the frontend, backend, AI services, Kafka, database and analytics components.

## 2. Data Flow

### Customer Data
React Frontend → FastAPI → PostgreSQL

### Video and Audio
React Frontend → FastAPI → Secure Object Storage → AI Processing

### Identity Documents
React Frontend → FastAPI → Secure Object Storage → PaddleOCR

### AI Results
AI Services → FastAPI → Kafka Producer → Kafka Topic

### Verification Events
Kafka Topic → Kafka Consumer → PostgreSQL

### Analytics
PostgreSQL or approved event pipeline → Snowflake

### Dashboard
PostgreSQL → FastAPI → React Dashboard

## 3. Service Integration

| Source | Destination | Communication |
|---|---|---|
| React | FastAPI | REST API |
| FastAPI | PostgreSQL | Database connection |
| FastAPI | Object Storage | Storage API |
| FastAPI | AI Services | Internal API |
| FastAPI | Kafka | Python Kafka Client |
| Kafka | Consumers | Event streaming |
| Backend | Snowflake | Analytics data pipeline |
| FastAPI | Dashboard | REST API |

## 4. Error Handling

- Handle failed file uploads.
- Handle AI processing failures.
- Retry temporary Kafka failures.
- Prevent duplicate event processing.
- Record errors in application logs.
- Maintain application status accurately.

## 5. Integration Testing

The following tests should be performed:

1. Frontend and backend API connectivity.
2. Camera and microphone access.
3. Video upload and storage.
4. Document upload.
5. Face detection processing.
6. Liveness model response.
7. OCR extraction.
8. Kafka Producer functionality.
9. Kafka Consumer functionality.
10. Database updates.
11. Dashboard result display.

## 6. Conclusion

The proposed data flow connects all application modules through APIs, AI processing services, Kafka events, databases and storage systems.

This architecture provides a foundation for integrating and testing the complete Video KYC application.
```

---

## Your Folder 3 should look like this

<box border radius="lg" padding={3} gap={3}>
  <row align="center" gap={2}>
    <icon name="folder-open" color="#D69E36" size="xl"/>
    **03_Architecture_and_Flow**
  </row>
  {#each [{name:"01_System_Architecture.md",desc:"Overall system architecture"},{name:"02_Application_Workflow.md",desc:"Complete customer journey"},{name:"03_Kafka_Event_Flow.md",desc:"Kafka communication architecture"},{name:"04_Data_Flow_and_Integration.md",desc:"How modules exchange information"}] as f}
    <row align="center" gap={2}>
      <icon name="file-text" color="#3B82F6"/>
      <box flex="1" gap={0}>
        **{f.name}**
        <caption>{f.desc}</caption>
      </box>
      <badge color="success">Ready</badge>
    </row>
  {/each}
</box>

**Presentation order:** First show System Architecture, then Application Workflow, then Kafka Event Flow. This will help your team understand the entire application before you explain your Kafka module.

After saving these four files, Folder 3 is complete. Next is **Folder 4 – Open Source Research**, where we'll compare the actual frameworks, their official websites, advantages, disadvantages, licenses and which ones we should recommend.
