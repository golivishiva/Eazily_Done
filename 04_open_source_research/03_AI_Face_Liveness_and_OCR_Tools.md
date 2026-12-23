
# AI Face Detection, Liveness Detection and OCR Research

## 1. Introduction

AI is one of the most important parts of the Video KYC System.

The system needs to:

- Detect a customer's face.
- Check whether the face appears to be physically present.
- Extract text from identity documents.
- Support the overall verification process.

These tasks require different technologies. One model should not be assumed to perform all of them.

## 2. Face Detection

### OpenCV

**Purpose:** Basic face and image processing.

**Advantages:**

- Easy to use with Python.
- Provides image-processing functions.
- Can work with traditional and deep-learning-based detection methods.

**Disadvantages:**

- Basic face detection does not verify identity.
- Accuracy depends on the selected detection method.

**License:** Apache 2.0 for OpenCV 4.5.0 and later.

### YOLO

**Purpose:** Object detection, including face detection when an appropriate face model is used.

**Where we use it:**

- Detect faces in video frames.
- Identify the location of faces.
- Check whether a face is visible in a frame.

**Advantages:**

- Fast object detection.
- Suitable for video frame analysis.
- Can be trained or fine-tuned for specific detection tasks.

**Disadvantages:**

- Requires a suitable model and testing.
- Face detection is not the same as face recognition.
- YOLO alone does not establish liveness.
- Ultralytics licensing must be checked before commercial or closed-source deployment.

**License:** Ultralytics YOLO uses AGPL-3.0 by default, with an Enterprise licensing option. Check the current terms before selecting it.

Official links:

- https://docs.ultralytics.com/
- https://www.ultralytics.com/license

## 3. Liveness Detection

### What is Liveness Detection?

Liveness detection checks whether a face presented to the camera appears to be a real person rather than a spoofing attempt.

Possible presentation attacks include:

- Printed photographs.
- Photos displayed on another screen.
- Recorded videos.
- Other artificial face presentations.

### Silent-Face-Anti-Spoofing

**Purpose:** Research implementation for face anti-spoofing.

**Advantages:**

- Provides an example of a face anti-spoofing approach.
- Includes model and implementation material.
- Can be studied for a proof of concept.

**Disadvantages:**

- Must be tested with our own camera and recording conditions.
- Performance on one dataset does not guarantee real-world reliability.
- Must not be assumed to provide production-level security.
- Model weights and datasets must be checked separately.

**Repository license:** Apache 2.0 is listed in the repository. Check all model and dataset terms separately.

Repository:
https://github.com/minivision-ai/Silent-Face-Anti-Spoofing

### Important: YOLO vs Liveness Detection

| YOLO                              | Liveness Detection                                |
| --------------------------------- | ------------------------------------------------- |
| Detects objects or faces          | Checks for possible face spoofing                 |
| Finds face location               | Analyzes whether the face presentation is genuine |
| Useful for frame analysis         | Requires a dedicated anti-spoofing method         |
| Not sufficient alone for liveness | Must be evaluated against realistic attacks       |

**Recommendation:** Use a face detector together with a separately evaluated liveness model. Consider challenge-response checks as an additional layer.

## 4. OCR – Optical Character Recognition

### What is OCR?

OCR extracts text from images and scanned documents.

In our project, OCR can help extract information from accepted identity documents.

### PaddleOCR

**Purpose:** Extract text from images and documents.

**Advantages:**

- Supports multiple languages.
- Provides text detection and recognition.
- Has Python integration.
- Useful for document-processing workflows.

**Disadvantages:**

- Poor-quality images can reduce accuracy.
- Extracted text must be validated.
- OCR does not prove that a document is genuine.

**License:** Apache 2.0 for the project repository. Check model and dependency terms before deployment.

**Recommendation:** Recommended for evaluation in our document OCR module.

Official repository:
https://github.com/PaddlePaddle/PaddleOCR

### Tesseract OCR

**Purpose:** Open-source OCR engine.

**Advantages:**

- Established OCR tool.
- Supports multiple languages.
- Can be integrated with Python.
- Useful for straightforward text extraction.

**Disadvantages:**

- Image quality and layout affect results.
- Complex document layouts may require extra processing.
- Does not verify document authenticity.

**License:** Apache 2.0 for the main project code.

Repository:
https://github.com/tesseract-ocr/tesseract

## 5. OCR Comparison

| Feature            | PaddleOCR                             | Tesseract                 |
| ------------------ | ------------------------------------- | ------------------------- |
| Text extraction    | Yes                                   | Yes                       |
| Python integration | Yes                                   | Yes                       |
| Multiple languages | Yes                                   | Yes                       |
| Complex layouts    | Offers document-oriented capabilities | May need extra processing |
| Recommendation     | Primary candidate to evaluate         | Alternative               |

## 6. Recommended AI Tools

| Module           | Proposed Tool                 | Purpose                     |
| ---------------- | ----------------------------- | --------------------------- |
| Face detection   | OpenCV + suitable detector    | Detect faces                |
| Object detection | YOLO, subject to licensing    | Detect objects and faces    |
| Liveness         | Dedicated anti-spoofing model | Detect possible spoofing    |
| OCR              | PaddleOCR                     | Extract document text       |
| OCR alternative  | Tesseract                     | Alternative text extraction |

## 7. Important Security Considerations

- Face detection is not identity verification.
- OCR output is not proof of document authenticity.
- Liveness models can make mistakes.
- Evaluate false acceptance and false rejection rates.
- Test across different lighting, cameras, skin tones, and devices.
- Send uncertain cases for manual review.
- Do not use real customer identity documents for experiments without proper authorization and safeguards.

## 8. Final Recommendation

For the initial project:

1. Use OpenCV for image and video preparation.
2. Evaluate a suitable face detection model.
3. Evaluate a dedicated liveness detection model separately.
4. Test PaddleOCR for document text extraction.
5. Keep manual review for uncertain verification cases.

## 9. References

- https://opencv.org/
- https://docs.ultralytics.com/
- https://www.ultralytics.com/license
- https://github.com/minivision-ai/Silent-Face-Anti-Spoofing
- https://github.com/PaddlePaddle/PaddleOCR
- https://github.com/tesseract-ocr/tesseract
