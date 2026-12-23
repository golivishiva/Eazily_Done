
# Tool Comparison and Final Recommendations

## 1. Introduction

This document summarizes the technologies researched for the AI-Powered Video KYC System.

The goal is to select tools that are practical, maintainable, and suitable for the project's requirements.

## 2. Overall Technology Comparison

| Project Module        | Technology                    | Main Responsibility             | Decision                   |
| --------------------- | ----------------------------- | ------------------------------- | -------------------------- |
| Frontend              | React                         | User interface                  | Recommended                |
| Camera and microphone | MediaDevices API              | Access camera and microphone    | Recommended                |
| Recording             | MediaRecorder API             | Capture video and audio         | Recommended                |
| Backend               | FastAPI                       | Backend APIs                    | Recommended                |
| Image processing      | OpenCV                        | Process images and video frames | Recommended                |
| Object detection      | YOLO                          | Detect objects and faces        | Evaluate license first     |
| Liveness              | Dedicated anti-spoofing model | Detect possible spoofing        | Evaluate carefully         |
| OCR                   | PaddleOCR                     | Extract document text           | Recommended for evaluation |
| Media conversion      | FFmpeg                        | Convert and prepare media       | Optional                   |
| Media pipeline        | GStreamer                     | Advanced media pipelines        | Optional                   |
| Event streaming       | Apache Kafka                  | Service communication           | Recommended if required    |
| Python Kafka client   | confluent-kafka               | Python integration              | Recommended                |
| Database              | PostgreSQL                    | Store structured data           | Recommended                |
| File storage          | Object Storage                | Store media files               | Recommended                |
| Analytics             | Snowflake                     | Reporting and analytics         | Optional, proprietary      |

## 3. Recommended Initial Technology Stack

### Frontend

- React.js
- MediaDevices API
- MediaRecorder API

### Backend

- Python
- FastAPI

### AI Processing

- OpenCV
- Suitable face detection model
- Dedicated liveness detection model
- PaddleOCR

### Media Processing

- FFmpeg when conversion or compression is required.

### Event Communication

- Apache Kafka
- confluent-kafka Python client

### Database and Storage

- PostgreSQL
- Secure object storage

## 4. Why This Combination?

### Easy Integration

Most AI processing components can be integrated with Python.

### Separate Responsibilities

Each technology performs a specific task.

### Scalable Design

Backend services can process different tasks independently.

### Media Handling

Large files can be stored separately from application records and Kafka events.

### Maintainability

The project can be divided into frontend, backend, AI, storage, and event-processing modules.

## 5. Tools That Are Optional

Not every tool is required for the first version.

| Tool      | Reason to Keep Optional                            |
| --------- | -------------------------------------------------- |
| GStreamer | Needed mainly for advanced media pipelines         |
| Snowflake | Needed only for a separate analytics requirement   |
| FFmpeg    | Add when media conversion is required              |
| Django    | Alternative to FastAPI, not necessary alongside it |
| Tesseract | Alternative OCR engine if PaddleOCR is unsuitable  |

## 6. Important License Considerations

Open-source does not always mean that every use is unrestricted.

Before final implementation, check:

1. Software license.
2. Pretrained model license.
3. Training dataset license.
4. Third-party dependency licenses.
5. Commercial deployment requirements.

### Important Examples

- OpenCV 4.5.0 and later uses Apache 2.0.
- FastAPI uses MIT.
- PaddleOCR repository uses Apache 2.0.
- Apache Kafka uses Apache 2.0.
- PostgreSQL uses the PostgreSQL License.
- FFmpeg licensing depends on enabled components.
- GStreamer core uses LGPL, but individual plugins must be checked.
- Ultralytics YOLO uses AGPL-3.0 by default, with an Enterprise licensing option.

A project must not assume that the model license is automatically the same as the framework license.

## 7. Main Risks and Solutions

| Risk                      | Possible Solution                              |
| ------------------------- | ---------------------------------------------- |
| Poor video quality        | Validate recording quality before processing   |
| Face not detected         | Ask customer to adjust camera position         |
| Liveness model errors     | Evaluate with different presentation attacks   |
| OCR mistakes              | Validate extracted information                 |
| Kafka processing failure  | Configure retries and error handling           |
| Duplicate events          | Use unique event IDs and idempotent processing |
| Unauthorized media access | Use authentication and access controls         |
| Large media uploads       | Use secure object storage                      |

## 8. Suggested Development Order

### Phase 1 – Basic Application

- Build React login and customer forms.
- Create FastAPI backend.
- Connect PostgreSQL.

### Phase 2 – Media Capture

- Integrate camera and microphone.
- Record video and audio.
- Upload media securely.

### Phase 3 – AI Processing

- Integrate OpenCV.
- Evaluate face detection.
- Evaluate liveness detection.
- Integrate OCR.

### Phase 4 – Kafka Integration

- Set up Kafka.
- Create topics.
- Implement Python producer.
- Implement Python consumer.
- Connect processing services through events.

### Phase 5 – Final Verification

- Combine processing results.
- Store final status.
- Build the admin dashboard.
- Test the complete workflow.

## 9. Final Conclusion

The proposed stack is:

React + FastAPI + OpenCV + Dedicated Liveness Model + PaddleOCR + Apache Kafka + PostgreSQL + Secure Object Storage.

The technologies are research recommendations, not confirmed final team decisions.

The final stack should be selected after discussing implementation requirements, licensing, hardware, performance, security, and team experience.

## 10. Official References

- React: https://react.dev/
- FastAPI: https://fastapi.tiangolo.com/
- OpenCV: https://opencv.org/
- Ultralytics: https://docs.ultralytics.com/
- PaddleOCR: https://github.com/PaddlePaddle/PaddleOCR
- FFmpeg: https://ffmpeg.org/
- GStreamer: https://gstreamer.freedesktop.org/
- Apache Kafka: https://kafka.apache.org/documentation/
- confluent-kafka: https://docs.confluent.io/kafka-clients/python/current/overview.html
- PostgreSQL: https://www.postgresql.org/
