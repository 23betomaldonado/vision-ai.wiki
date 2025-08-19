# Vision-Ai

Started on 08/17/2025

## Summary

Vision AI is a personal project exploring computer vision using an Agile approach.
The system will recognize objects, brands, and colors in real-time, with future support for facial recognition.

Example Goal: If a Coca-Cola bottle is placed in front of the camera, the system should classify it as "Coca-Cola."

This project is structured to show:

- AI/ML pipeline development

- Agile project management (sprints, backlog, deliverables)

- Portfolio-ready documentation
--

## Background

- Motivation: Combine software engineering + AI while practicing Agile.

- Design: Modular system (object detection, color recognition, facial recognition).

- Tools: Python, OpenCV, YOLO, scikit-learn, TensorFlow/PyTorch.

- Inspiration: Vision APIs (Google/Amazon) but built from scratch for learning.

## Objectives
### In Scope

- Real-time object detection (YOLO + webcam)

- Brand/logo recognition

- Color detection

- Facial recognition (basic known faces)

### Out of Scope (for now)

- Cloud deployment

- Production scalability

- Multi-user support

- Agile Approach

We will use Scrum with 1–2 week sprints. Work is tracked in backlog.md
.

Steps

Define user stories in backlog

Develop features in short sprints

Test + integrate modules (vision_ai.py)

Review + adapt in next sprint

Solution Concepts

Pre-trained YOLO for object detection

OpenCV for webcam + color detection

Small dataset for facial recognition

Performance Analysis

FPS (frame rate) for real-time use

Accuracy benchmarks (logo/brand recognition)

Unit tests for helper functions

Project Management

Duration: Open-ended, managed in sprints

Milestones:

Sprint 1 → Webcam + YOLO pipeline

Sprint 2 → Color + brand recognition

Sprint 3 → Facial recognition prototype

Sprint 4 → Refined pipeline + documentation

Task Tracking:

Backlog items in docs/backlog.md

GitHub Issues for sprint tasks

Updates posted at sprint end

Deliverables

Iteration 1: Object detection (YOLO + webcam)

Iteration 2: Color + brand recognition

Iteration 3: Facial recognition

Iteration 4: Final integrated pipeline + polished docs