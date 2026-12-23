
# NON-FUNCTIONAL REQUIREMENTS

## AI-Powered Video KYC System

### 1. Introduction

Non-functional requirements describe how well the application should work.

They focus on performance, security, reliability, scalability and usability.

### 2. Security

- Protect customer personal information.
- Use secure authentication.
- Apply role-based access control.
- Encrypt sensitive data during transmission and storage.
- Restrict access to customer videos and documents.
- Maintain audit logs.

### 3. Performance

- Provide a responsive user interface.
- Process video and document uploads efficiently.
- Minimize unnecessary processing delays.
- Support asynchronous processing using Kafka.
- Optimize AI model inference time.

### 4. Scalability

- Support increasing numbers of customers.
- Allow backend services to scale independently.
- Support multiple Kafka consumers.
- Handle increasing verification requests.

### 5. Reliability

- Avoid losing important verification events.
- Handle service failures.
- Support retry mechanisms where appropriate.
- Monitor Kafka consumer processing.
- Maintain consistent application status.

### 6. Usability

- Provide a simple and understandable interface.
- Make camera and microphone permissions clear.
- Display recording instructions.
- Show understandable verification statuses.
- Provide meaningful error messages.

### 7. Maintainability

- Divide the application into independent modules.
- Use reusable code.
- Maintain clear project documentation.
- Use version control through Git.
- Keep configuration separate from source code.

### 8. Privacy and Compliance

- Obtain appropriate customer consent.
- Protect identity documents and recordings.
- Define data retention and deletion policies.
- Follow applicable data protection and financial regulations.
- Restrict sensitive information from unauthorized users.

### 9. Monitoring

- Monitor backend service health.
- Monitor Kafka message processing.
- Track failed verification requests.
- Maintain application logs.
- Monitor AI model performance.

### 10. Compatibility

- Support modern web browsers.
- Support common camera and microphone devices.
- Use compatible frontend and backend technologies.
- Ensure compatibility between Python services and Kafka.
