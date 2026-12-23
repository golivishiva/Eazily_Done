
# Video and Image Processing Tools Research

## 1. Introduction

Video KYC requires capturing, reading, processing, and analyzing video and image data.

This document compares tools that can help with video and image processing.

## 2. OpenCV

**Purpose:** Image and video processing.

**Where we use it:**

- Read video frames.
- Resize images.
- Convert color formats.
- Extract frames from videos.
- Prepare images for AI models.
- Perform basic image operations.

**Advantages:**

- Widely used in computer vision.
- Supports Python and C++.
- Provides many image-processing functions.
- Can work with video files and cameras.

**Disadvantages:**

- Does not provide complete KYC verification.
- Does not automatically prove that a person is real.
- Some advanced AI tasks require separate models.

**License:** Apache 2.0 for OpenCV 4.5.0 and later.

**Recommendation:** Recommended as the basic image and video processing library.

Official link:
https://opencv.org/

License:
https://opencv.org/license/

## 3. FFmpeg

**Purpose:** Audio and video processing.

**Where we use it:**

- Convert video formats.
- Extract audio.
- Compress videos.
- Read media information.
- Prepare recordings for processing.

**Advantages:**

- Supports many media formats.
- Powerful command-line tools.
- Useful for media conversion and compression.
- Can process audio and video.

**Disadvantages:**

- Commands can be difficult for beginners.
- Build configuration affects licensing.
- Codec and patent considerations may apply.

**License:** LGPL 2.1 or later by default, with optional GPL components. The exact build must be checked.

**Recommendation:** Useful for media conversion and preparation.

Official link:
https://ffmpeg.org/

License details:
https://ffmpeg.org/legal.html

## 4. GStreamer

**Purpose:** Build audio and video processing pipelines.

**Where we use it:**

- Real-time media pipelines.
- Audio/video streaming.
- Media capture and processing.
- Advanced media integration.

**Advantages:**

- Supports complex media pipelines.
- Modular plugin architecture.
- Supports multiple operating systems.
- Supports Python bindings.

**Disadvantages:**

- More complex to learn.
- Plugin selection and configuration require attention.
- Some plugins have additional licensing considerations.

**License:** Core and official components generally use LGPL 2.1; check individual plugins.

**Recommendation:** Optional. Consider it if the project needs advanced real-time media pipelines.

Official link:
https://gstreamer.freedesktop.org/

## 5. Comparison

| Tool      | Main Purpose               | Advantages                    | Limitations                           |
| --------- | -------------------------- | ----------------------------- | ------------------------------------- |
| OpenCV    | Image and video processing | Easy Python integration       | Not a complete AI verification system |
| FFmpeg    | Media conversion           | Supports many formats         | Licensing depends on build            |
| GStreamer | Media pipelines            | Flexible real-time processing | More complex                          |

## 6. Recommended Tools for Our Project

### Initial Version

- OpenCV for frame extraction and image processing.
- FFmpeg for media conversion when needed.

### Future Improvements

- GStreamer if advanced streaming or real-time media pipelines are required.

## 7. Important Note

We do not need to install every media framework.

Start with OpenCV and add FFmpeg only where required. Avoid adding GStreamer unless the project needs its advanced pipeline capabilities.

## 8. References

- https://opencv.org/
- https://ffmpeg.org/
- https://gstreamer.freedesktop.org/
