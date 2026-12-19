![Header](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=250&section=header&text=La%20Nhat%20Hy&fontSize=80&animation=fadeIn&fontAlignY=35&desc=Embedded%20%7C%20AI%20%7C%20Multimedia&descAlignY=55&descSize=25)

<p align="center">
  <a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=25&pause=1000&color=2E91E0&center=true&vCenter=true&width=600&lines=Making+tiny+chips+do+big+things.;From+registers+to+neural+nets.;Real+hardware.+Real+bugs.+Real+numbers.;printf()+is+still+my+favorite+debugger." alt="Typing SVG" /></a>
</p>

---

### 🚀 About Me
**I bridge the gap between Hardware and Intelligence.**
Embedded Software Engineer with 4 years across IP-camera firmware, automotive Linux, wearables and edge AI. I build and harden **C/C++** systems on **ARM Linux** and **Zephyr RTOS**: real-time media pipelines (WebRTC, RTSP, Opus), embedded web security, and **NPU-accelerated video analytics**. I root-cause field failures on real hardware and back each result with a measurement.

<p align="left"> 
  <img src="https://komarev.com/ghpvc/?username=LahyUS&label=Profile%20Views&color=0e75b6&style=flat" alt="Profile Views" /> 
</p>

- 🔭 I’m currently working on **Edge Video Analytics on NPUs**, **Wearable Firmware (Zephyr RTOS)** and **IP Camera Firmware & Security**.
- 🌱 I’m currently exploring **Applied AI in Embedded Systems** and **Full-Stack Development**.
- 💬 Ask me about **Embedded C, IoT Protocols, and Multimedia Pipelines**.

---

### 🛠️ Tech Stack & Arsenal

