
# Project Demo and Explanation Flow

## Purpose

This document explains how to present the proposed project workflow to the team.

The diagrams and workflow below describe the planned system. They should not be presented as a completed working application unless the corresponding modules have actually been implemented and tested.

## Step 1: Show the Project Folder

Open the project in VS Code.

Briefly explain the folders:

- Project Overview
- Requirements and Tasks
- Architecture and Flow
- Open Source Research
- Kafka Python
- Assets and Images
- Presentation

Explain that the documentation covers the project idea, technical research, architecture and implementation plan.

## Step 2: Show the Main Project Image

Open the main Video KYC infographic from:

`06_Assets_Images/`

Explain:

- What Video KYC means.
- Why identity verification is required.
- How the customer submits information.
- Which technologies are proposed.

## Step 3: Explain the System Architecture

Show the system architecture diagram.

Explain the flow:

React Frontend
→ FastAPI Backend
→ AI Processing Services
→ Kafka Event Communication
→ PostgreSQL and Object Storage

Mention that Snowflake is optional and can be considered for analytics.

## Step 4: Explain the Customer Workflow

Explain the customer journey:

1. Login.
2. Enter customer information.
3. Capture video and audio.
4. Upload identity documents.
5. Perform face detection.
6. Perform liveness detection.
7. Extract document information using OCR.
8. Generate verification status.

## Step 5: Explain My Kafka Research

Explain these concepts:

- Kafka Producer
- Kafka Consumer
- Topic
- Broker
- Partition
- Offset
- Consumer Group

Then explain how Kafka can connect the different KYC processing services.

## Step 6: Show Python Kafka Examples

Open the Python producer and consumer examples inside:

`05_Kafka_Python/`

Explain that:

- The producer sends an event.
- Kafka stores the event in a topic.
- The consumer reads and processes the event.

If Kafka is running locally and the examples have been tested, demonstrate sending and receiving a sample KYC event.

If it has not been tested, present the code as a learning example, not as a successful live demonstration.

## Step 7: Explain the Next Development Steps

- Confirm the final technology stack.
- Finalize module responsibilities.
- Set up the frontend and backend.
- Configure Kafka locally.
- Develop individual AI services.
- Integrate all modules.
- Test security, performance and verification accuracy.

## Demo Closing

This documentation gives us a clear starting point for development.

We can now divide the work into modules and begin implementation after confirming the architecture and responsibilities.
