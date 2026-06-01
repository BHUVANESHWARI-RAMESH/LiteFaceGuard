# LiteFaceGuard

## Secure Offline Facial Recognition and Dynamic Liveness Detection System for Remote Workforce Authentication

### Hackathon 7.0 Submission

---

## Overview

LiteFaceGuard is a lightweight, fully offline facial recognition and dynamic liveness detection system designed for secure workforce authentication in remote and low-connectivity environments.

The solution enables real-time identity verification using on-device edge AI without requiring internet access. Authentication records are stored securely on the device and synchronized with AWS cloud infrastructure when network connectivity becomes available.

The system is designed to integrate seamlessly with React Native applications and operate efficiently on standard Android and iOS devices.

---

## Problem Statement

Organizations operating in remote areas often face difficulties in verifying field personnel due to unreliable network connectivity.

Traditional cloud-based authentication systems become ineffective in zero-network zones, creating operational and security challenges.

LiteFaceGuard addresses this challenge through an offline-first architecture that combines facial recognition, liveness detection, secure storage, and intelligent cloud synchronization.

---

## Key Features

### Offline Facial Recognition

* On-device identity verification
* No internet dependency
* Fast authentication

### Dynamic Liveness Detection

* Blink detection
* Smile detection
* Head-turn verification
* Anti-spoofing protection

### Adaptive Lighting Engine

* Brightness normalization
* Contrast enhancement
* Improved outdoor performance

### Privacy-Preserving Authentication

* Encrypted facial embeddings
* No storage of raw facial images

### Intelligent Offline Sync

* Local record storage
* Automatic AWS synchronization
* Secure local data purge after successful upload

### Cross-Platform Support

* Android
* iOS
* React Native compatible

---

## System Architecture

Camera Input

↓
Face Detection (MediaPipe)

↓
Adaptive Lighting Correction

↓
Face Alignment

↓
Dynamic Liveness Verification

↓
MobileFaceNet Feature Extraction

↓
Facial Embedding Matching

↓
Authentication Decision

↓
Encrypted SQLite Storage

↓
AWS Synchronization

↓
Secure Local Purge

---

## Technology Stack

### Mobile Development

* React Native
* TypeScript

### Artificial Intelligence

* MediaPipe Face Detection
* MediaPipe Face Mesh
* MobileFaceNet
* TensorFlow Lite
* OpenCV

### Storage

* SQLite
* AES-256 Encryption

### Cloud Services

* AWS API Gateway
* AWS Lambda
* AWS DynamoDB

---

## Security Features

* AES-256 encrypted local storage
* TLS-secured cloud communication
* Dynamic challenge-response verification
* Confidence-based authentication
* Secure synchronization workflow

---

## Target Performance

| Metric               | Target          |
| -------------------- | --------------- |
| Recognition Accuracy | >95%            |
| Authentication Time  | <1 Second       |
| Model Size           | <20 MB          |
| RAM Requirement      | ≥3 GB           |
| Platform Support     | Android & iOS   |
| Offline Capability   | Fully Supported |

---

## Project Structure

```text
LiteFaceGuard/
│
├── docs/
│   ├── Proposal.pdf
│   ├── Architecture_Diagram.png
│
├── mobile-app/
│   ├── React Native Source Code
│
├── ai-model/
│   ├── MobileFaceNet
│   ├── TensorFlow Lite Model
│
├── backend/
│   ├── AWS Sync Services
│
└── README.md
```

---

## Implementation Roadmap

### Phase 1

Requirement Analysis & Research

### Phase 2

Face Detection & Recognition Development

### Phase 3

Liveness Detection Module

### Phase 4

React Native Integration

### Phase 5

Offline Database & Sync Engine

### Phase 6

Testing & Performance Optimization

### Phase 7

Final Demonstration

---

## Expected Impact

LiteFaceGuard provides a secure, scalable, and practical solution for workforce authentication in remote environments.

Benefits include:

* Reduced attendance fraud
* Improved workforce accountability
* Reliable offline operation
* Enhanced biometric privacy
* Seamless cloud synchronization

---

## Team Information

**Team Name:** LiteFaceGuard

**Team Leader:** Bhuvaneshwari R

**Institution:** Kongu Engineering College

**Department:** Computer Science and Engineering (CSE)

**Hackathon:** Hackathon 7.0

---

## License

This project is intended for educational and hackathon demonstration purposes and utilizes open-source technologies in accordance with Hackathon 7.0 requirements.
