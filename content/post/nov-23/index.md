---
title: November 23, 2026
description: Test EMG for the first time.
slug: nov-23
date: 2026-11-23 00:00:00+0000
image: bg.jpg
categories:
    - Testing
    - Debugging
tags:
    - November
weight: 0       # You can add weight to some posts to override the default sorting (date descending)
---

**Members**: Amanda, Megan

**Goal**: Test IMU and EMG sensors with the newly soldered pin headers and ESP32 WROOM32.

## Accomplished

![Soldered pin header on muscle sensor.](muscle_sensor_soldered.png)

- Muscle sensor successfully soldered with pin headers.
- Muscle sensor tested with ESP32 DevKit V1 and works.
  - Switching microcontroller to **ESP32 DevKit V1** from now on (seemingly internal issues with WROOM32).
  - DevKit V1 requires two breadboards pushed together to fit.
- MPU6050 tested with ESP32 DevKit V1 and confirmed working.

## Problems

"No serial data received."

- Unplug USB from ESP32, hold BOOT button and plug it back in, continue to hold button and reupload code. Don't let go until the serial port is found/code can enter uploading phase.


## Discoveries

- Muscle sensor will emit 2 strong LEDs when on. VIN=red when sensor is on, ENV=green when muscle is flexed.
- Cut electrode pads to fit all three on the sensor. Suggested: trim 2/4 edges, ensure circle is still visible.
- Orientation of the muscle sensor matters. Refer to the image for reference.

![Initial muscle sensor test on the forearm.](muscle_sensor_test1.png)

> Photo by [Rauf Allahverdiyev](https://www.pexels.com/@rauf-allahverdiyev-561368/) on [Pexels](https://www.pexels.com/)