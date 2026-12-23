
# AI-Powered Video KYC System

## Project Presentation

### Slide 1: Project Introduction

**Project Name:** AI-Powered Video KYC System

**Domain:** Artificial Intelligence, Computer Vision and Financial Technology

**Objective:** To build a secure and intelligent system that verifies customer identity using video, audio, identity documents and AI-based processing.

### Slide 2: What is Video KYC?

KYC means Know Your Customer.

Video KYC is a digital process used to verify a customer's identity through video and identity documents.

Instead of visiting a branch physically, customers can complete identity verification online.

Main activities:

- Customer login
- Customer information collection
- Live video capture
- Identity document upload
- Face detection and liveness checking
- Document text extraction
- Verification result

### Slide 3: Problem Statement

Traditional identity verification may require customers to visit a physical branch and submit documents manually.

This process can take time and require manual effort.

Our proposed system aims to:

- Reduce manual verification work.
- Make customer verification easier.
- Detect suspicious or fake video submissions.
- Extract information from identity documents.
- Provide a structured verification workflow.

### Slide 4: Proposed Solution

We propose an AI-powered web application that:

1. Allows customers to log in.
2. Collects customer information.
3. Captures video and audio through the browser.
4. Accepts identity document uploads.
5. Performs face detection.
6. Performs liveness detection.
7. Extracts document information using OCR.
8. Processes verification results.
9. Stores the results securely.

### Slide 5: Technology Stack

| Component                  | Proposed Technology           |
| -------------------------- | ----------------------------- |
| Frontend                   | React.js                      |
| Backend                    | Python FastAPI                |
| Video and Image Processing | OpenCV                        |
| Face Detection             | YOLO / suitable face detector |
| Liveness Detection         | Dedicated anti-spoofing model |
| OCR                        | PaddleOCR                     |
| Media Processing           | FFmpeg                        |
| Event Streaming            | Apache Kafka                  |
| Kafka Python Client        | confluent-kafka               |
| Database                   | PostgreSQL                    |
| Media Storage              | Secure Object Storage         |
| Analytics                  | Snowflake (optional)          |

**Note:** These are proposed technologies. Final selection depends on team discussion, testing, licensing and project requirements.

### Slide 6: System Architecture

The system has the following major layers:

- Frontend: React.js captures customer input and media.
- Backend: FastAPI handles requests and application logic.
- AI Services: Face detection, liveness detection and OCR.
- Media Processing: Handles video and audio files.
- Kafka: Transfers processing events between services.
- Database: PostgreSQL stores structured application data.
- Object Storage: Stores large video, audio and document files.

### Slide 7: Application Workflow

1. Customer opens the application.
2. Customer logs in.
3. Customer enters personal details.
4. Customer captures video and audio.
5. Customer uploads identity documents.
6. Backend stores media securely.
7. AI services process the submitted information.
8. Verification results are generated.
9. Customer or authorized staff can view the status.

### Slide 8: Why Apache Kafka?

Apache Kafka is a distributed event-streaming platform.

In our proposed project, Kafka helps different services communicate through events.

Example:

- A customer submits a KYC application.
- The backend publishes a KYC event.
- Kafka receives the event.
- Different consumer services process the required tasks.
- Processing results are published as further events.
- The verification service updates the application status.

Kafka can help with:

- Asynchronous processing
- Service communication
- Scalability
- Fault tolerance
- Event tracking

### Slide 9: Kafka Components

**Producer:** Sends events to Kafka.

**Topic:** A category in which events are stored.

**Broker:** A Kafka server that stores and manages data.

**Partition:** Divides a topic into smaller parts for scalability.

**Consumer:** Reads events from Kafka.

**Consumer Group:** A group of consumers that work together.

**Offset:** Identifies a consumer's position in a partition.

### Slide 10: Kafka in Our Project

Example proposed topics:

- `kyc-submitted`
- `kyc-document-processed`
- `kyc-face-result`
- `kyc-liveness-result`
- `kyc-verification-result`

Example event flow:

KYC Application → FastAPI Producer → Kafka Topic → Consumer Services → Verification Service → Database

**Important:** Kafka carries event information and file references. Large video, audio and document files should be stored in object storage, not sent as Kafka messages.

### Slide 11: Security and Privacy

Security is important because the application handles personal information and identity documents.

Important measures:

- Secure login and authentication.
- Role-based access control.
- HTTPS communication.
- Encryption of sensitive data.
- Secure media storage.
- Consent before recording.
- Audit logs.
- Defined data retention and deletion policies.

### Slide 12: Expected Output

The proposed application should provide:

- Customer login and application submission.
- Video and audio capture.
- Identity document upload.
- Face detection results.
- Liveness detection results.
- OCR-extracted document information.
- Verification status.
- Secure storage and processing records.

### Slide 13: Future Enhancements

- Improved face matching.
- Better presentation-attack detection.
- Real-time video quality checks.
- Advanced fraud detection.
- Monitoring dashboard.
- Improved authentication and user roles.
- Scalable cloud deployment.

### Slide 14: Conclusion

The AI-Powered Video KYC System aims to make digital customer verification more convenient, secure and efficient.

By combining computer vision, OCR, backend services and Kafka-based event processing, the proposed architecture can support a scalable Video KYC workflow.

**Thank You**
