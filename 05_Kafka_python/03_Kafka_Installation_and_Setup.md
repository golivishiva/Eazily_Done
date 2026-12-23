
# Kafka Installation and Setup

## 1. Introduction

Before writing Python Kafka programs, we need a running Kafka broker.

We will use:

- Apache Kafka
- Python
- confluent-kafka Python library

## 2. Requirements

Install or prepare:

1. Python 3.
2. Visual Studio Code.
3. Docker Desktop (recommended for a simple local setup).
4. Python extension in VS Code.

Check Python:

```bash
python --version
```

Check Docker:

```bash
docker --version
```

## 3. Start Kafka Locally

For a beginner, Docker is a convenient way to run Kafka locally.

Open the official Kafka Quickstart and follow its current Docker setup instructions:

https://kafka.apache.org/quickstart

Use the official Apache Kafka image and the setup instructions for the Kafka version you choose.

After starting Kafka, check that the broker is running.

The examples in the remaining files assume:

```text
Bootstrap server: localhost:9092
```

Your actual address may differ depending on the Docker configuration.

## 4. Create a Python Project

Create a folder:

```text
Kafka_Python_Practice
```

Open it in VS Code.

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

## 5. Install Kafka Python Library

Run:

```bash
pip install confluent-kafka
```

Check the installation:

```bash
pip show confluent-kafka
```

## 6. Create a Topic

Create a topic named:

```text
kyc-submitted
```

Use the Kafka topic command from the Kafka installation:

```bash
bin/kafka-topics.sh --create \
  --topic kyc-submitted \
  --bootstrap-server localhost:9092
```

On Windows, the script may be available as a `.bat` file inside the Kafka `bin\windows` folder.

For Docker-based setups, execute the Kafka CLI inside the running Kafka container or use the method shown in the official Quickstart.

## 7. List Topics

```bash
bin/kafka-topics.sh --list \
  --bootstrap-server localhost:9092
```

## 8. Check Topic Details

```bash
bin/kafka-topics.sh --describe \
  --topic kyc-submitted \
  --bootstrap-server localhost:9092
```

This command displays partition and replication information.

## 9. Project Folder Structure

Create the following files:

```text
Kafka_Python_Practice/
│
├── venv/
├── producer.py
├── consumer.py
├── requirements.txt
└── README.md
```

Add this to `requirements.txt`:

```text
confluent-kafka
```

## 10. Common Setup Problems

### Problem 1: Connection refused

Possible reason:

- Kafka broker is not running.
- Incorrect bootstrap server.
- Docker port is not exposed.

Solution:

- Check the broker status.
- Check the configured listener and port.

### Problem 2: Module not found

Possible reason:

- Python library is not installed in the active environment.

Solution:

```bash
pip install confluent-kafka
```

### Problem 3: Topic does not exist

Possible reason:

- Topic has not been created.
- Wrong topic name.

Solution:

- List available topics.
- Create the required topic.

## 11. Important Note

Kafka must be running before the Python producer and consumer can communicate with it.

Official references:

- https://kafka.apache.org/quickstart
- https://docs.confluent.io/kafka-clients/python/current/overview.html
