---
title: November 16, 2026
description: Initialize testing phase.
slug: nov-16
date: 2026-11-16 00:00:00+0000
image: bg.jpg 
categories:
    - Testing
    - Debugging
tags:
    - November
weight: 0       # You can add weight to some posts to override the default sorting (date descending)
---

**Members**: Amanda, Megan

**Goal**: Test IMU (MPU6050) and MyoWare Muscle Sensor 2.0 with a breadboard and ESP32 WROOM32

## Accomplished

Muscle sensor works with ESP32 DevKit V1 with pins GND=GND, VIN=3v3, ENV=GPIO34

## Problems

Testing ESP32 WROOM32, but nothing was read.

- Switched to ESP32 DevKit V1, but got similar results.
- Concluded it wasn't a board issue.

Connections are too loose, I2C can't read addresses.

- Solder pin headers to MPU6050.
- Tested I2C connections using an I2C scanner for Arduino (easily found online).

## Discoveries

- MPU6050 emits a green light when it's ON.
- SCL=GPIO22, SDA=GPIO21, VIN=3v3, GND=GND
- Do NOT plug in laptop charger while testing the muscle sensor.
- Before applying EMG pads to skin, wipe area with alcohol wipes.
- All components fit in the initial housing design except rocker switch.

> Photo by [Rauf Allahverdiyev](https://www.pexels.com/@rauf-allahverdiyev-561368/) on [Pexels](https://www.pexels.com/)