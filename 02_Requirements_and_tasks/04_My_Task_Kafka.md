
# MY INDIVIDUAL TASK

## Apache Kafka Research and Python Integration

### 1. Task Introduction

My assigned focus is to understand Apache Kafka and investigate how it can be integrated into our AI-Powered Video KYC System.

The objective is to understand Kafka architecture, its components, event streaming and communication between independent backend services.

The implementation will be explored using Python.

### 2. What is Apache Kafka?

Apache Kafka is an open-source distributed event streaming platform.

It allows applications and independent services to publish, store and consume events.

In our Video KYC application, different services perform different operations.

Kafka can help these services exchange information asynchronously.

### 3. Topics to Learn

The following Kafka concepts need to be studied:

1. Introduction to Apache Kafka
2. Distributed Event Streaming
3. Kafka Architecture
4. Producer
5. Consumer
6. Topic
7. Broker
8. Partition
9. Offset
10. Consumer Groups
11. Message Retention
12. Replication
13. Fault Tolerance
14. Delivery Guarantees

### 4. Kafka in Our Video KYC Project

Example workflow:

1. Customer submits a KYC application.
2. Backend generates a KYC submission event.
3. Kafka Producer publishes the event.
4. Kafka stores the event in the relevant topic.
5. Kafka Consumer receives the event.
6. The corresponding processing service performs its task.
7. Verification results are published as new events.
8. Backend services consume the results.
9. Application status is updated in PostgreSQL.

### 5. Proposed Kafka Topics

- kyc-submitted
- kyc-document-processed
- kyc-face-result
- kyc-liveness-result
- kyc-verification-result

These are proposed topic names and can be modified during implementation.

### 6. Python Integration

Python will be used to explore Kafka integration.

Proposed Python library:

confluent-kafka

Areas to investigate:

- Installing the Python Kafka client.
- Connecting Python applications to Kafka.
- Creating a Producer.
- Publishing messages.
- Creating a Consumer.
- Subscribing to topics.
- Reading messages.
- Handling errors.
- Managing consumer offsets.

### 7. Practical Implementation Plan

Phase 1: Understand Kafka fundamentals.

Phase 2: Understand Kafka architecture.

Phase 3: Set up Kafka locally.

Phase 4: Install the Python Kafka client.

Phase 5: Create a Producer using Python.

Phase 6: Create a Consumer using Python.

Phase 7: Create and test Kafka topics.

Phase 8: Simulate KYC application events.

Phase 9: Investigate integration with FastAPI.

Phase 10: Document implementation and testing results.

### 8. Expected Deliverables

- Kafka research documentation.
- Kafka architecture explanation.
- Python Producer example.
- Python Consumer example.
- Kafka topic configuration.
- Sample KYC event messages.
- Producer and Consumer testing results.
- Proposed integration architecture.

### 9. Research Questions

- Why is Kafka required in our project?
- Why should we use event-driven communication?
- How does Kafka handle multiple consumers?
- What happens if a consumer goes offline?
- How do partitions improve scalability?
- How are messages stored?
- How can Python communicate with Kafka?
- How can Kafka integrate with FastAPI?
- How should duplicate events and processing failures be handled?

### 10. Official Documentation

Apache Kafka:
https://kafka.apache.org/documentation/

Kafka Quick Start:
https://kafka.apache.org/quickstart

Kafka Python Client:
https://docs.confluent.io/kafka-clients/python/current/overview.html

### 11. Final Objective

Understand Apache Kafka from the fundamentals and develop a working Python Producer and Consumer.

Investigate how Kafka can connect different services in our Video KYC architecture and support reliable asynchronous event communication.
