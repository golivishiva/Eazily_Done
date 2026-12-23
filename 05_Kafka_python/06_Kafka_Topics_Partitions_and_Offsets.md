
# Kafka Topics, Partitions and Offsets

## 1. Introduction

Topics, partitions, and offsets are important concepts in Kafka.

They help Kafka organize messages and track consumer progress.

## 2. What Is a Topic?

A topic is a named stream where Kafka stores messages.

Example:

```text
Topic: kyc-submitted

Message 1: KYC1001 submitted
Message 2: KYC1002 submitted
Message 3: KYC1003 submitted
```

A topic can contain many messages.

## 3. What Is a Partition?

A partition divides a topic into smaller parts.

For example:

```text
Topic: kyc-submitted

Partition 0:
    KYC1001
    KYC1003

Partition 1:
    KYC1002
    KYC1004
```

Partitions help Kafka distribute data and process messages in parallel.

## 4. Why Are Partitions Needed?

Advantages:

- Support parallel processing.
- Distribute data across brokers.
- Improve scalability.
- Allow multiple consumers in a consumer group to process different partitions.

Important:
Kafka maintains message order inside a partition.

It does not guarantee one overall order across multiple partitions.

## 5. What Is an Offset?

An offset is a number that identifies a message's position inside a partition.

Example:

```text
Partition 0

Offset 0 -> KYC1001
Offset 1 -> KYC1002
Offset 2 -> KYC1003
Offset 3 -> KYC1004
```

Offsets help consumers know which messages they have already processed.

## 6. What Is a Consumer Group?

A consumer group contains one or more consumers working together.

Example:

```text
Topic: kyc-submitted
        |
    Partition 0
    Partition 1
        |
   Consumer Group
      /     \
 Consumer 1  Consumer 2
```

Kafka assigns partitions to consumers in the same group.

If a topic has two partitions and a consumer group has two consumers, each consumer can receive one partition.

If a group has more consumers than partitions, some consumers will remain idle for that topic.

## 7. What Is Replication?

Replication means keeping copies of partition data on different brokers.

Example:

```text
Partition 0

Broker 1 -> Leader
Broker 2 -> Follower
Broker 3 -> Follower
```

If a broker fails, a synchronized replica may become the new leader.

Replication improves availability and fault tolerance.

## 8. Important Kafka Commands

### Create a Topic

```bash
bin/kafka-topics.sh --create \
  --topic kyc-submitted \
  --bootstrap-server localhost:9092 \
  --partitions 3 \
  --replication-factor 1
```

For a local single-broker setup, replication factor 1 is appropriate.

### List Topics

```bash
bin/kafka-topics.sh --list \
  --bootstrap-server localhost:9092
```

### Describe a Topic

```bash
bin/kafka-topics.sh --describe \
  --topic kyc-submitted \
  --bootstrap-server localhost:9092
```

### Delete a Topic

```bash
bin/kafka-topics.sh --delete \
  --topic kyc-submitted \
  --bootstrap-server localhost:9092
```

Use the commands available in your Kafka installation. On Windows, use the corresponding `.bat` scripts or run them inside the Kafka container.

## 9. How We Can Use These Concepts in Video KYC

| Kafka Concept  | Project Example                      |
| -------------- | ------------------------------------ |
| Topic          | `kyc-submitted`                    |
| Partition      | Divides KYC submission events        |
| Offset         | Tracks consumed event positions      |
| Consumer Group | Groups document processing consumers |
| Replication    | Keeps copies of Kafka data           |

## 10. Important Points to Remember

- Topic organizes messages.
- Partition divides a topic.
- Offset identifies a message position in a partition.
- Consumer group shares partition processing.
- Replication provides additional copies.
- Message order is guaranteed within a partition.

## 11. Conclusion

Topics, partitions, offsets, consumer groups, and replication are important for understanding how Kafka stores and distributes events.

These concepts will help us design reliable event processing for the Video KYC project.
