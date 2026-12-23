
# Frontend and Backend Tools Research

## 1. Introduction

This document compares the frontend and backend technologies that can be used in the AI-Powered Video KYC System.

## 2. Frontend Technologies

### React.js

**Purpose:** Build the user interface.

**Where we use it:**

- Customer login page.
- Customer information form.
- Video and audio recording screen.
- Identity document upload.
- KYC status page.
- Admin dashboard.

**Advantages:**

- Reusable components.
- Large developer community.
- Supports interactive user interfaces.
- Integrates with REST APIs.
- Supports browser camera and microphone access through browser APIs.

**Disadvantages:**

- Requires JavaScript knowledge.
- Additional libraries may be needed for routing and state management.
- Developers must manage application structure carefully.

**License:** MIT.

**Recommendation:** Recommended for our frontend.

Official links:

- https://react.dev/
- https://github.com/facebook/react

## 3. Browser Media APIs

### MediaDevices API

**Purpose:** Access the customer's camera and microphone with permission.

**Where we use it:**

- Access webcam.
- Access microphone.
- Capture live video and audio.

**Advantages:**

- Built into modern browsers.
- No separate camera library is required for basic capture.
- Works with JavaScript.

**Disadvantages:**

- Requires user permission.
- Browser and device compatibility must be tested.
- HTTPS is generally required outside localhost.

Documentation:
https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices

### MediaRecorder API

**Purpose:** Record video and audio streams in the browser.

**Advantages:**

- Records media directly in the browser.
- Can produce media chunks.
- Integrates with MediaDevices.

**Disadvantages:**

- Supported recording formats vary by browser.
- Large recordings need careful upload handling.

Documentation:
https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder

## 4. Backend Technologies

### Python FastAPI

**Purpose:** Build backend APIs.

**Where we use it:**

- Login and authentication APIs.
- Customer information APIs.
- Video and document upload APIs.
- AI processing coordination.
- Kafka integration.
- Verification result APIs.

**Advantages:**

- Easy to learn for Python developers.
- Supports asynchronous programming.
- Automatic API documentation.
- Good integration with Python AI libraries.

**Disadvantages:**

- Authentication and role management must be configured.
- Database integration requires additional libraries.
- Production deployment requires proper configuration.

**License:** MIT.

**Recommendation:** Recommended for our backend.

Official links:

- https://fastapi.tiangolo.com/
- https://github.com/fastapi/fastapi

## 5. Alternative Backend

### Django

**Purpose:** Build web applications and backend services.

**Advantages:**

- Includes authentication features.
- Includes an ORM for database operations.
- Provides an admin interface.
- Has a large ecosystem.

**Disadvantages:**

- Can be heavier than necessary for a small API-based project.
- Requires understanding of Django's project structure.

**License:** BSD 3-Clause.

**Recommendation:** Consider Django if the team needs a full web framework with built-in administration and authentication.

Official link:
https://www.djangoproject.com/

## 6. Comparison

| Technology    | Purpose                      | Main Advantage        | Recommendation |
| ------------- | ---------------------------- | --------------------- | -------------- |
| React         | Frontend                     | Interactive UI        | Recommended    |
| MediaDevices  | Camera and microphone access | Browser support       | Recommended    |
| MediaRecorder | Video/audio recording        | Browser recording     | Recommended    |
| FastAPI       | Backend APIs                 | Python AI integration | Recommended    |
| Django        | Backend framework            | Built-in features     | Alternative    |

## 7. Final Recommendation

For the initial project:

- React for frontend.
- MediaDevices API for camera and microphone access.
- MediaRecorder API for recording.
- FastAPI for backend APIs.

This combination supports browser-based video KYC and Python-based AI processing.

## 8. Important Note

These are proposed technology choices. The final selection must be confirmed with the project team.
