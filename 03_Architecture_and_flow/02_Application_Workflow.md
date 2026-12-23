
# Application Workflow

## 1. Introduction

This document explains the step-by-step workflow of the AI-Powered Video KYC System, from customer login to final verification.

## 2. Application Workflow

### Step 1: User Login

- Customer opens the application.
- Customer enters login credentials.
- Backend verifies the credentials.
- After successful authentication, the customer can proceed.

### Step 2: Customer Information

- Customer enters basic details.
- Application generates a unique KYC Application ID.
- Customer details are stored in the database.

### Step 3: Video and Audio Capture

- React frontend requests permission to access the camera and microphone.
- Customer records a video and audio.
- Browser Media APIs capture the media.
- Captured files are uploaded securely to the backend.

### Step 4: Document Upload

- Customer uploads an accepted identity document.
- Backend stores the document securely.
- OCR extracts required text from the document.

### Step 5: Face Detection

- OpenCV and a suitable object detection model can be used to detect faces.
- The system checks whether a usable face is present.
- Face detection alone does not confirm the customer's identity.

### Step 6: Liveness Detection

- The system checks whether the captured face appears to belong to a real person physically present during capture.
- A dedicated face anti-spoofing or presentation attack detection model should be evaluated.
- Additional checks, such as challenge-response, may be used.
- YOLO alone should not be treated as a complete liveness solution.

### Step 7: Verification

- The system combines the available document, face, and liveness results.
- Backend applies verification rules.
- The application receives a result such as Verified, Rejected, or Manual Review.

### Step 8: Store Results

- Verification status and related metadata are stored in PostgreSQL.
- Video, audio, and document files remain in secure object storage.
- Kafka can communicate processing events between services.

### Step 9: Admin Dashboard

- Authorized staff can view KYC applications.
- Staff can check verification results.
- Applications requiring manual review can be reviewed.

## 3. Workflow Diagram

```mermaid
flowchart TD
    A[Customer Opens Application] --> B[Login]
    B --> C[Enter Customer Details]
    C --> D[Generate KYC Application ID]
    D --> E[Capture Video and Audio]
    E --> F[Upload Identity Document]
    F --> G[Store Media Securely]
    G --> H[Face Detection]
    H --> I[Liveness Detection]
    I --> J[Document OCR]
    J --> K[Combine Verification Results]
    K --> L{Verification Decision}
    L -->|Successful| M[Verified]
    L -->|Failed| N[Rejected]
    L -->|Uncertain| O[Manual Review]
    M --> P[Store Result]
    N --> P
    O --> P
    P --> Q[Admin Dashboard]
```

## 4. Important Notes

- Camera and microphone access requires customer permission.
- Media files must be transferred securely.
- Verification decisions should not depend on face detection alone.
- Uncertain cases should be sent for manual review.
- The workflow is a proposed design and must be confirmed with the project team.

## 5. Expected Output

The system should provide:

- Customer application details.
- Captured video and audio.
- Extracted document information.
- Face detection result.
- Liveness detection result.
- Final KYC verification status.
