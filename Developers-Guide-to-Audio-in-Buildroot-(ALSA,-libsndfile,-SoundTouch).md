# Building an Embedded Audio Stack: ALSA, DSP, and Buildroot

This guide outlines the complete pipeline for configuring a Raspberry Pi 4B to handle audio processing using **Buildroot**, **ALSA**, **libsndfile**, and **SoundTouch**.

> **Note:** This guide was developed based on our own project's implementation. We hope it serves as a valuable foundation for your own embedded audio processing projects using Buildroot and ALSA!

Whether one is building an audio processing engine or a simple playback device, these steps will help in ensuring proper hardware and software linkage.

## 1. The Audio Library Stack
To build a functional audio processor, we need three layers of software. We configure Buildroot to automatically compile these into our OS:

* **libsndfile (The Parser):** Audio files (like `.wav`) contain headers and interleaved channel data. `libsndfile` handles the file I/O, allowing our application to read raw audio frames into memory.

* **SoundTouch (The DSP Engine):** This is an open-source C++ library for processing audio. It takes the raw frames provided by `libsndfile` and applies real-time Digital Signal Processing (like altering tempo or pitch) without artifacts.

* **ALSA (The Hardware Interface):** The Advanced Linux Sound Architecture. This is the Linux kernel framework that talks to a hardware interface, like a USB audio dongle or speaker. Our application writes the final, processed frames directly to the ALSA PCM(Pulse Code Modulation) driver.

## 2. Configuring Buildroot for Audio
To include these libraries in your custom OS, navigate to your Buildroot directory and run:
`make menuconfig`

Enable the following target packages:
* **ALSA Utilities (Necessary for hardware testing):** `Target packages ---> Audio and video applications ---> [*] alsa-utils`
    *(Ensure `aplay/arecord` is selected inside its sub-menu)*
* **libsndfile:** `Target packages ---> Libraries ---> Audio/Sound ---> [*] libsndfile`
* **SoundTouch:** `Target packages ---> Libraries ---> Audio/Sound ---> [*] soundtouch`

*Note: For remote development, it is recommended to also enable `dropbear` (under Networking applications) for an SSH server, and configure `eth0` for DHCP in the System Configuration menu.*

## 3. Kernel Configuration for USB Audio
This step is done to ensure that the device drivers are enabled in the Linux Kernel.

Before building your image, you must enable USB audio at the kernel level:
`make linux-menuconfig`

Navigate to the following path and press the Spacebar until it shows an asterisk `[*]`:
`Device Drivers ---> Sound card support ---> Advanced Linux Sound Architecture ---> USB sound devices ---> [*] USB Audio/MIDI driver`

Save, exit, and compile your system using `make`.

## 4. Hardware Verification & ALSA Commands
Once you flash the Buildroot OS to your SD card (`sudo dd if=output/images/sdcard.img of=/dev/sda bs=4M status=progress` - Note, this is what we had done in our project setup, the physical storage drive will most likely vary in your hardware setup) and boot your Raspberry Pi, to need to verify the ALSA hardware pipeline.

**Step 1: Verify the Hardware is Detected**
SSH into your Raspberry Pi and run:
```bash
aplay -l
```
This lists all playback hardware devices. You should see your USB sound card listed here (e.g., `card 3: Device [USB Audio Device]`).

**Step 2: Test the ALSA Driver with a Sine Wave**
```bash
- Before running the custom C++ application (or any audio based code application that you will be writing), verify that ALSA can successfully drive the speakers. Please use the `speaker-test` utility:
```
```bash
- speaker-test -D plughw:3,0 -c 1 -t sine -f 440
```
*(Note: Replace `3,0` with the card and device number output by `aplay -l`).*
If the hardware and kernel are configured correctly, this command will bypass your custom code and play a continuous 440 Hz 'A' note directly through the connected speakers. 

## 5. Connecting the Pipeline in Code
With the OS correctly configured, your application can now integrate these tools:
1. Use `sf_readf_short()` from **libsndfile** to pull data from a file.
2. Pass that data into the **SoundTouch** object to apply tempo or pitch shifts.
3. Push the processed data directly to the speaker using `snd_pcm_writei()` from the **ALSA** library.