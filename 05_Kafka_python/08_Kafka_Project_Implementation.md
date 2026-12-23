
# Kafka Project Implementation

## 1. Introduction

This document provides a practical implementation plan for learning Kafka with Python and integrating it into the Video KYC project.

The goal is to understand Kafka concepts and build a small working producer-consumer application.

## 2. Implementation Requirements

Required software:

- Python 3.
- Visual Studio Code.
- Apache Kafka.
- Docker Desktop (recommended).
- confluent-kafka Python library.

Install the Python library:

```bash
pip install confluent-kafka
```

## 3. Project Folder Structure

```text
Kafka_Python_Practice/
│
├── producer.py
├── consumer.py
├── requirements.txt
├── README.md
└── events/
```

## 4. Step-by-Step Implementation

### Step 1: Start Kafka

Start the local Kafka broker by following the official Quickstart.

https://kafka.apache.org/quickstart

### Step 2: Create a Topic

Create:

`kyc-submitted`

Use the Kafka CLI.

### Step 3: Create the Producer

Create `producer.py`.

The producer should:

- Connect to Kafka.
- Create a KYC submission event.
- Publish the event to `kyc-submitted`.
- Confirm message delivery.

### Step 4: Create the Consumer

Create `consumer.py`.

The consumer should:

- Connect to Kafka.
- Subscribe to `kyc-submitted`.
- Receive events.
- Display application IDs.
- Handle errors.

### Step 5: Test Communication

1. Start Kafka.
2. Start the consumer.
3. Start the producer.
4. Publish a KYC event.
5. Verify that the consumer receives it.

## 5. Sample Project Event

```json
{
  "event_id": "EVT1001",
  "application_id": "KYC1001",
  "event_type": "kyc-submitted",
  "status": "SUBMITTED"
}
```

## 6. Expected Output

Producer terminal:

```text
KYC event published
Delivered to: kyc-submitted
```

Consumer terminal:

```text
Waiting for messages...

Received KYC event:
Application ID: KYC1001
Event Type: kyc-submitted
Status: SUBMITTED
```

Exact output depends on the Python program and Kafka configuration.

## 7. Testing Checklist

- [ ] Kafka broker starts successfully.
- [ ] Python library installs successfully.
- [ ] Topic is created.
- [ ] Producer connects to Kafka.
- [ ] Producer sends a message.
- [ ] Consumer receives a message.
- [ ] JSON message is decoded correctly.
- [ ] Consumer handles invalid messages.
- [ ] Consumer handles broker connection problems.
- [ ] Duplicate processing is considered.

## 8. Future Improvements

After the basic example works:

1. Connect FastAPI to Kafka.
2. Publish events when KYC applications are submitted.
3. Create separate consumers for different processing modules.
4. Add retries.
5. Add dead-letter topics.
6. Add monitoring.
7. Add secure Kafka authentication and authorization.
8. Add integration tests.

## 9. My Learning Deliverables

The following are the expected outputs of my Kafka research task:

- Understanding of Kafka architecture.
- Understanding of producer and consumer.
- Understanding of topics and partitions.
- Understanding of offsets and consumer groups.
- Successful Python producer program.
- Successful Python consumer program.
- Basic Kafka integration design for Video KYC.
- Explanation of how Kafka supports communication between services.

## 10. Official Learning Resources

Apache Kafka:
https://kafka.apache.org/documentation/

Kafka Quickstart:
https://kafka.apache.org/quickstart

Python Client:
https://docs.confluent.io/kafka-clients/python/current/overview.html

Python Client Repository:
https://github.com/confluentinc/confluent-kafka-python

## 11. Final Conclusion

Kafka can help our Video KYC System exchange events between independent backend services.

By using Python and confluent-kafka, we can implement producers and consumers without using Java.

The first goal is to successfully run a local Kafka broker and demonstrate message communication between a Python producer and consumer.
