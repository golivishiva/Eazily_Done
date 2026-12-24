
# AI-Powered Video KYC System

### Secure • Smart • Seamless Customer Identity Verification

## 1. Project Overview

The AI-Powered Video KYC System is a proposed digital customer identity verification platform designed for banking and financial services.

The system aims to simplify customer verification using live video and audio capture, identity document processing, face detection, liveness detection, Optical Character Recognition (OCR), and event-based communication.

The goal is to make the customer verification process more convenient, secure, efficient and scalable.

## 2. Project Objectives

- Enable digital customer identity verification.
- Capture customer video and audio through a web application.
- Collect and process identity documents.
- Perform face detection and liveness checks.
- Extract document information using OCR.
- Coordinate backend processing using Apache Kafka.
- Store customer information and verification results securely.
- Provide a dashboard to view verification status.

## 3. Proposed Technology Stack

| Technology                    | Purpose                           |
| ----------------------------- | --------------------------------- |
| React.js                      | Frontend application              |
| Python FastAPI                | Backend APIs                      |
| OpenCV                        | Image and video processing        |
| YOLO / Suitable Face Detector | Face detection                    |
| Dedicated Liveness Model      | Liveness and anti-spoofing        |
| PaddleOCR                     | Document text extraction          |
| FFmpeg                        | Media processing                  |
| Apache Kafka                  | Event streaming and communication |
| confluent-kafka               | Python Kafka integration          |
| PostgreSQL                    | Structured data storage           |
| Object Storage                | Video, audio and document storage |
| Snowflake                     | Optional analytics platform       |

**Note:** These are proposed technologies. Final selections and implementation decisions must be confirmed with the project team.

## 4. Proposed Application Workflow

1. Customer opens the application.
2. Customer logs in securely.
3. Customer enters personal information.
4. Customer captures live video and audio.
5. Customer uploads identity documents.
6. Backend stores media securely.
7. AI services perform face detection and liveness checks.
8. OCR extracts information from identity documents.
9. Apache Kafka communicates processing events between services.
10. Verification service processes the results.
11. Application status is stored and displayed on the dashboard.

## 5. System Architecture

The proposed architecture contains the following layers:

- **Frontend:** React.js
- **Backend:** Python FastAPI
- **AI Processing:** OpenCV, face detection, liveness detection and OCR
- **Event Streaming:** Apache Kafka
- **Database:** PostgreSQL
- **Media Storage:** Secure Object Storage
- **Analytics:** Snowflake (optional)

### Simplified Architecture

```text
             Customer
                 |
                 v
          React Frontend
                 |
                 v
           FastAPI Backend
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Face       Liveness    OCR
  Detection    Service   Service
       |         |         |
       +---------+---------+
                 |
                 v
           Apache Kafka
                 |
          Processing Events
                 |
                 v
        Verification Service
                 |
          +------+------+
          |             |
          v             v
      PostgreSQL   Object Storage
          |
          v
       Dashboard
```

**Storage principle:** Large video, audio and document files should be stored in secure object storage. Kafka should carry smaller event messages and file references rather than entire media files.

## 6. Repository Structure

