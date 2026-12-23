
# Kafka Consumer Using Python

## 1. What Is a Consumer?

A consumer is an application that reads messages from a Kafka topic.

In our Video KYC project, a document processing service can act as a consumer.

It receives KYC submission events and starts processing the related application.

## 2. Consumer Workflow

1. Connect to Kafka.
2. Subscribe to a topic.
3. Poll for messages.
4. Read the message.
5. Process the event.
6. Commit the offset after successful processing.

## 3. Basic Consumer Program

Create a file named:

`consumer.py`

```python
from confluent_kafka import Consumer

config = {
    "bootstrap.servers": "localhost:9092",
    "group.id": "kyc-consumer-group",
    "auto.offset.reset": "earliest"
}

consumer = Consumer(config)

consumer.subscribe(["kyc-submitted"])

print("Waiting for messages...")

try:
    while True:
        message = consumer.poll(1.0)

        if message is None:
            continue

        if message.error():
            print("Consumer error:", message.error())
            continue

        print("Received:", message.value().decode("utf-8"))

finally:
    consumer.close()
```

## 4. Explanation

### Consumer

```python
consumer = Consumer(config)
```

Creates a Kafka consumer.

### Group ID

```python
"group.id": "kyc-consumer-group"
```

Identifies the consumer group.

### Subscribe

```python
consumer.subscribe(["kyc-submitted"])
```

Subscribes to the required topic.

### Poll

```python
message = consumer.poll(1.0)
```

Waits for a message for up to one second.

### Decode

```python
message.value().decode("utf-8")
```

Converts message bytes into readable text.

### Close

```python
consumer.close()
```

Closes the consumer and releases its resources.

## 5. Consumer with JSON Data

Use this version when the producer sends JSON messages.

```python
import json
from confluent_kafka import Consumer

consumer = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "kyc-document-group",
    "auto.offset.reset": "earliest"
})

consumer.subscribe(["kyc-submitted"])

try:
    while True:
        message = consumer.poll(1.0)

        if message is None:
            continue

        if message.error():
            print("Error:", message.error())
            continue

        event = json.loads(message.value().decode("utf-8"))

        print("Application ID:", event["application_id"])
        print("Event Type:", event["event_type"])

finally:
    consumer.close()
```

## 6. Automatic Offset Commit

The basic example uses the default automatic offset commit behavior.

For a production workflow, automatic commits may mark a message as consumed before processing has completed.

A safer starting approach is to disable automatic commits and commit only after successful processing.

Example:

```python
from confluent_kafka import Consumer

consumer = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "kyc-processing-group",
    "auto.offset.reset": "earliest",
    "enable.auto.commit": False
})

consumer.subscribe(["kyc-submitted"])

try:
    while True:
        message = consumer.poll(1.0)

        if message is None:
            continue

        if message.error():
            print("Error:", message.error())
            continue

        try:
            data = message.value().decode("utf-8")

            print("Processing:", data)

            # Perform successful application processing here.

            consumer.commit(
                message=message,
                asynchronous=False
            )

        except Exception as error:
            print("Processing failed:", error)

finally:
    consumer.close()
```

Note: This is a basic example. Production systems also need retry handling, duplicate protection, and a plan for messages that repeatedly fail.

## 7. Example in Our Project

When the producer sends:

```json
{
  "application_id": "KYC1001",
  "event_type": "kyc-submitted",
  "status": "SUBMITTED"
}
```

The consumer receives the event and can start the next processing task.

## 8. Important Points

- Consumer reads messages.
- Consumer subscribes to topics.
- `poll()` retrieves messages.
- `group.id` identifies a consumer group.
- Offsets track consumer progress.
- Commit offsets after successful processing when using manual commits.

## 9. Practice

1. Start Kafka.
2. Run `consumer.py` in one terminal.
3. Run `producer.py` in another terminal.
4. Send a message.
5. Observe the message received by the consumer.
6. Stop and restart the consumer to understand offset behavior.
