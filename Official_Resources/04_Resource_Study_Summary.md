
# Official Resource Study Summary

## Project

AI-Powered Video KYC System for Banking and Financial Services

## Purpose

This document summarizes the official resources shared for project research.

## 1. Resources and Their Purpose

| Resource                    | Main Purpose                                                             | Importance               |
| --------------------------- | ------------------------------------------------------------------------ | ------------------------ |
| RBI Press Release           | Link shared for RBI research; current page needs confirmation            | Verify intended document |
| RBI KYC Master Directions   | Understand KYC and V-CIP requirements                                    | High                     |
| Snowflake Startup Challenge | Understand Snowflake-based startup applications and program requirements | Medium                   |

## 2. Key Learning from RBI KYC Directions

The Video KYC system must be designed with attention to:

- Customer consent.
- Secure live audio-video interaction.
- Face liveness and spoof detection.
- Face matching.
- Identity document verification.
- GPS coordinates and timestamps.
- Secure data storage.
- Audit logs.
- Security testing.
- Applicable data management requirements.

## 3. Key Learning from Snowflake

Snowflake is an optional cloud analytics platform for our proposed architecture.

It may help analyze application records and processing results.

It is not a replacement for Kafka, PostgreSQL or object storage.

## 4. How These Resources Relate to Our Technology

| Technology               | Role                                 |
| ------------------------ | ------------------------------------ |
| React.js                 | Customer interface and video capture |
| Python FastAPI           | Backend APIs                         |
| OpenCV                   | Image and video processing           |
| YOLO / suitable detector | Face detection                       |
| Liveness Model           | Presentation-attack detection        |
| PaddleOCR                | Document text extraction             |
| Apache Kafka             | Event communication                  |
| PostgreSQL               | Structured application records       |
| Object Storage           | Large media and document files       |
| Snowflake                | Optional analytics                   |

## 5. Important Difference Between the Technologies

**Kafka:** Moves and stores application events for services to process.

**PostgreSQL:** Stores structured application data.

**Object Storage:** Stores large files such as videos, audio and documents.

**Snowflake:** Supports cloud data analytics and reporting.

These technologies have different responsibilities and should not be treated as replacements for one another.

## 6. Questions to Confirm with the Project Guide

1. Can you please confirm the intended RBI press release URL? The supplied link currently opens an advertising and marketing-related press release.
2. Is our intended application specifically for commercial banks, or should we consider other regulated financial institutions?
3. Is Snowflake intended for analytics, or is the company considering the Snowflake Startup Challenge?
4. Should we include Snowflake in the initial architecture or keep it as a future option?

## 7. Final Conclusion

The RBI KYC Master Directions are an important regulatory research resource for understanding the Video KYC workflow.

The Snowflake Startup Challenge provides information about startup products built around Snowflake's cloud data platform.

The team should use the official RBI directions to guide regulatory research and use Snowflake documentation to understand possible analytics integration.

All implementation decisions must be confirmed with the project guide and the responsible compliance team.
