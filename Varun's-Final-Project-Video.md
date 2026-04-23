# Overview

This page provides an overview of Varun's contribution to the AESD Final Project:
Reactive Camera and DRM Overlay Pipeline.

**Project Repo:** https://github.com/cu-ecen-aeld/final-project-vash6799

# Video

See (https://drive.google.com/file/d/1z-GgzUA_1wRhyu3CXHaIh2a0Qu36Kg8b/view?usp=sharing)]

# Video Outline

The video demonstrates:

* My role as Input & Hardware Specialist — IIO, V4L2, kernel patch, orchestrator, DMA-BUF
* Yocto layer structure — how userspace code in Varun's repo is fetched via git URI into Dhigvijay's build
* ISM330DHCX IIO bring-up — custom device tree overlay, persistent boot, live sysfs reading
* IMU thread — 50 Hz polling using clock_nanosleep TIMER_ABSTIME, pitch/roll computation, mutex-protected shared state
* V4L2 thread — four reactive camera controls driven by IMU: tilt→exposure, gyro→gain, freefall→test pattern, dark scene→binning
* Custom kernel patch — IMX219_CID_BINNING added to imx219.c, live dmesg proof of hardware register write
* Zero-copy DMA-BUF pipeline — VIDIOC_EXPBUF, SCM_RIGHTS Unix socket, dma_consumer live demo

## Challenges

My most difficult challenges when implementing this project were:

* **Yocto DT overlay deployment** — `dtc` compiler not in PATH during Yocto build sandbox. Solved by using `${B}/scripts/dtc/dtc` — the kernel's own built compiler
* **media-ctl always failing** — `media-ctl --set-v4l2` returned Invalid argument on every attempt. Discovered unicam driver does not require pipeline setup — sensor boots at default 3280×2464 automatically
* **Cross-process DMA-BUF sharing** — Writing fd number to a file and reading it from another process failed with Bad file descriptor. Learned that file descriptors are process-local integers and the correct mechanism is SCM_RIGHTS ancillary data over a Unix socket
* **RAW10 Bayer debayer color quality** — Initial output was black and white. Sensor was severely underexposed with all pixel values ~66/1023. Required exposure boost, white balance gains, and 6× software brightness gain to produce visible color
* **Kernel patch path in Yocto** — First patch failed with `imx219.c: does not exist in index` because patch was generated from a subdirectory. Fixed by regenerating with `git diff` from the kernel root to get correct `a/drivers/media/i2c/imx219.c` paths

## Lessons Learned

The most important topics I learned from this project were:

* **IIO subsystem** — The kernel's Industrial I/O framework exposes hardware-calibrated sensor data via sysfs. Scale factors from the driver convert raw counts to physical units (m/s², rad/s) without any userspace calibration
* **V4L2 subdevice API** — The difference between a video capture node (/dev/video0) and a subdevice (/dev/v4l-subdev0). Subdevices expose sensor-level controls that write directly to hardware registers over I2C
* **Kernel patching in Yocto** — How to generate a proper git diff patch, place it in SRC_URI, and have Yocto apply it automatically during do_patch before kernel compilation
* **clock_nanosleep with TIMER_ABSTIME** — Absolute deadline sleeping prevents timing drift in periodic threads. Critical for maintaining accurate 50 Hz IMU polling over long runtimes
* **DMA-BUF and zero-copy** — VIDIOC_EXPBUF wraps kernel DMA memory in a dma_buf object. SCM_RIGHTS is the only correct mechanism to share file descriptors across process boundaries. Together they enable ML inference pipelines to access camera frames with zero CPU copies
* **pthread mutex discipline** — Keeping critical sections as short as possible — compute outside the lock, write inside — is essential when a mutex is shared across threads running at different frequencies (50 Hz, 20 Hz, 10 Hz)