```text
Eazily_Done/
│
├── 01_Project_Overview/
│   └── Project_Overview.md
│
├── 02_Requirements_and_Tasks/
│   ├── 01_Functional_Requirements.md
│   ├── 02_Non_Functional_Requirements.md
│   ├── 03_Team_Module_Responsibilities.md
│   └── 04_My_Task_Kafka.md
│
├── 03_Architecture_and_Flow/
│   ├── 01_System_Architecture.md
│   ├── 02_Application_Workflow.md
│   ├── 03_Kafka_Event_Flow.md
│   └── 04_Data_Flow_and_Integration.md
│
├── 04_Open_Source_Research/
│   ├── 01_Frontend_and_Backend_Tools.md
│   ├── 02_Video_and_Image_Processing_Tools.md
│   ├── 03_AI_Face_Liveness_and_OCR_Tools.md
│   ├── 04_Kafka_Database_and_Storage_Tools.md
│   └── 05_Tool_Comparison_and_Final_Recommendations.md
│
├── 05_Kafka_Python/
│   ├── 01_Introduction_to_Kafka.md
│   ├── 02_Kafka_Architecture_and_Components.md
│   ├── 03_Kafka_Installation_and_Setup.md
│   ├── 04_Kafka_Producer_Using_Python.md
│   ├── 05_Kafka_Consumer_Using_Python.md
│   ├── 06_Kafka_Topics_Partitions_and_Offsets.md
│   ├── 07_Kafka_Integration_with_Video_KYC.md
│   └── 08_Kafka_Project_Implementation.md
│
├── 06_Assets_Images/
│   └── Project diagrams and images
│
├── 07_Presentation/
│   ├── 01_Project_Presentation.md
│   ├── 02_Presentation_Speaking_Notes.md
│   ├── 03_Demo_and_Explanation_Flow.md
│   ├── 04_Expected_Questions_and_Answers.md
│   └── 05_Final_Project_Summary.md
│
├── 08_Official_Resources/
│   ├── 01_RBI_Press_Release.md
│   ├── 02_RBI_KYC_Master_Directions.md
│   ├── 03_Snowflake_Startup_Challenge.md
│   └── 04_Resource_Study_Summary.md
│
└── README.md
```

## 7. My Assigned Research Area – Apache Kafka

My research responsibility is focused on Apache Kafka using Python.

The main learning areas include:

- Kafka fundamentals and architecture.
- Producer and Consumer.
- Topics, Partitions and Offsets.
- Brokers and Consumer Groups.
- Kafka installation and configuration.
- Python integration using confluent-kafka.
- Event design for the Video KYC application.
- Kafka integration with backend services.

The objective is to understand how Kafka can support communication between different processing services in our project.

## 8. Official Resources

### RBI References

1. [RBI Press Release](https://www.rbi.org.in/scripts/BS_PressReleaseDisplay.aspx?prid=62938)
2. [RBI KYC Master Directions](https://rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=13141)

### Snowflake Reference

3. [Snowflake Startup Challenge](https://www.snowflake.com/en/startup-challenge/)

### Kafka References

4. [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
5. [Apache Kafka Quickstart](https://kafka.apache.org/quickstart)
6. [Confluent Python Client Documentation](https://docs.confluent.io/kafka-clients/python/current/overview.html)

**Important:** The first RBI press-release URL should be confirmed with the project guide because the currently supplied page does not appear to be directly related to Video KYC.

## 9. Security and Privacy Considerations

Since the application handles sensitive customer information, security is a major requirement.

Important considerations:

- Secure authentication and authorization.
- Role-based access control.
- HTTPS communication.
- Encryption of sensitive information.
- Customer consent before recording.
- Secure storage of video, audio and identity documents.
- Audit logging.
- Appropriate data retention and deletion.
- Regulatory and compliance review.

## 10. Current Project Status

This repository currently contains project research, requirements, proposed architecture, technology comparisons, Kafka learning documentation, official references and presentation materials.

The presence of a proposed design or code example does not mean that the corresponding application module has been implemented or tested.

Implementation and integration progress should be updated as the team develops each module.

## 11. Future Development

- Finalize the architecture and technology stack.
- Confirm team responsibilities.
- Develop frontend and backend modules.
- Implement AI processing services.
- Configure Apache Kafka.
- Integrate the processing services.
- Connect database and media storage.
- Develop the verification dashboard.
- Perform functional, security and performance testing.

## 12. Conclusion

The AI-Powered Video KYC System aims to provide a secure and intelligent approach to digital customer identity verification.

This repository serves as the central documentation and research reference for understanding the project, its proposed architecture, technologies, regulatory references and development approach.

---

**Project:** AI-Powered Video KYC System
**Domain:** Artificial Intelligence, Computer Vision and Financial Technology
**Repository:** Eazily_Done
