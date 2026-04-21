# Project Overview: Embedded Linux Audio Playback Processor

## 1. Project Goals and Motivation
To build an embedded Linux audio application using a Raspberry Pi. The system reads local WAV files and performs low-latency digital signal processing (DSP) during playback, allowing musicians to alter pitch, tempo, and loop points in real-time.



## 2. Target Build System
* **Buildroot:** Generates the custom OS image, cross-compiles applications, and packages audio subsystems.

### System Architecture Diagram
<img width="879" height="390" alt="aesd_final_img1" src="https://github.com/user-attachments/assets/07325821-aa1c-4d8b-9981-048ea3fdf6f2" />

## 3. Hardware Platform Selected
* Raspberry Pi 4B x 1
* USB to Audio adapter x 1
* External speakers or headphones x 1
* Cat 6 Ethernet x 1
* 128 evo plus Samsung A2 V30 SD card
* Host Laptop with at least 200GB space available for development with Buildroot framework 

## 4. Open Source Projects Intended for Use
* **ALSA (`alsa-lib`):** The core Linux subsystem for hardware audio playback. Reference: [ALSA Project](https://www.alsa-project.org/)
* **`libsndfile`:** C library for safely parsing and extracting raw PCM data from `.wav` files. Reference: [libsndfile GitHub](https://github.com/libsndfile/libsndfile)
* **`SoundTouch`:** C++ library for processing tempo and pitch independently in real-time. Reference: [SoundTouch Codeberg](https://codeberg.org/soundtouch/soundtouch)

## 5. Previous Assignment Content Intended for Use
* **A5/A6 (Sockets):** Reused to create the communication channel between the laptop's control client and the Pi's background service.
* **A8/A9 (Circular Buffers):** Adapted to safely pass audio chunks between file reading, DSP processing, and hardware playback threads.

## 6. Previously Discussed Course Content Covered
* **POSIX Threads & Mutexes:** Safe multi-threading to prevent audio playback stuttering.
* **Socket Programming:** Receiving remote control commands over the network.
* **Buildroot `external-tree`:** Packaging the custom software into the final image.

## 7. Content Not Yet Discussed / New Concepts
* **ALSA PCM API:** Managing hardware audio ring buffers and sample rates in user-space.
* **Real-Time Audio DSP:** Executing mathematical audio transformations under strict latency deadlines.

## 8. Integration with Other Courses
* N/A. No portions of this project are leveraged from other coursework or previous semesters.

## 9. Source Code Organization
* **Repository A (Buildroot Hub):** [Link to Hanooshram's Repo](https://github.com/cu-ecen-aeld/final-project-Hanooshram-Venka). Contains the Project Overview Wiki, Agile Board, and Buildroot configuration files and my contribution to the source code.
* **Repository B (Source Code):** [Link to Madhav's Repo](https://github.com/cu-ecen-aeld/final-project-madhavsanj). Contains the source code for the audio service and control client.
* **Repository C (Schedule Board Project repository):** Contains the Schedule board with Issues and relevant DoD's, Blockers, and supporting information.

## 10. Team Members and Roles
* **Madhav Appanaboyina**: Handles ALSA integration, WAV parsing, SoundTouch integration and the TCP CLient Dashboard Design, Circular Buffer Integration
* **Hanooshram Venkateswaran**: Handles socket architecture, Multithreading synchronization, Buildroot packaging, Loop logic functionality, system validation and building the Command Parser with Inter-Process Communication.

## 11. Project Schedule
* [Link to the shared Schedule Page](https://github.com/users/Hanooshram-Venka/projects/1)

## 12. Demo Video Wiki Links
* **Hanooshram's Demo Video Page:** [[Hanooshram's Final Project Video]]
* **Madhav's Demo Video Page:**[Madhav's Final Project Video](https://github.com/cu-ecen-aeld/final-project-madhavsanj/wiki/Madhav's-Final-Project-Video)