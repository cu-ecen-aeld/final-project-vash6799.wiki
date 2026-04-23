Welcome to the final-project-vash6799 wiki!

# Project Overview: The "Reactive" Camera & Telemetry Overlay Pipeline
## Project Goals and Motivation

The goal of this project is to build a "Reactive" Closed-Loop Camera Pipeline at the kernel level. Traditional embedded systems often treat input sensors and output displays as entirely separate entities managed in user-space. This project seeks to bridge that gap by modifying core Linux kernel subsystems to allow hardware-level interaction.

Specifically, we are building a system where physical telemetry data (Acceleration/Gyroscope) read via the IIO subsystem dynamically drives two actions simultaneously:

Output (DRM/KMS): The telemetry data is rendered in real-time onto a DRM/KMS dumb buffer framebuffer, generating a telemetry HUD (pitch, roll, accel, gyro, camera state) overlaid directly on a live debayered IMX219 camera feed. The display pipeline uses direct KMS scanout with no X11 or compositor dependency.

Input (V4L2): The same telemetry data triggers custom V4L2 subdevice controls patched into the mainline `imx219.c` kernel driver (`IMX219_CID_BINNING` using `V4L2_CID_USER_BASE`), altering the physical camera sensor's hardware registers on the fly — including exposure reduction on tilt, analogue gain boost on fast rotation, hardware 2×2 pixel binning in low-light conditions, and test pattern injection on free-fall detection.

This project motivates a deep understanding of zero-copy DMA-BUF memory management, kernel driver modification, and multi-threaded synchronization in C.
# Architecture Diagram

