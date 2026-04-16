# Optimal Cloud Queueing in Response to Cameras Tracking Wildlife Movement
CS 513 — BYU (Winter 2026) - Ben Christofferson, Justin Strommen

## Repo Overview

This repo contains our CS 513 (Robust Control) class project.

We built a control system simulation for managing a cloud queue under varying disturbance patterns, including wildlife movement models. The implementation is in a Google Colab notebook and uses an object-oriented design to support plug-and-play experimentation and future extensions.

Generative AI (ChatGPT) was used primarily for scaffolding (e.g., plotting code and early drafts), but the final implementation required substantial manual refinement to align with our intended architecture.

Gains were tuned manually through trial and error working from the inner loop outward. Proportional gains were tuned prior to experimenting with integral then derivative gains.

## Course Info

- **Course**: CS 513 — Robust Control
- **Institution**: Brigham Young University
- **Semester**: Winter 2026
- **Instructor**: Sean Warnick
- **Teaching Assistant**: Abel Palmer

## Abstract

Optimal Cloud Queuing is an interesting and diverse problem. This text examines a unique cloud queuing model dependent on the movement of deer in the United States, and relates that to the cost efficiency of maintaining servers against a job load. A cascading loop control system is proposed. The control system is simulated in python and tested against various disturbance models of increasing complexity culminating with the deer-movement model. The final cloud queuing control system is shown to have robustness against diverse disturbances and the ability to maintain servers and queue at an acceptable efficiency.

## Key Concepts

- Cascaded (nested) control loops
- PI/PID controller design
- Disturbance modeling (constant, sinusoidal, stochastic, wildlife-inspired)
- Queue dynamics as a discrete-time system
- Feedback stability and performance trade-offs
