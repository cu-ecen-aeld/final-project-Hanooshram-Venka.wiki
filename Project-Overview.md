# Project Overview: Embedded Linux Audio Playback Processor

## 1. Project Goals and Motivation
To build an embedded Linux audio application using a Raspberry Pi. The system reads local WAV files and performs low-latency digital signal processing (DSP) during playback, allowing musicians to alter pitch, tempo, and loop points in real-time.

### System Architecture Diagram


## 2. Target Build System
* **Buildroot:** Generates the custom OS image, cross-compiles applications, and packages audio subsystems.
<img width="1758" height="786" alt="aesd_final_img1" src="https://github.com/user-attachments/assets/9a451e58-7ea1-42fe-a4a0-31815a9aac46" />

## 3. Har
<img width="1758" height="786" alt="aesd_final_img1" src="https://github.com/user-attachments/assets/7e1baacb-fbee-4b1a-9bae-6296859b06f6" />
dware Platform Selected
* Raspberry Pi 4 or 5. 
* Standard USB Audio Interface / Sound Card dongle.
* External speakers or headphones.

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
* **Signals & Daemonization:** Running the audio application safely as a background service.
* **Buildroot `external-tree`:** Packaging the custom software into the final image.

## 7. Content Not Yet Discussed / New Concepts
* **ALSA PCM API:** Managing hardware audio ring buffers and sample rates in user-space.
* **Real-Time Audio DSP:** Executing mathematical audio transformations under strict latency deadlines.

## 8. Integration with Other Courses
* N/A. No portions of this project are leveraged from other coursework or previous semesters.

## 9. Source Code Organization
* **Repository A (Buildroot Hub):** [Link to Hanooshram's Repo](https://github.com/cu-ecen-aeld/final-project-Hanooshram-Venka). Contains the Project Overview Wiki, Agile Board, and Buildroot configuration files.
* **Repository B (Source Code):** [Link to Madhav's Repo](https://github.com/cu-ecen-aeld/final-project-madhavsanj). Contains the C/C++ source code for the audio service and control client.

## 10. Team Members and Roles
* **Madhav Appanaboyina**: Audio DSP & Hardware Layer. Handles ALSA integration, WAV parsing, SoundTouch integration, and the audio playback thread.
* **Hanooshram Venkateswaran**: Systems Layer. Handles daemonization, socket architecture, multithreading synchronization, and Buildroot packaging.

## 11. Project Schedule
* [Link to the shared Schedule Page]