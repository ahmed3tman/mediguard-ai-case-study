<div align="center">

<h1>MediGuard AI</h1>

<h3>AI cardiac monitoring: a mobile app paired with custom IoT hardware</h3>

<p>
  <img src="https://img.shields.io/badge/Award-Digitopia%202025%20winner-C9A227?style=for-the-badge" alt="Award" /> <img src="https://img.shields.io/badge/Patent-Filed%20EG/P/2025/1073-4B5563?style=for-the-badge" alt="Patent" /> <img src="https://img.shields.io/badge/Stack-Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=FFFFFF" alt="Stack" /> <img src="https://img.shields.io/badge/Stack-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=000000" alt="Stack" /> <img src="https://img.shields.io/badge/Stack-AI%20+%20IoT-6E40C9?style=for-the-badge" alt="Stack" />
</p>

<p align="center"><img src="screenshots/01.webp" height="340" alt="MediGuard AI app screenshot" /></p>

<p>
  <a href="https://ahmed3tman.github.io/mediguardai_website/"><img src="https://img.shields.io/badge/Website-Visit-F37B19?style=for-the-badge&logo=firefox-browser&logoColor=FFFFFF" alt="Website" /></a> <a href="https://testflight.apple.com/join/UtDD3DmC"><img src="https://img.shields.io/badge/TestFlight-Join%20beta-0D96F6?style=for-the-badge&logo=apple&logoColor=FFFFFF" alt="TestFlight" /></a>
</p>

</div>

---


## Overview

MediGuard AI is a cardiac monitoring system: a wearable acquisition unit built on custom hardware, and a mobile app that reads live vitals, shows them to the patient and the clinician, and runs analysis on the stream instead of waiting for a scheduled check-up. It began as my biomedical engineering project and became a filed patent and a national competition win.

| | |
|:--|:--|
| **What it is** | Wearable cardiac monitoring + companion mobile app + cloud analytics |
| **My role** | All software: Flutter app, AI integration, Firebase backend (the graduation team built the IoT hardware) |
| **Stack** | Flutter · Firebase · applied AI · IoT integration |
| **Recognition** | Winner, Digitopia 2025 National Competition (Egypt MCIT) |
| **Patent** | Filed, EG/P/2025/1073 |
| **Status** | Beta through TestFlight; website live |

## Why it exists

The project starts from a clinical constraint: a cardiac event that happens outside the clinic is only recorded if the patient is wearing something at that moment. So the system needed hardware a patient would keep on, and software that can surface the segment worth attention without a cardiologist watching the signal live.

## What I built

I led the software: the mobile app, the integration with the custom acquisition hardware, the AI pipeline that turns the signal into an event worth flagging, the Firebase backend that stores and serves the recordings, and the project website. The IoT hardware was built by the graduation team; the patent covers the system.

## Features

- **Live vitals.** Streamed readings from the wearable shown as they arrive.
- **Event detection.** The AI layer flags segments worth clinical attention instead of surfacing raw noise.
- **Patient and clinician views.** The same record, read at the level each side needs.
- **Cloud record.** Recordings stored and retrievable for review, not just live.
- **Wearable integration.** Direct pairing with the custom acquisition unit.

## Screenshots

<p align="center">
  <img src="screenshots/02.webp" height="400" alt="MediGuard AI screen 2" />
</p>

## Status

Patent filed and the project is in beta through TestFlight. The website carries the project overview and the award.

## Source code

The source code for this product is private. This repository is a case study: it documents the product as it exists publicly and the part I built. It does not contain or grant access to the private source.

---

<p align="center">
  <sub>Built by <b>Ahmed Etman</b> · <a href="https://3tman.vercel.app">Portfolio</a> · <a href="https://github.com/ahmed3tman">GitHub</a></sub>
</p>
