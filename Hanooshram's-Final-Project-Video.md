# Hanooshram's Final Project Video

## Overview
This page provides an overview of Hanooshram Venkateswaran's contributions to the AESD Final Project: Audio Playback Processor. My primary focus was building the custom Buildroot OS environment, designing the core multi-threaded audio pipeline for command parsing and implementing the gapless A-to-B audio looping logic along with bounds checking for all the parameters involved.

## Video Outline
See [Hanooshram's Demo Video on Google Drive](https://drive.google.com/file/d/1Uz8-WnbL5Uo3fbr8GepRKOJwePTmWMFu/view?usp=sharing)

The video demonstrates:
* Setup of the custom Buildroot Linux environment and flashing the image to the Raspberry Pi, Buildroot architecture.

* Command parser code functionality, looping logic code briefly explained, and the Control thread code that explains how connections to the audio server using a TCP socket over Port 9000 is done.

* Demonstration of the A-to-B looping feature and real-time bounds checking for all of the Audio Parameters.

## Challenges
My most difficult challenges when implementing this project were:

* **Command Parser Design:** The parser had to be flexible to handle commands with no arguments (quit), one argument (tempo 1.5), or two arguments (loop 10.0 20.0), all from the same incoming text buffer. If the code read these variables blindly, that the user didn't send, it could inject garbage memory into the DSP engine. I had to build an sscanf parameter counter (parsed_args) and pair it with relational bounds checking to ensure that the data was safe before the mutex was ever locked.

* **Frame logic for looping:** We had to write logic that dynamically shrinks the amount of audio read from the file to stop perfectly at "Point B". This ensures the listener does not accidentally hear a split-second of audio past the loop boundary before the track rewinds to "Point A".


## Lessons Learned
The most important topics I learned from this project were:
* **Threads vs. Processes for Shared Memory:** For Issue #4 earlier in the project, I built the network listener as a standalone background process (a forking daemon). Over the course of the project, I learned that switching to a POSIX Thread inside the main application was a better architectural choice. Threads share memory, which made updating live audio settings more simple compared to passing data between two completely separate programs.

* **Structured OS Builds:** By relying on the `base_external` folder structure, I learned how to keep the custom project code separate from the Buildroot source code, making the project clean, organized, and easily reproducible for other users/developers.
Additionally, I learned to how to make submodules and point the repository to a different location, thereby reducing the resource overload in the parent repository.

* **Graceful Shutdown Process:** I learned the importance of writing signal handlers to catch hardware interrupts like `Ctrl+C`. This ensures the ALSA audio hardware shuts down cleanly and releases the speakers, instead of locking up the system driver.

