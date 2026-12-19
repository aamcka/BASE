---
title: November 24, 2026
description: Initial data collection.
slug: nov-24
date: 2026-11-24 00:00:00+0000
image: bg.jpg
categories:
    - Testing
    - Data Collection
tags:
    - November
weight: 0       # You can add weight to some posts to override the default sorting (date descending)
---

**Members**: Amanda, Megan

**Goal**: Collect initial data from the IMU and EMG sensors.

## Accomplished

Five tests were done on each member. Each test (~15-20 seconds) is performed as such:

1. Remain sitting for 5 seconds, no muscle is flexed.
2. Stand up as normal and remain standing for 5 seconds.
3. Sit back down and remain sitting for another 5 seconds.

test1.csv - test5.csv: Amanda
test6.csv - test10.csv: Megan

To save the readings from Arduino's serial monitor, PuTTY was used.
PuTTY conditions:

- Serial COM3, Baud Rate/Speed: 115200, Printable output, Replace log file name
- Close serial monitor in Arduino IDE to avoid conflict on port

![Testing the muscle sensor in intended position in the center of the right thigh. Keep in mind its orientation with the logo.](muscle_sensor_test2.png)

IMU was tested and simulated by taping it to its approximate final position on a fanny pack.
![Simulated IMU test](imu_test1.png)

## Problems

Data gathered doesn't appear on the generated matlib plots comprehensibly.

## Discoveries

None

> Photo by [Rauf Allahverdiyev](https://www.pexels.com/@rauf-allahverdiyev-561368/) on [Pexels](https://www.pexels.com/)