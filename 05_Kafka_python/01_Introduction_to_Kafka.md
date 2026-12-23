
# Introduction to Apache Kafka

## 1. What is Apache Kafka?

Apache Kafka is an open-source distributed event streaming platform.

In simple words, Kafka helps different applications and services exchange information through messages called events.

For example, in our Video KYC project:

1. A customer submits a KYC application.
2. The backend sends an event to Kafka.
3. Kafka stores that event in a topic.
4. Another service receives the event.
5. That service starts processing the customer's application.

Kafka helps services communicate without requiring every service to directly call another service.

## 2. Why Do We Need Kafka?

Imagine our Video KYC application has several services:

- Customer service
- Document processing service
- Face detection service
- Liveness detection service
- Verification service

When a customer submits an application, multiple services need to perform different tasks.

Without an event streaming system, the backend may need to manage many direct service calls.

Kafka provides a common communication system.

### Benefits

- Supports communication between independent services.
- Handles large numbers of events.
- Supports asynchronous processing.
- Allows multiple consumers to receive events.
- Stores events for a configured retention period.
- Supports distributed processing.

## 3. What Is an Event?

An event is a record that tells us something has happened.

Examples:

- Customer registered.
- KYC application submitted.
- Document uploaded.
- Face detection completed.
- Liveness check completed.
- Verification completed.

Example event:

```json
{
  "application_id": "KYC1001",
  "event_type": "kyc-submitted",
  "status": "SUBMITTED"
}
```

This event tells other services that a KYC application has been submitted.

## 4. Real-Life Example

Imagine ordering food through a food delivery application.

1. Customer places an order.
2. An order event is created.
3. Restaurant receives the order information.
4. Delivery service receives the delivery request.
5. Customer receives order updates.

Different services can react to the same event.

Kafka can support this type of communication.

## 5. How Kafka Works

Kafka mainly uses:

- Producer
- Topic
- Broker
- Consumer

### Producer

A producer sends messages to Kafka.

Example: FastAPI sends a KYC submission event.

### Topic

A topic is a named place where Kafka stores messages.

Example: `kyc-submitted`.

### Broker

A broker is a Kafka server that stores and manages messages.

### Consumer

A consumer reads messages from Kafka.

Example: Document processing service reads the KYC submission event.

## 6. Basic Kafka Flow

```mermaid
flowchart LR
    A[Producer] --> B[Kafka Topic]
    B --> C[Consumer]
    C --> D[Process Event]
```

## 7. Kafka in Our Video KYC Project

Example workflow:

1. Customer submits KYC information.
2. FastAPI receives the request.
3. Backend stores the media files in secure storage.
4. Backend sends a small event to Kafka.
5. Kafka stores the event in the required topic.
6. Processing services consume the event.
7. Services perform their respective tasks.
8. Results are sent to the verification service.

## 8. Kafka vs Traditional API Communication

| Traditional API                        | Kafka                                          |
| -------------------------------------- | ---------------------------------------------- |
| One service directly requests another  | Services communicate through events            |
| Often waits for a response             | Supports asynchronous processing               |
| Direct dependency between services     | Producers and consumers can be loosely coupled |
| Useful for request-response operations | Useful for event-driven workflows              |

Both approaches can be used in the same application.

## 9. Important Points to Remember

- Kafka is an event streaming platform.
- Producer sends messages.
- Consumer reads messages.
- Topic stores related messages.
- Broker is a Kafka server.
- Kafka supports distributed processing.
- Kafka can help connect our KYC services.

## 10. Official Documentation

https://kafka.apache.org/documentation/

https://kafka.apache.org/quickstart