| Core Languages | Embedded & System | DevOps & Tools | Protocols | AI & Data |
| :--- | :--- | :--- | :--- | :--- |
| ![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white) <br> ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=c%2B%2B&logoColor=white) <br> ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) | ![ARM Linux](https://img.shields.io/badge/ARM_Linux-FCC624?style=flat&logo=linux&logoColor=black) <br> ![Buildroot](https://img.shields.io/badge/Buildroot-292D3E?style=flat&logo=buildroot&logoColor=white) <br> ![Zephyr](https://img.shields.io/badge/Zephyr_RTOS-7929D2?style=flat&logo=zephyrproject&logoColor=white) <br> ![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat&logo=ffmpeg&logoColor=white) | ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat&logo=cmake&logoColor=white) <br> ![Make](https://img.shields.io/badge/GNU_Make-A42E2B?style=flat&logo=gnu&logoColor=white) <br> ![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white) | ![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat&logo=webrtc&logoColor=white) <br> ![MQTT](https://img.shields.io/badge/MQTT-3C5280?style=flat&logo=mqtt&logoColor=white) <br> ![ONVIF](https://img.shields.io/badge/ONVIF-4B4B4B?style=flat&logo=camera&logoColor=white) <br> ![SSL](https://img.shields.io/badge/OpenSSL-721412?style=flat&logo=openssl&logoColor=white) | ![HuggingFace](https://img.shields.io/badge/-HuggingFace-FDEE21?style=flat&logo=HuggingFace&logoColor=black) <br> ![Computer Vision](https://img.shields.io/badge/Computer_Vision-5C5C5C?style=flat&logo=opencv&logoColor=white) <br> ![NPU](https://img.shields.io/badge/Edge_AI-RKNN_NPU-gray?style=flat) <br> ![PaddleOCR](https://img.shields.io/badge/PaddleOCR-000000?style=flat&logo=paddlepaddle&logoColor=white) |

---

### ⚡ Things I've Built

*Sorted from the wildest to the simplest. Most of the work is closed source, so these are write-ups, not repo links.*

#### 1. 👁️ Edge Video Analytics Platform
> ![Status](https://img.shields.io/badge/Status-Active_Development-success) ![New](https://img.shields.io/badge/NEW-2026-ff00ff) ![Solo](https://img.shields.io/badge/Solo_Developer-red) ![Work](https://img.shields.io/badge/Work-0e75b6)
>
> 🛠️ **Stack**: ![C++17](https://img.shields.io/badge/-C%2B%2B17-00599C?logo=c%2B%2B&logoColor=white) ![RKNN NPU](https://img.shields.io/badge/-RKNN_NPU-gray) ![ONNX Runtime](https://img.shields.io/badge/-ONNX_Runtime-005CED?logo=onnx&logoColor=white) ![SQLite](https://img.shields.io/badge/-SQLite-003B57?logo=sqlite&logoColor=white) ![CMake](https://img.shields.io/badge/-CMake-064F8C?logo=cmake&logoColor=white)
>
> 📝 Plugin-based detection, tracking, attribute and licence-plate pipeline, designed for three hardware tiers, from an RK3576 NPU board down to a 64 MB camera SoC. Zero-copy decode → NPU path, both NPU cores in parallel, rules on track positions, Apache-2.0 model profiles, a live web dashboard and appearance search.
>
> 📈 **44.5–47.6 fps at 720p** on the RK3576 · **2.1×** throughput from dual NPU cores · plate exact match **72.4% → 93.9%** · track breaks halved · 602 deploy tests, ThreadSanitizer clean.

---

#### 2. ⌚ Wearable LED & BLE Control Stack
> ![Status](https://img.shields.io/badge/Status-Active_Development-success) ![New](https://img.shields.io/badge/NEW-2026-ff00ff) ![Work](https://img.shields.io/badge/Work-0e75b6)
>
> 🛠️ **Stack**: ![C](https://img.shields.io/badge/-C-00599C?logo=c&logoColor=white) ![Zephyr RTOS](https://img.shields.io/badge/-Zephyr_RTOS-7929D2?logo=zephyrproject&logoColor=white) ![BLE](https://img.shields.io/badge/-BLE-0082FC?logo=bluetooth&logoColor=white) ![MicroPython](https://img.shields.io/badge/-MicroPython-2B2728?logo=micropython&logoColor=white)
>
> 📝 End-to-end strap LED control for a smartwatch: WS2812 driver over SPI, a HAL with a 20 ms keyframe effect engine and a shell, a BLE message path from the phone, and UI scene integration. Also scoped 6-axis IMU gesture control.
>
> 📈 Built end to end in **6 days** · hardware check **23/23 PASS** · effect-engine host tests 81/81.

---

#### 3. 🔐 Embedded Web Server & Auth Hardening
> ![Status](https://img.shields.io/badge/Status-Delivered-success) ![New](https://img.shields.io/badge/NEW-2026-ff00ff) ![Work](https://img.shields.io/badge/Work-0e75b6)
>
> 🛠️ **Stack**: ![C](https://img.shields.io/badge/-C-00599C?logo=c&logoColor=white) ![CivetWeb](https://img.shields.io/badge/-CivetWeb-gray) ![TLS](https://img.shields.io/badge/-TLS-721412?logo=openssl&logoColor=white) ![SQLite](https://img.shields.io/badge/-SQLite-003B57?logo=sqlite&logoColor=white)
>
> 📝 Per-user authentication for an IP camera's web UI and all 14 CGI handlers: Digest + session auth with nonce-replay protection, brute-force lockout and an audit log. Migrated the web stack to CivetWeb with TLS and one auth path, ended a thread-starvation deadlock, and fixed a field "database is locked" error in the users DB.
>
> 📈 Field lockout behind NVRs fixed (~24 h field run with no restarts) · NOR flash wear stopped by moving session state to RAM · Digest test suite 5/5.

---

#### 4. 🎥 Autonomous WebRTC Host
> ![Status](https://img.shields.io/badge/Status-Delivered-success) ![Work](https://img.shields.io/badge/Work-0e75b6)
>
> 🛠️ **Stack**: ![C++17](https://img.shields.io/badge/-C%2B%2B17-00599C?logo=c%2B%2B&logoColor=white) ![WebRTC](https://img.shields.io/badge/-WebRTC-333333?logo=webrtc&logoColor=white) ![libdatachannel](https://img.shields.io/badge/-libdatachannel-gray) ![mDNS](https://img.shields.io/badge/-mDNS-gray)
>
> 📝 Browser-to-camera P2P streaming with a WebSocket signaling server inside the camera, queued early ICE candidates and two-step mDNS discovery. No cloud signaling needed for local deployments.
>
> 📈 The browser connects to the camera directly · 4 deployment modes built and tested · CPU busy-loop replaced by `select()`.

---

#### 5. 🔒 SSL-FFPlayer: Secure Media Playback
> ![Status](https://img.shields.io/badge/Status-Delivered-success) ![Solo](https://img.shields.io/badge/Solo_Developer-red) ![Work](https://img.shields.io/badge/Work-0e75b6)
>
> 🛠️ **Stack**: ![C](https://img.shields.io/badge/-C-00599C?logo=c&logoColor=white) ![FFmpeg](https://img.shields.io/badge/-FFmpeg-007808?logo=ffmpeg&logoColor=white) ![SDL2](https://img.shields.io/badge/-SDL2-black) ![OpenSSL](https://img.shields.io/badge/-OpenSSL-721412?logo=openssl&logoColor=white)
>
> 📝 Multi-threaded secure media player for real-time streaming: a 6-thread pipeline, video slaved to the audio clock, a lock-free push-pull audio buffer, and OpenSSL/DTLS in the transport layer.

---

#### 6. 🤖 R-MCAL Chatbot: RAG for AUTOSAR
> ![Status](https://img.shields.io/badge/Status-Prototype-orange) ![Work](https://img.shields.io/badge/Work-0e75b6)
>
> 🛠️ **Stack**: ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?logo=fastapi&logoColor=white) ![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?logo=langchain&logoColor=white) ![LoRA](https://img.shields.io/badge/-LoRA-black) ![Transformers](https://img.shields.io/badge/-Transformers-FFD21E?logo=huggingface&logoColor=white)
>
> 📝 RAG assistant that answers questions on AUTOSAR specifications and MCAL C source, with LoRA fine-tuning for embedded terms and C syntax, on quantized 13B models running locally.

---

#### 7. 📡 ONVIF & RTSP Streaming Stack
> ![Status](https://img.shields.io/badge/Status-Stable-success) ![Work](https://img.shields.io/badge/Work-0e75b6)
>
> 🛠️ **Stack**: ![C++](https://img.shields.io/badge/-C%2B%2B-00599C?logo=c%2B%2B&logoColor=white) ![gSOAP](https://img.shields.io/badge/-gSOAP-blue) ![ONVIF](https://img.shields.io/badge/-ONVIF-4B4B4B?logo=camera&logoColor=white) ![RTSP](https://img.shields.io/badge/-RTSP-gray)
>
> 📝 ONVIF Profile S/T and RTSP streaming for an IP camera range. Root-caused an RTSP use-after-free on client disconnect, fixed an NVR black screen, and gave 4 new models their own ONVIF identity from one hardware config.
>
> 📈 RTSP crash gone: old build failed at cycle 121, the fix passed **500/500** connect/disconnect cycles · passed ONVIF Profile S/T conformance tests.

---

#### 8. 🔊 Low-Latency VoIP Stack
> ![Status](https://img.shields.io/badge/Status-Delivered-success) ![Work](https://img.shields.io/badge/Work-0e75b6)
>
> 🛠️ **Stack**: ![C](https://img.shields.io/badge/-C-00599C?logo=c&logoColor=white) ![Opus](https://img.shields.io/badge/-Opus-black) ![NEON SIMD](https://img.shields.io/badge/-NEON_SIMD-gray)
>
> 📝 Opus two-way audio for ARMv7 camera firmware, rebuilt with fixed-point math and NEON SIMD. Root-caused the decode bugs behind first-packet failures, with jitter-free 20 ms frame pacing.
>
> 📈 App CPU use **35% → 18%** during Opus streaming.

---

#### 9. 🧠 Video Anomaly Detection
> ![Status](https://img.shields.io/badge/Status-Research-purple) ![Academic](https://img.shields.io/badge/Academic-purple)
>
> 🛠️ **Stack**: ![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/-OpenCV-5C5C5C?logo=opencv&logoColor=white)
>
> 📝 Thesis research on localizing abnormal events in surveillance video, with an image-similarity module that shows anomalies as reconstruction-error heatmaps from deep autoencoders.

---

#### 10. 🏥 ClinicPRO: Dental Clinic Platform
> ![Status](https://img.shields.io/badge/Status-Delivered-success) ![Solo](https://img.shields.io/badge/Solo_Developer-red) ![Freelance](https://img.shields.io/badge/Freelance-8a2be2)
>
> 🛠️ **Stack**: ![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/-Flask-000000?logo=flask&logoColor=white) ![HTMX](https://img.shields.io/badge/-HTMX-3D72D7) ![PaddleOCR](https://img.shields.io/badge/-PaddleOCR-000000?logo=paddlepaddle&logoColor=white)
>
> 📝 LAN web app for a dental clinic: an interactive 32-tooth chart, appointments, partial payments, payroll, warehouses with FIFO costing, and OCR import of paper records.

---

#### 11. 🧩 AmpacsSDK: Modular IoT Framework
> ![Status](https://img.shields.io/badge/Status-Active_Development-success) ![Work](https://img.shields.io/badge/Work-0e75b6)
>
> 🛠️ **Stack**: ![C](https://img.shields.io/badge/-C-00599C?logo=c&logoColor=white) ![MQTT](https://img.shields.io/badge/-MQTT-3C5280?logo=mqtt&logoColor=white) ![Paho](https://img.shields.io/badge/-Paho-ECD53F) ![PlantUML](https://img.shields.io/badge/-PlantUML-blue)
>
> 📝 Modular IoT SDK for embedded devices: backend-agnostic MQTT connectivity, portable HAL abstractions and dynamic command handling.

---

#### 12. 🚗 Automotive OTA Installer
> ![Status](https://img.shields.io/badge/Status-Delivered-success) ![Work](https://img.shields.io/badge/Work-0e75b6)
>
> 🛠️ **Stack**: ![C](https://img.shields.io/badge/-C-00599C?logo=c&logoColor=white) ![Shell](https://img.shields.io/badge/-Shell-121011?logo=gnu-bash&logoColor=white) ![Xen Hypervisor](https://img.shields.io/badge/-Xen_Hypervisor-black)
>
> 📝 Fail-safe FOTA installer for Spider S4 automotive boards on Linux/Xen, with fallback to stable firmware and custom binary frames for reliable transfer.

---

#### 13. 🛡️ Secure Snapshot (AES-CBC)
> ![Status](https://img.shields.io/badge/Status-In_Review-yellow) ![Work](https://img.shields.io/badge/Work-0e75b6)
>
> 🛠️ **Stack**: ![C](https://img.shields.io/badge/-C-00599C?logo=c&logoColor=white) ![OpenSSL](https://img.shields.io/badge/-OpenSSL-721412?logo=openssl&logoColor=white) ![libcurl](https://img.shields.io/badge/-libcurl-073551?logo=curl&logoColor=white)
>
> 📝 Hardware-bound snapshot encryption with salted AES-CBC and device-derived keys. Snapshots are encrypted and uploaded straight from RAM, so they are never stored in plain text.

---

#### 14. 🌙 Autonomous Day/Night Controller
> ![Status](https://img.shields.io/badge/Status-Delivered-success) ![Work](https://img.shields.io/badge/Work-0e75b6)
>
> 🛠️ **Stack**: ![C](https://img.shields.io/badge/-C-00599C?logo=c&logoColor=white) ![HAL](https://img.shields.io/badge/-HAL-gray) ![ONVIF](https://img.shields.io/badge/-ONVIF-4B4B4B?logo=camera&logoColor=white)
>
> 📝 HAL-driven switching between colour and IR modes, with a thread-safe state machine, a mock HAL for x86 tests, and state kept in sync across ONVIF, ISP and NVRAM.

---

### 📫 Connect with Me
<p align="center">
  <a href="https://www.linkedin.com/in/nhat-hy-la-40b379221/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/LahyUS">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <a href="https://sunnyhope07.netlify.app">
    <img src="https://img.shields.io/badge/PORTFOLIO-0077B5?style=for-the-badge&logo=Portfolio&logoColor=white" />
  </a>
  <br>
  <b>📧 Email: lahyus7399@gmail.com</b>
  <br>
  <b>📞 Phone: (+84) 836 476 472</b>
  <br>
  <b>📍 Location: Ho Chi Minh City, Vietnam</b> 
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer"/>
</p>
