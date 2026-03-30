Welcome to the final-project-vash6799 wiki!

# Project Overview: The "Reactive" Camera & Telemetry Overlay Pipeline
## Project Goals and Motivation

The goal of this project is to build a "Reactive" Closed-Loop Camera Pipeline at the kernel level. Traditional embedded systems often treat input sensors and output displays as entirely separate entities managed in user-space. This project seeks to bridge that gap by modifying core Linux kernel subsystems to allow hardware-level interaction.

Specifically, we are building a system where physical telemetry data (Acceleration/Gyroscope/Heading) read via the IIO subsystem dynamically drives two actions simultaneously:

Output (DRM/KMS): The telemetry data is routed to a custom secondary DRM plane via a newly implemented IOCTL, generating a hardware-accelerated telemetry HUD overlaid on a live camera feed.

Input (V4L2): The same telemetry data triggers a custom V4L2 subdevice control (V4L2_CID_USER_CUSTOM_BASE), altering the physical camera sensor's hardware registers on the fly (e.g., triggering hardware image flips or test patterns based on physical orientation).

This project motivates a deep understanding of zero-copy DMA-BUF memory management, kernel driver modification, and multi-threaded synchronization in C.
# Architecture Diagram

<img width="2816" height="1536" alt="Image_yd5h9pyd5h9pyd5h" src="https://github.com/user-attachments/assets/663da24a-d9f3-49d4-8969-ee82b4ff47df" />



# Below is the hardware and software pipeline architecture for the project.
# Target Build System

The target build system for this project is Yocto.
Hardware Platform

This project utilizes the following hardware, all of which are well-supported in the mainline Linux kernel and Yocto ecosystems:

Main Board: Raspberry Pi 4B.

Camera Sensor: Raspberry Pi Camera Module V2 (IMX219) (Supported via mainline imx219 I2C subdevice driver).

IMU Sensor: SparkFun 9DoF Qwiic (ICM-20948) (Supported via mainline inv_icm20948 IIO driver).

# Open Source Projects

Aside from the base Yocto/Poky build system and the Linux kernel itself, we intend to utilize the following open-source utilities for debugging and pipeline testing:

v4l-utils (v4l2-ctl): Used for querying and testing standard and custom V4L2 controls. ()

libdrm (modetest): Used for testing DRM plane allocation and standard buffer rendering before implementing our custom IOCTL. ()

i2c-tools (i2cdetect): Used for verifying the physical presence of the IMX219 and ICM-20948 on the I2C bus. ()

# Previous Assignment Content

We want to make use of the following content from previous assignments:

C Concurrency: Applying the pthreads, mutexes, and semaphores concepts utilized in earlier assignments to ensure safe memory access between the high-frequency IIO polling thread and the lower-frequency V4L2/DRM video thread.

# Previously Discussed Course Content

This project directly applies the following core concepts discussed in the course lectures:

Kernel Module Compilation: Utilizing .bbappend files in Yocto to patch, recompile, and deploy out-of-tree or modified kernel modules.

User-Space vs. Kernel-Space Boundaries: Utilizing standard file descriptors and ioctl() calls to securely pass data across the boundary.

# New Content

This project introduces significant new content and kernel subsystems not explicitly covered in standard coursework:

V4L2 Subdevice Driver Modification: Implementing custom V4L2_CID_USER_CUSTOM_BASE controls within imx219.c and manipulating hardware-level I2C registers on the camera sensor.

DRM/KMS Pipeline Customization: Navigating the vc4 driver to allocate secondary hardware planes and write custom IOCTLs to accept and render user-space telemetry structs directly to the compositor.

The IIO (Industrial I/O) Subsystem: Moving beyond raw I2C bit-banging to utilize the kernel's dedicated IIO framework for extracting precise, timestamped IMU data.

# Shared Material / Other Courses

This project is not being used with another course.

# Source Code Organization


Dhigvijay's Repo (The Build System & Kernel Patches): This repository contains our custom Yocto layer, custom image recipes, and the specific kernel patches required for the vc4 and imx219 modifications.

Link: https://github.com/cu-ecen-aeld/final-project-dhmo9873

Varun's Repo (The User-Space Orchestrator): This repository contains the multi-threaded C application responsible for IIO polling, V4L2 buffer management, and DRM IOCTL communication.

Link: https://github.com/cu-ecen-aeld/final-project-vash6799

Team Members & Roles

Dhigvijay:

Role: Output & Pipeline Specialist. Responsible for setting up the initial Yocto BSP, modifying the vc4 DRM driver to allocate custom overlay planes, and implementing the custom telemetry IOCTL.

Varun:

Role: Input & Hardware Specialist. Responsible for integrating the ICM-20948 via the IIO subsystem, patching the imx219 V4L2 driver with custom controls, and developing the multi-threaded C orchestrator application.



Sprint | Estimated Timeframe | Core Focus & Objectives | Status | Mapped Deliverables
-- | -- | -- | -- | --
Sprint 1 | Week 1 - 1.5 | Infrastructure & Hardware Validation: Establish the Yocto baseline and prove all physical hardware (Camera & IMU) communicates securely with the mainline kernel. | In Progress | • Base Yocto Build & SSH• meta-custom-bsp Skeleton• Wire & Validate ICM-20948 (IIO)• Validate IMX219 (V4L2)
Sprint 2 | Week 1.5 - 3 | Core Subsystems (DRM & C Orchestrator): Allocate the custom display layer and build the multi-threaded C application skeleton to handle safe memory concurrency. | To Do | • DRM Secondary Telemetry Plane• DRM Custom IOCTL• C Orchestrator pthreads Setup• IIO Polling & Struct Packing
Sprint 3 | Week 3 - 4 | V4L2 Modification & Final Integration: Hack the camera driver, merge the data paths, and test the closed-loop reaction to physical hardware triggers. | To Do | • Enable Embedded Metadata• Implement Custom V4L2 CID• Orchestrator Reactive Logic• System Stress Test & Debugging




Schedule Link

You can find our project schedule and progress here:

Project Schedule: https://github.com/users/vash6799/projects/1