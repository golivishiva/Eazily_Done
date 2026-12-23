
# FUNCTIONAL REQUIREMENTS

## AI-Powered Video KYC System

### 1. Introduction

Functional requirements describe what the application must do and how users interact with the system.

### 2. User Authentication

- Provide a customer login page.
- Allow authorized users to access the application.
- Support secure authentication.
- Support different user roles such as customer and administrator.
- Prevent unauthorized access.

### 3. Customer Information

- Collect customer personal details.
- Generate a unique KYC application ID.
- Store customer application information.
- Allow customers to submit required details.

### 4. Video and Audio Capture

- Request camera and microphone permissions.
- Capture customer video through the browser.
- Capture audio when required.
- Provide recording start and stop controls.
- Allow customers to review their recording.
- Upload recordings securely to the backend.

### 5. Identity Document Upload

- Allow customers to upload identity documents.
- Support accepted document formats.
- Validate file type and size.
- Store uploaded documents securely.

### 6. Face Detection

- Process captured video frames.
- Detect the customer's face.
- Identify whether a usable face is present.
- Support further facial analysis.

### 7. Liveness Detection

- Check whether the customer is physically present.
- Detect possible photo and screen replay attacks.
- Analyse facial movement and other liveness signals.
- Generate a liveness result.

### 8. OCR and Document Processing

- Extract text from uploaded documents.
- Identify relevant customer information.
- Compare extracted information with submitted details.
- Generate document processing results.

### 9. Verification Management

- Combine results from different verification modules.
- Maintain application verification status.
- Support successful, failed and pending states.
- Allow manual review when required.

### 10. Event Communication

- Publish application events using Kafka.
- Allow independent services to consume events.
- Communicate document processing and verification results.
- Handle failed event processing appropriately.

### 11. Database Management

- Store customer application information.
- Store verification results and statuses.
- Maintain application records.

### 12. Admin Dashboard

- Display submitted KYC applications.
- Display customer verification status.
- Show processing results.
- Allow authorized managers to review applications.
- Display pending and completed applications.

### 13. Expected Output

The system should generate a structured KYC verification summary containing:

- Application ID
- Customer details
- Face detection result
- Liveness detection result
- Document processing result
- Information matching result
- Overall verification status
