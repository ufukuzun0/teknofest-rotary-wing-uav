# TEKNOFEST Rotary-Wing Autonomous UAV

An autonomous rotary-wing UAV project developed for the TEKNOFEST competition, bringing together onboard perception, mission execution, and vehicle integration in a compact aerial robotics system.

> Due to competition confidentiality and intellectual property considerations, the source code is not publicly available.

## Project overview

The project explores how an aerial robotics platform can combine visual target perception with autonomous mission workflows. It was designed around a companion-computer architecture, with perception and mission software working alongside a flight controller.

The work covers three broad mission concepts: structured flight, visual search with a payload task, and a pickup-and-delivery sequence. The public description intentionally stays at a high level to protect competition work and implementation details.

## Technology

- **Python** for onboard application and integration software
- **OpenCV** for camera-based image processing
- **TensorFlow Lite and Edge TPU** as an edge-inference technology path for visual perception
- **MAVLink** for communication with the flight controller
- **Raspberry Pi** companion-computer platform integrated with a **Pixhawk-compatible** flight controller

These technologies describe the project direction and platform. They do not imply that every component was used in every competition run.

## My contribution

I contributed to the project's supporting software layer, including reusable computer-vision geometry utilities, structured logging, telemetry and image streaming support, and tests for these components. This work helped connect perception outputs with the broader mission system and made the software easier to inspect and troubleshoot.

## Competition

Developed for the **TEKNOFEST Rotary-Wing UAV competition**.

**Team result:** [Add a verified placement, award, or finalist status if applicable and approved for public sharing.]

## Project media

Add only photos, diagrams, or video stills that are approved for public release. Check that imagery does not reveal restricted competition details, private information, or sensitive hardware and configuration data.

<!-- Approved media examples:
![UAV platform](media/uav-platform.jpg)
![Competition demonstration](media/competition-demo.jpg)
-->

## Notes

This repository is a project overview for portfolio purposes. It does not contain flight software, model files, deployment or configuration files, or the original development history. No source code or competition-sensitive implementation details are provided here.

---

**Project:** TEKNOFEST Rotary-Wing Autonomous UAV  
**Focus:** Aerial robotics · Computer vision · Autonomous systems · Embedded integration
