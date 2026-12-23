
# Kafka Producer Using Python

## 1. What Is a Producer?

A producer is a program that sends messages to a Kafka topic.

In our Video KYC project, the FastAPI backend can act as a producer.

Example:

When a customer submits a KYC application, the backend sends an event to Kafka.

## 2. Producer Workflow

1. Connect to Kafka.
2. Select a topic.
3. Create a message.
4. Send the message.
5. Confirm delivery.

## 3. Basic Producer Program

Create a file named:

`producer.py`

```python
from confluent_kafka import Producer

config = {
    "bootstrap.servers": "localhost:9092"
}

producer = Producer(config)

topic = "kyc-submitted"

producer.produce(
    topic,
    key="KYC1001",
    value="Customer submitted KYC application"
)

producer.flush()

print("Message sent successfully")
```

## 4. Explanation

### Producer

```python
producer = Producer(config)
```

Creates a Kafka producer.

### Bootstrap Server

```python
"bootstrap.servers": "localhost:9092"
```

Specifies the Kafka broker address.

### Topic

```python
topic = "kyc-submitted"
```

Specifies where the event should be published.

### Produce

```python
producer.produce(...)
```

Sends a message to Kafka asynchronously.

### Flush

```python
producer.flush()
```

Waits for outstanding messages to be delivered or fail.

## 5. Producer with JSON Data

In real applications, events usually contain structured information.

Example:

```python
import json
from confluent_kafka import Producer

producer = Producer({
    "bootstrap.servers": "localhost:9092"
})

event = {
    "application_id": "KYC1001",
    "event_type": "kyc-submitted",
    "status": "SUBMITTED"
}

producer.produce(
    "kyc-submitted",
    key=event["application_id"],
    value=json.dumps(event)
)

producer.flush()

print("KYC event published")
```

## 6. Producer with Delivery Callback

A delivery callback helps identify whether a message was delivered successfully.

```python
import json
from confluent_kafka import Producer

def delivery_report(error, message):
    if error is not None:
        print("Delivery failed:", error)
    else:
        print(
            "Delivered to:",
            message.topic(),
            "Partition:",
            message.partition()
        )

producer = Producer({
    "bootstrap.servers": "localhost:9092"
})

event = {
    "application_id": "KYC1002",
    "event_type": "kyc-submitted"
}

producer.produce(
    "kyc-submitted",
    key=event["application_id"],
    value=json.dumps(event),
    callback=delivery_report
)

producer.flush()
```

## 7. Example in Our Video KYC Project

When a customer submits an application:

```json
{
  "application_id": "KYC1001",
  "event_type": "kyc-submitted",
  "status": "SUBMITTED"
}
```

The producer sends this event to the `kyc-submitted` topic.

A document processing or workflow service can consume it.

## 8. Important Points

- Producer sends messages.
- `produce()` publishes a message asynchronously.
- `flush()` waits for pending messages.
- JSON can be used for structured event data.
- Delivery callbacks help identify success or failure.
- A message key can help related events go to the same partition.

## 9. Expected Output

```text
Delivered to: kyc-submitted Partition: 0
```

The exact partition number can vary.

## 10. Practice

1. Create `producer.py`.
2. Run Kafka.
3. Run the producer.
4. Change the application ID.
5. Send multiple messages.
6. Observe the delivery results.
