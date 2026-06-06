# RTOS Data Logger

Production-style embedded data acquisition and logging system built on the ESP32-S2 using ESP-IDF and FreeRTOS.

This project demonstrates real-time task scheduling, deterministic sensor sampling, inter-task communication, buffered storage, fault handling, and modular firmware architecture.

---

## Overview

The goal of this project is to design and implement an embedded data logging platform that behaves like a real industrial firmware system rather than a simple microcontroller demo.

The system periodically samples multiple sensors, packages the data into structured records, transfers records between tasks using FreeRTOS queues, and logs data to removable storage while maintaining deterministic timing.

---

## Hardware

### Microcontroller

- ESP32-S2
- ESP-IDF v5.x
- FreeRTOS

### Sensors

- BNO055 IMU
- DHT22 Temperature and Humidity Sensor
- Photoresistor (Ambient Light Sensor)

### Peripherals

- MicroSD Card Module (SDSPI)
- Character LCD
- Four User Buttons

---

## System Features

### Data Acquisition

- IMU sampling at 50 Hz
- Light sensor sampling at 10 Hz
- Temperature/Humidity sampling at 1 Hz
- Timestamped records
- Deterministic scheduling

### Logging

- Buffered record storage
- CSV output
- Binary format support (future)
- File rotation support
- Periodic flush policy
- SD card fault handling

### User Interface

LCD status display:

- System state
- Logging status
- SD card status
- Error indicators

### Command Interface

Planned CLI commands:

```text
status
start
stop
set rate
list files
format sd
```

---

## Architecture

### High-Level Design

```text
+-------------------+
| Acquisition Task  |
| (Timing Critical) |
+---------+---------+
          |
          | sample_t
          v
+-------------------+
| FreeRTOS Queue    |
| Buffered Records  |
+---------+---------+
          |
          v
+-------------------+
| Logger Task       |
| Storage Interface |
+---------+---------+
          |
          v
+-------------------+
| SD Card           |
+-------------------+

        |
        +----------------+
        |                |
        v                v

+---------------+  +---------------+
| LCD UI Task   |  | CLI Task      |
+---------------+  +---------------+
```

---

## Design Principles

### Separation of Concerns

Sensor acquisition never writes directly to the SD card.

The logger is the only task allowed to perform file operations.

User interface functionality is isolated from timing-critical operations.

---

### Deterministic Sampling

Sensor acquisition executes on a fixed schedule using FreeRTOS periodic task scheduling.

Timing consistency is prioritized over throughput.

Sampling jitter is measured and tracked.

---

### Buffered Logging

Data is transferred between tasks through a FreeRTOS queue.

Benefits include:

- Isolation from SD card latency
- Reduced risk of missed samples
- Controlled handling of storage stalls

---

### Explicit State Machine

The firmware operates through a defined state model.

```text
INIT
  |
  v
IDLE
  |
  v
LOGGING
  |
  v
ERROR
```

All transitions are explicit and observable.

---

### Fault Handling

The system is designed to detect and respond to:

- SD card removal
- Queue overflow
- Sensor timeout
- Write failures
- Initialization failures

The firmware must never deadlock.

---

## Software Components

| Module | Responsibility |
|----------|---------------|
| Acquisition Task | Sensor sampling |
| Logger Task | Storage operations |
| LCD Task | Status display |
| CLI Task | User commands |
| State Manager | System state transitions |

---

## Inter-Task Communication

Sensor data is transferred using FreeRTOS queues.

Each queue element consists of a structured sample record.

Example data contract:

```c
typedef struct
{
    uint32_t sequence;
    int64_t timestamp_us;

    float imu_x;
    float imu_y;
    float imu_z;

    float temperature_c;
    float humidity_pct;

    uint16_t light_raw;

} sample_t;
```

*Structure subject to change during development.*

---

## Logging Format

### CSV

```csv
timestamp,imu_x,imu_y,imu_z,temp_c,humidity,light
```

### Binary (Future)

Packed records for improved storage efficiency.

---

## Development Roadmap

### Stage 1 — RTOS Skeleton

Objectives:

- Define `sample_t`
- Create queue topology
- Fake data generation
- Console logging
- Validate task separation

Success Criteria:

- Deterministic acquisition task
- Queue-based communication
- Logger receives and processes records

---

### Stage 2 — Sensor Integration

Objectives:

- Integrate BNO055
- Integrate DHT22
- Integrate light sensor
- Measure timing jitter

Success Criteria:

- Stable sampling rates
- Verified sensor operation

---

### Stage 3 — SD Logging

Objectives:

- SDSPI initialization
- File creation
- Buffered writes
- Flush policy implementation

Success Criteria:

- Reliable storage
- Fault detection and recovery

---

### Stage 4 — UI and CLI

Objectives:

- LCD status display
- Button handling
- UART command parser

Success Criteria:

- Interactive system operation

---

### Stage 5 — Fault Injection

Objectives:

- SD removal testing
- Artificial logger delays
- Sensor disconnect testing

Success Criteria:

- Graceful fault recovery
- No system deadlocks

---

## Fault Injection Tests

### SD Card Removal

Expected behavior:

- Detect removal
- Stop logging safely
- Transition to ERROR state

### Queue Overflow

Expected behavior:

- Increment overflow counter
- Raise fault condition
- Preserve acquisition timing

### Sensor Failure

Expected behavior:

- Continue logging available channels
- Report missing sensor

---

## Engineering Constraints

- ESP-IDF only
- FreeRTOS
- SDSPI storage interface
- Single SD writer task
- No dynamic allocation in timing-critical paths
- Deterministic acquisition scheduling
- Static allocation preferred where practical

---

## Learning Objectives

This project is intended to demonstrate:

- FreeRTOS task design
- Producer-consumer architectures
- Real-time scheduling
- Queue-based communication
- Fault handling strategies
- Embedded state machines
- Firmware modularization
- Timing analysis
- Embedded system validation

---

## Current Status

**Stage 1: RTOS Architecture Bring-Up**

Current focus:

- Queue topology
- Task creation
- Deterministic scheduling
- Data contract design
- Architecture validation

---

## Build Environment

- ESP-IDF v5.x
- C17
- CMake
- ESP32-S2

Build:

```bash
idf.py build
```

Flash:

```bash
idf.py -p <PORT> flash
```

Monitor:

```bash
idf.py -p <PORT> monitor
```

Example:

```bash
idf.py -p /dev/cu.usbmodem101 flash monitor
```