![AESD_Project](https://github.com/user-attachments/assets/fc79b192-d2d4-4d5b-bc3d-f99775ea3ec4)




# Below is the hardware and software pipeline architecture for the project.
# Target Build System

The target build system for this project is Yocto.
# Hardware Platform

This project utilizes the following hardware, all of which are well-supported in the mainline Linux kernel and Yocto ecosystems:

Main Board: Raspberry Pi 4B.

Camera Sensor: Raspberry Pi Camera Module V2 (IMX219) (Supported via mainline imx219 I2C subdevice driver).

IMU Sensor:  ISM330DHCX (6-DoF IMU: accelerometer + gyroscope) — supported via mainline `st_lsm6dsx_i2c` IIO driver, loaded via custom device tree overlay.

# Open Source Projects

Aside from the base Yocto/Poky build system and the Linux kernel itself, we intend to utilize the following open-source utilities for debugging and pipeline testing:

v4l-utils (v4l2-ctl): Used for querying and testing standard and custom V4L2 controls. ()

libdrm (modetest): Used for testing DRM plane allocation and standard buffer rendering before implementing our custom IOCTL. ()

i2c-tools (i2cdetect): Used for verifying the physical presence of the IMX219 and ICM-20948 on the I2C bus. ()

media-ctl: Used for inspecting the media controller topology of the unicam pipeline.

# Previous Assignment Content

We want to make use of the following content from previous assignments:

C Concurrency: The pthreads, mutexes, and condition variable concepts from earlier assignments were directly applied to build the 5-thread orchestrator. A `pthread_mutex_t` protects the shared `imu_state_t` struct between the 50 Hz IMU polling thread and the lower-frequency DRM (10 Hz), V4L2 control (20 Hz), camera capture, and DMA-BUF server threads.

# Previously Discussed Course Content

This project directly applies the following core concepts discussed in the course lectures:

Kernel Module Compilation: Utilizing .bbappend files in Yocto to patch, recompile, and deploy out-of-tree or modified kernel modules.

User-Space vs. Kernel-Space Boundaries: Utilizing standard file descriptors and ioctl() calls to securely pass data across the boundary.

# New Content

This project introduces significant new content and kernel subsystems not explicitly covered in standard coursework:

V4L2 Subdevice Driver Modification: The mainline `imx219.c` kernel driver was patched to add a custom `IMX219_CID_BINNING` boolean control using `V4L2_CID_USER_BASE + 0x1000`. This control writes directly to the `IMX219_REG_BINNING_MODE` hardware register over I2C, toggling native 2×2 pixel binning on the sensor silicon. The patch was generated via `git diff` and applied cleanly via Yocto `SRC_URI`.

DRM/KMS Pipeline Customization: The vc4 DRM driver's dumb buffer API (`DRM_IOCTL_MODE_CREATE_DUMB`, `DRM_IOCTL_MODE_MAP_DUMB`) was used to allocate a full-screen XRGB8888 framebuffer mapped directly to the CRTC. A custom 8×8 bitmap font renderer and HUD compositor were written in C, rendering pitch, roll, accel, gyro, camera state, binning status, and DMA-BUF export status at 10 Hz onto the framebuffer. The camera's debayered RAW10 frames are blitted as the background before each HUD draw.

Zero-Copy DMA-BUF Pipeline: The unicam V4L2 driver's `VIDIOC_EXPBUF` ioctl exports each camera DMA buffer as a `dma_buf` file descriptor referencing the same physically contiguous memory that the CSI-2 DMA engine writes into. These fds are transferred cross-process via a Unix socket using `SCM_RIGHTS` ancillary data — the correct Linux mechanism for cross-process fd sharing. A companion `dma_consumer` binary mmaps the received fd and reads raw RAW10 pixel data directly from DMA memory with zero CPU copies.

The IIO (Industrial I/O) Subsystem: Rather than raw I2C bit-banging, the project uses the kernel's IIO framework. The ISM330DHCX driver enumerates as `iio:device0` (gyroscope) and `iio:device1` (accelerometer) with hardware-calibrated scale factors. Sysfs attribute reads at 50 Hz feed a Mahony-style pitch/roll computation pipeline.

# Shared Material / Other Courses

This project is not being used with another course.

# Source Code Organization


Dhigvijay's Repo (The Build System & Kernel Patches): This repository contains our custom Yocto layer, custom image recipes, and the specific kernel patches required for the vc4 and imx219 modifications.

Link: https://github.com/cu-ecen-aeld/final-project-dhmo9873

Varun's Repo (The User-Space Orchestrator): Contains the multi-threaded C application responsible for IIO polling, V4L2 subdevice control, DRM framebuffer rendering, camera capture and debayering, and DMA-BUF zero-copy export.

Link: https://github.com/cu-ecen-aeld/final-project-vash6799

Team Members & Roles

Dhigvijay:

Role: Output & Pipeline . Responsible for setting up the initial Yocto BSP, deploying the ISM330DHCX device tree overlay persistently via `IMAGE_BOOT_FILES`, configuring the DRM/KMS display pipeline with dumb buffer scanout.

Varun:

Role: Input & Hardware . Responsible for integrating the ISM330DHCX via the IIO subsystem, patching the imx219 V4L2 driver with custom controls, and developing the multi-threaded C orchestrator application.



Sprint | Estimated Timeframe | Core Focus & Objectives | Status | Mapped Deliverables
-- | -- | -- | -- | --
Sprint 1 | Week 1 - 1.5 | Infrastructure & Hardware Validation: Establish the Yocto baseline and prove all physical hardware (Camera & IMU) communicates securely with the mainline kernel. | In Progress | • Base Yocto Build & SSH• meta-custom-bsp Skeleton• Wire & Validate ISM330DHCX (IIO)• Validate IMX219 (V4L2)
Sprint 2 | Week 1.5 - 3 | Core Subsystems (DRM & C Orchestrator): Build the DRM display pipeline and multi-threaded C application skeleton with safe memory concurrency. | To Do | • DRM dumb buffer framebuffer + KMS scanout <br>• 8×8 bitmap HUD renderer with pitch/roll/tilt display <br>• 5-thread C orchestrator with mutex-protected shared state <br>• IIO 50 Hz polling + pitch/roll/tilt/freefall computation 
Sprint 3 | Week 3 - 4 | V4L2 Modification & Final Integration: Hack the camera driver, merge the data paths, and test the closed-loop reaction to physical hardware triggers. | To Do | • `IMX219_CID_BINNING` custom V4L2 control <br>• V4L2 reactive controls: exposure/gain/test-pattern/binning driven by IMU <br>• Live RAW10 debayer + white balance → DRM background blit <br>• Zero-copy DMA-BUF export via `VIDIOC_EXPBUF` + `SCM_RIGHTS` <br>• `dma_consumer` binary — cross-process zero-copy frame access <br>• Full system integration test: HUD + camera + IMU reactive loop




Schedule Link

You can find our project schedule and progress here:

Project Schedule: https://github.com/users/vash6799/projects/1

## Student Video Demos

* [Varun's Final Project Video](https://github.com/cu-ecen-aeld/final-project-vash6799/wiki/Varun's-Final-Project-Video)
* [Dhigvijay's Final Project Video](https://github.com/cu-ecen-aeld/final-project-dhmo9873/wiki/Dhigvijay's-Final-Project-Video)