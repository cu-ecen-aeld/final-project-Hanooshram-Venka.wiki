# Project Overview: Embedded Audio Playback Processor using Raspberry Pi

## 1. Project Goals and Motivation
The goal of this project is to build an embedded Linux audio processing appliance. The system reads locally stored audio files (WAV format) and performs low-latency, interactive digital signal processing (DSP) during playback. Users can dynamically alter the pitch, tempo, and loop points of the audio stream in real-time via a custom command-line interface over a network socket.

This serves as a dedicated practice tool for musicians, allowing them to slow down complex passages or transpose backing tracks on the fly without relying on a full desktop OS or offline audio editors.

### System Architecture Diagram
*(Note to self: Draw a quick diagram in draw.io and embed the image link here. It should show: Laptop [audioctl CLI] -> TCP Socket -> Raspberry Pi [audiod daemon] -> ALSA Buffer -> USB Audio Dongle -> Speakers)*

## 2. Target Build System
* **Buildroot** will be used to generate the custom OS image, cross-compile the audio daemon, and package the required audio subsystems.

## 3. Hardware Platform Selected
* Raspberry Pi 4 or 5. (Supported natively by Buildroot via `raspberrypi4_64_defconfig` / `raspberrypi5_defconfig`).
* Standard USB Audio Interface / Sound Card dongle.
* External speakers or headphones.

## 4. Open Source Projects Intended for Use
* **ALSA (`alsa-lib`, `alsa-utils`)**: The core Linux audio subsystem for interfacing with the hardware playback buffers. Reference: [ALSA Project](https://www.alsa-project.org/)
* **`libsndfile`**: A robust C library for safely parsing, reading, and extracting raw PCM data from `.wav` files. Reference: [libsndfile GitHub](https://github.com/libsndfile/libsndfile)
* **`SoundTouch` Audio Processing Library**: An open-source C++ library designed for changing tempo, pitch, and playback rates of audio streams independently in real-time. Reference: [SoundTouch Codeberg](https://codeberg.org/soundtouch/soundtouch)

## 5. Previous Assignment Content Intended for Use
* **Assignment 5/6 (`aesdsocket`)**: We will reuse our socket server architecture to create the IPC (Inter-Process Communication) bridge between the `audioctl` CLI utility and the background `audiod` daemon.
* **Assignment 8/9 (`aesd-circular-buffer`)**: We intend to adapt our thread-safe circular buffer implementation to safely pass chunks of audio data between the file-reading thread, the DSP processing thread, and the ALSA playback thread.

## 6. Previously Discussed Course Content to be Covered
* **POSIX Threads & Mutexes:** Essential for separating the ALSA playback loop, the DSP processing loop, and the socket listening loop to prevent audio buffer underruns (stuttering).
* **Socket Programming:** Used to accept runtime control commands (like `set tempo 0.8`) over the network/localhost.
* **Signals & Daemonization:** Used to run the application strictly as a background service and ensure graceful shutdown and memory cleanup upon receiving `SIGTERM` or `SIGINT`.
* **Buildroot `external-tree`:** Used to package the custom application, init scripts (`S99audiod`), and libraries into the final image.

## 7. Content Not Yet Discussed / New Concepts
* **ALSA PCM API:** Managing hardware audio ring buffers, setting sample rates, bit depths, and handling hardware interrupts in user-space using `c-alsa-lib`.
* **Real-Time Audio DSP:** Managing the mathematical transformation of audio chunk arrays and feeding them to the `SoundTouch` API within strict latency deadlines before the hardware buffer empties.

## 8. Integration with Other Courses
* N/A. This project is implemented completely for the AESD course.

## 9. Source Code Organization
* **Repository A (Buildroot & Documentation Hub):** `[Insert Link to Student 1's Repo]`. This repository contains the Project Overview Wiki, the GitHub Projects Agile Board, and the `buildroot-external` tree with the custom package `.mk` files.
* **Repository B (Audio Engine Source):** `[Insert Link to Student 2's Repo]`. This repository contains the C/C++ source code for `audiod` (the daemon), `audioctl` (the CLI), and the Makefile to compile them.

## 10. Team Members and Roles
* **[Your Name]**: Audio DSP & Hardware Layer. Responsible for ALSA integration, `libsndfile` WAV parsing, `SoundTouch` integration, and managing the core audio playback thread.
* **[Teammate's Name]**: Systems & Control Layer. Responsible for daemonization, the `audioctl` socket communication architecture, multithreading synchronization, and Buildroot packaging.

## 11. Project Schedule
* [Link to the shared Schedule Page]
