# ThirdHand IMU GY-85 Demo

This repository contains the minimum demo for reading a GY-85 9-axis IMU with a Seeed Studio XIAO ESP32S3.

## Completed Work

- ESP32S3 reads GY-85 through I2C
- I2C scan detects 0x1E, 0x53 and 0x68
- Serial output provides 9-axis IMU data:
  - ax, ay, az
  - gx, gy, gz
  - mx, my, mz
- Gyroscope static bias calibration is included
- Python can read serial data from COM5
- CSV logging is supported
- A basic 3D cube tilt visualizer is included

## Hardware

- MCU: Seeed Studio XIAO ESP32S3
- IMU: GY-85 9-axis IMU module
- Communication: I2C
- PC: Windows

## Wiring

| GY-85 | XIAO ESP32S3 |
|---|---|
| 3.3V | 3V3 |
| GND | GND |
| SDA | D4 / GPIO5 |
| SCL | D5 / GPIO6 |

## Notes

The current visualizer is a basic demo for verifying IMU data reading, serial data exposure, CSV logging and tilt visualization.

It is not a final high-precision AHRS attitude estimation system. For more accurate 3D orientation tracking, further work is needed:

- coordinate frame calibration
- magnetometer calibration
- sensor fusion algorithm
- multi-IMU support
- UDP/WebSocket external interface
