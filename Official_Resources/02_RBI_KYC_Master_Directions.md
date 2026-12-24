
# RBI KYC Master Directions – Video KYC Research

## 1. Resource Details

**Organization:** Reserve Bank of India (RBI)

**Document:** Reserve Bank of India (Commercial Banks – Know Your Customer) Directions, 2025

**Official URL:**
https://rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=13141

**Version checked:** Updated as on November 27, 2026.

## 2. What Is This Document?

The RBI KYC Master Directions describe requirements that applicable regulated entities must follow when identifying customers and performing Customer Due Diligence (CDD).

The purpose includes preventing money laundering and terrorist financing and maintaining the integrity of the financial system.

This particular document applies to Commercial Banks. Other regulated entities may have their own applicable RBI directions.

## 3. What Is V-CIP?

V-CIP stands for Video-based Customer Identification Process.

It is a method of verifying a customer's identity through a secure, live, consent-based audio-video interaction.

An authorized official performs the customer identification and due diligence process.

V-CIP is treated on par with face-to-face Customer Identification Procedure when the prescribed standards are followed.

## 4. Important Sections to Study

### Chapter V – Customer Identification Procedure

Understand the different ways in which customer identity can be verified.

### Chapter VI – Customer Due Diligence

Understand how customer information and identity documents are checked.

### Paragraph 26 – Use of V-CIP

Study the cases in which banks may use V-CIP, including:

- New customer onboarding.
- Eligible existing customer account conversions.
- KYC updation and periodic updation.

### Paragraph 27 – V-CIP Minimum Standards

This is one of the most important sections for our project.

It explains the minimum infrastructure, procedure, security and record-management requirements for V-CIP.

## 5. Important Requirements for Our Project Research

### A. Secure Video Infrastructure

- The V-CIP system must use an appropriately secured infrastructure.
- Customer-device communication must use end-to-end encryption.
- Customer consent must be recorded in an auditable and alteration-proof manner.
- The system must be capable of preventing connections from IP addresses outside India and spoofed IP addresses.
- Where cloud deployment is used, data ownership and transfer requirements must be followed.

### B. Video Capture

- Video quality must be sufficient to identify the customer.
- Video recordings must include live GPS coordinates.
- Date and time information must be captured.
- Audio and video must be recorded as required by the V-CIP procedure.
- A photograph of the customer must also be captured.

### C. Face Detection and Liveness

The application must include:

- Face liveness / spoof detection.
- Face matching technology.
- High accuracy in identity-related checks.

Important:

Normal face detection is not the same as liveness detection.

A model that only identifies a face cannot prove that the person is live.

The project must evaluate suitable anti-spoofing and face-matching solutions.

The RBI directions also state that specific gestures such as blinking, smiling or frowning are not mandatory for liveness checking.

### D. Live Interaction

- The V-CIP workflow must establish that the interaction is real-time.
- The sequence or type of questions should vary.
- The process must account for suspicious conduct or prompting.
- The process must be operated by appropriately trained authorized officials.
- Customer accessibility and special needs must be considered.

### E. Identity Document Verification

The directions refer to permitted identity verification methods, including:

- Aadhaar OTP-based e-KYC authentication.
- Offline Aadhaar verification.
- KYC records retrieved from CKYCR.
- Equivalent electronic documents of Officially Valid Documents, including DigiLocker documents.

Other requirements include:

- Aadhaar number redaction where applicable.
- PAN image capture and verification as prescribed.
- Matching customer photographs and identity information.

### F. Data Storage and Record Management

- V-CIP data and recordings must be stored in systems located in India.
- Video recordings must be stored securely.
- Date and time information must support historical search.
- Activity logs and the credentials of the official performing V-CIP must be preserved.
- Cloud and third-party providers must follow the applicable data ownership, transfer and retention requirements.

### G. Security Testing

Before a live deployment, the V-CIP infrastructure and application require appropriate testing, including:

- Vulnerability Assessment.
- Penetration Testing.
- Security Audit.
- Functional testing.
- Performance testing.
- API and web-service testing.

Critical gaps must be addressed before rollout.

## 6. Mapping RBI Requirements to Our Proposed Technology

| RBI Requirement            | Proposed Technical Area                           |
| -------------------------- | ------------------------------------------------- |
| Secure login               | React + FastAPI authentication                    |
| Secure communication       | HTTPS and encryption                              |
| Consent recording          | Backend + audit logs                              |
| Live video capture         | React Media APIs                                  |
| GPS and timestamps         | Browser/device integration and backend validation |
| Face detection             | OpenCV / suitable face detector                   |
| Liveness detection         | Dedicated anti-spoofing model                     |
| Face matching              | Face verification service                         |
| Document extraction        | PaddleOCR / suitable OCR                          |
| Secure media storage       | Approved object storage                           |
| Event communication        | Apache Kafka                                      |
| Customer and audit records | PostgreSQL / approved record systems              |
| Security testing           | Security testing and audit process                |

These are proposed implementation areas, not proof that the current application already meets RBI requirements.

## 7. How Kafka Can Support This Workflow

Kafka can help coordinate processing events between backend and AI services.

Example:

1. Customer submits a V-CIP application.
2. FastAPI publishes a KYC submission event.
3. Kafka receives the event.
4. Document processing service reads the event.
5. Face and liveness services process their tasks.
6. Services publish processing results.
7. Verification service updates the application status.

Kafka is only the event communication layer.

It does not itself perform regulatory checks, face matching, OCR or liveness detection.

## 8. What Our Team Should Learn from This Document

- What V-CIP means.
- Difference between KYC, CDD and V-CIP.
- Customer consent requirements.
- Live video and audio requirements.
- Face matching and liveness requirements.
- Identity document verification.
- Secure data storage and retention.
- Audit logs.
- Security testing.
- Responsibilities of authorized bank officials.

## 9. Important Scope Note

This document is specifically for Commercial Banks.

Before designing a solution for an NBFC, payment bank or another regulated entity, the team must identify and study the applicable RBI directions for that entity.

Our software architecture must be reviewed against the applicable regulatory requirements by the responsible organization and its compliance/legal team.

## 10. Official Reference

RBI KYC Master Directions:

https://rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=13141

Important sections: Paragraphs 26 and 27.
