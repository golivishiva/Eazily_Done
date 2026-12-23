
# Kafka Architecture and Components

## 1. Introduction

Kafka uses a distributed architecture to store and transfer events between applications.

Understanding its architecture is important before writing Kafka programs.

## 2. Kafka Architecture

The main components are:

1. Producer
2. Topic
3. Broker
4. Partition
5. Consumer
6. Consumer Group
7. Offset
8. Replication

## 3. Producer

A producer is an application that sends messages to Kafka.

Example in our project:

- FastAPI receives a new KYC application.
- It creates a KYC submission event.
- It sends that event to Kafka.

## 4. Topic

A topic is a named stream where Kafka stores related events.

Examples:

- `kyc-submitted`
- `kyc-document-processed`
- `kyc-face-result`
- `kyc-liveness-result`
- `kyc-verification-result`

A topic helps organize messages according to their purpose.

## 5. Broker

A broker is a Kafka server.

A Kafka cluster can contain multiple brokers.

Each broker stores and manages partitions of different topics.

Example:

```text
Kafka Cluster
    |
    |--- Broker 1
    |--- Broker 2
    |--- Broker 3
```

Multiple brokers help Kafka distribute storage and processing.

## 6. Partition

A partition divides a topic into smaller parts.

For example:

```text
Topic: kyc-submitted

Partition 0:
    Event 1
    Event 2
    Event 3

Partition 1:
    Event 4
    Event 5
    Event 6
```

Advantages:

- Supports parallel processing.
- Helps distribute data across brokers.
- Allows a topic to handle more events.

Kafka guarantees ordering within a partition, not across all partitions of a topic.

## 7. Offset

An offset is the position of a message inside a partition.

Example:

```text
Partition 0

Offset 0 -> KYC1001
Offset 1 -> KYC1002
Offset 2 -> KYC1003
Offset 3 -> KYC1004
```

Consumers use offsets to track their reading position.

## 8. Consumer

A consumer reads messages from Kafka topics.

Example:

- Document processing service subscribes to `kyc-submitted`.
- It receives an event.
- It processes the related document.

## 9. Consumer Group

A consumer group is a group of consumers that work together to read a topic.

Example:

```text
Topic: kyc-submitted
          |
     Consumer Group
          |
     ---------------
     |             |
 Consumer 1    Consumer 2
```

Kafka assigns partitions to consumers in a group.

Important:

- Within one consumer group, a partition is assigned to only one consumer at a time.
- Multiple consumer groups can independently read the same topic.
- More consumers than partitions do not increase parallelism for that topic within that group.

## 10. Replication

Replication means keeping copies of partitions on different brokers.

It helps Kafka recover when a broker fails.

Important terms:

- Leader: handles reads and writes for a partition.
- Follower: replicates data from the leader.
- Replication factor: number of copies of a partition.

Example:

```text
Partition 0
    |
    |--- Broker 1 (Leader)
    |--- Broker 2 (Follower)
    |--- Broker 3 (Follower)
```

## 11. Kafka Architecture Diagram

```mermaid
flowchart TD
    A[Producer Application] --> B[Kafka Cluster]
    B --> C[Broker 1]
    B --> D[Broker 2]
    B --> E[Broker 3]
    C --> F[Topic Partitions]
    D --> F
    E --> F
    F --> G[Consumer Group]
    G --> H[Consumer 1]
    G --> I[Consumer 2]
```

## 12. Important Points to Remember

- Producer sends messages.
- Topic organizes messages.
- Broker is a Kafka server.
- Partition divides a topic.
- Offset identifies a message position.
- Consumer reads messages.
- Consumer group distributes processing.
- Replication helps with fault tolerance.

# Kafka Architecture and Components

## 1. Introduction

Kafka uses a distributed architecture to store and transfer events between applications.

Understanding its architecture is important before writing Kafka programs.

## 2. Kafka Architecture

The main components are:

1. Producer
2. Topic
3. Broker
4. Partition
5. Consumer
6. Consumer Group
7. Offset
8. Replication

## 3. Producer

A producer is an application that sends messages to Kafka.

Example in our project:

- FastAPI receives a new KYC application.
- It creates a KYC submission event.
- It sends that event to Kafka.

## 4. Topic

A topic is a named stream where Kafka stores related events.

Examples:

- `kyc-submitted`
- `kyc-document-processed`
- `kyc-face-result`
- `kyc-liveness-result`
- `kyc-verification-result`

A topic helps organize messages according to their purpose.

## 5. Broker

A broker is a Kafka server.

A Kafka cluster can contain multiple brokers.

Each broker stores and manages partitions of different topics.

Example:

```text
Kafka Cluster
    |
    |--- Broker 1
    |--- Broker 2
    |--- Broker 3
```

Multiple brokers help Kafka distribute storage and processing.

## 6. Partition

A partition divides a topic into smaller parts.

For example:

```text
Topic: kyc-submitted

Partition 0:
    Event 1
    Event 2
    Event 3

Partition 1:
    Event 4
    Event 5
    Event 6
```

Advantages:

- Supports parallel processing.
- Helps distribute data across brokers.
- Allows a topic to handle more events.

Kafka guarantees ordering within a partition, not across all partitions of a topic.

## 7. Offset

An offset is the position of a message inside a partition.

Example:

```text
Partition 0

Offset 0 -> KYC1001
Offset 1 -> KYC1002
Offset 2 -> KYC1003
Offset 3 -> KYC1004
```

Consumers use offsets to track their reading position.

## 8. Consumer

A consumer reads messages from Kafka topics.

Example:

- Document processing service subscribes to `kyc-submitted`.
- It receives an event.
- It processes the related document.

## 9. Consumer Group

A consumer group is a group of consumers that work together to read a topic.

Example:

```text
Topic: kyc-submitted
          |
     Consumer Group
          |
     ---------------
     |             |
 Consumer 1    Consumer 2
```

Kafka assigns partitions to consumers in a group.

Important:

- Within one consumer group, a partition is assigned to only one consumer at a time.
- Multiple consumer groups can independently read the same topic.
- More consumers than partitions do not increase parallelism for that topic within that group.

## 10. Replication

Replication means keeping copies of partitions on different brokers.

It helps Kafka recover when a broker fails.

Important terms:

- Leader: handles reads and writes for a partition.
- Follower: replicates data from the leader.
- Replication factor: number of copies of a partition.

Example:

```text
Partition 0
    |
    |--- Broker 1 (Leader)
    |--- Broker 2 (Follower)
    |--- Broker 3 (Follower)
```

## 11. Kafka Architecture Diagram

```mermaid
flowchart TD
    A[Producer Application] --> B[Kafka Cluster]
    B --> C[Broker 1]
    B --> D[Broker 2]
    B --> E[Broker 3]
    C --> F[Topic Partitions]
    D --> F
    E --> F
    F --> G[Consumer Group]
    G --> H[Consumer 1]
    G --> I[Consumer 2]
```

## 12. Important Points to Remember

- Producer sends messages.
- Topic organizes messages.
- Broker is a Kafka server.
- Partition divides a topic.
- Offset identifies a message position.
- Consumer reads messages.
- Consumer group distributes processing.
- Replication helps with fault tolerance.
