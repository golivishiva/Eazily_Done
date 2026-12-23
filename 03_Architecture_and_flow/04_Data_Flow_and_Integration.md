
# Data Flow and Integration

## 1. Introduction

This document explains how data moves between different components of the AI-Powered Video KYC System and how those components communicate with each other.

## 2. Main Data Types

The application handles the following types of data:

| Data Type         | Description                            | Storage               |
| ----------------- | -------------------------------------- | --------------------- |
| Customer Details  | Name and basic application information | PostgreSQL            |
| Video             | Customer verification recording        | Secure Object Storage |
| Audio             | Audio captured during verification     | Secure Object Storage |
| Identity Document | Uploaded identity document             | Secure Object Storage |
| OCR Result        | Text extracted from documents          | PostgreSQL            |
| Face Result       | Face detection output                  | PostgreSQL            |
| Liveness Result   | Liveness analysis output               | PostgreSQL            |
| Final Status      | Overall KYC verification status        | PostgreSQL            |

## 3. Data Flow

### Step 1: Frontend

- React collects customer details.
- Browser APIs capture video and audio.
- Customer uploads the required document.

### Step 2: Backend

- FastAPI receives the application data.
- Backend validates incoming requests.
- Backend generates or verifies the application ID.
- Media files are uploaded to secure object storage.

### Step 3: AI Processing

- OpenCV processes video frames.
- Face detection identifies faces.
- A dedicated liveness model checks for possible spoofing.
- PaddleOCR extracts text from identity documents.

### Step 4: Kafka Communication

- Backend publishes processing events.
- Kafka distributes events to the required services.
- Processing services publish their results.

### Step 5: Database

- PostgreSQL stores application details and processing results.
- Media file references are stored with the related application.
- Verification status is updated.

### Step 6: Dashboard

- Authorized users access the dashboard.
- Dashboard retrieves application information from the backend.
- Staff can view results and manually review uncertain applications.

## 4. Data Flow Diagram

```mermaid
flowchart TD
    A[Customer] --> B[React Frontend]
    B --> C[FastAPI Backend]
    C --> D[PostgreSQL]
    C --> E[Secure Object Storage]
    C --> F[Kafka]
    F --> G[Face Detection Service]
    F --> H[Liveness Detection Service]
    F --> I[OCR Service]
    G --> J[Processing Results]
    H --> J
    I --> J
    J --> K[Verification Service]
    K --> D
    D --> L[Admin Dashboard]
```

## 5. Integration Between Technologies

| Component           | Technology                    | Integration                                |
| ------------------- | ----------------------------- | ------------------------------------------ |
| Frontend            | React                         | Communicates with backend through APIs     |
| Backend             | Python FastAPI                | Handles requests and coordinates services  |
| Video Capture       | Browser Media APIs            | Captures video and audio                   |
| Face Detection      | OpenCV / YOLO                 | Processes video frames                     |
| Liveness            | Dedicated anti-spoofing model | Analyzes face presentation attacks         |
| OCR                 | PaddleOCR                     | Extracts document text                     |
| Event Communication | Apache Kafka                  | Transfers processing events                |
| Database            | PostgreSQL                    | Stores application information and results |
| File Storage        | Secure Object Storage         | Stores video, audio, and documents         |

## 6. Important Integration Considerations

### API Communication

- Use REST APIs between React and FastAPI.
- Validate all incoming data.
- Use appropriate HTTP status codes.

### Kafka Communication

- Use Kafka for processing events.
- Keep messages small.
- Use application IDs to connect related events.

### Database Integration

- Maintain relationships between applications and processing results.
- Store timestamps and verification status.
- Avoid storing unnecessary sensitive information.

### File Storage

- Store large media files outside Kafka.
- Use controlled access to media.
- Keep file references in the database.

## 7. Security and Privacy

- Use HTTPS for communication.
- Apply authentication and role-based access control.
- Encrypt sensitive data in transit and at rest.
- Obtain customer consent before recording.
- Define data retention and deletion policies.
- Maintain audit logs for sensitive access.
- Follow applicable financial-sector and privacy requirements.

## 8. Future Improvements

- Add monitoring for backend services.
- Add retry mechanisms for failed processing.
- Introduce automated testing.
- Improve model accuracy through evaluation.
- Add analytics if the project requires it.

## 9. Conclusion

The proposed data flow connects the frontend, backend, AI services, Kafka, database, and secure file storage.

Each component has a separate responsibility. This modular design can make the Video KYC System easier to maintain, test, and scale.

The architecture and technology choices are proposed and should be finalized with the project team.
