# Fan Factory Machine Monitoring

ESP32 monitor that flags heat or vibration events, displays machine status and publishes telemetry to a web endpoint.

**Stage** · Firmware demonstrator

## System overview

```mermaid
flowchart TD
    n0["Temperature and vibration sensors"] --> n1["ESP32 status logic"]
    n1["ESP32 status logic"] --> n2["Relay and local indicators"]
    n2["Relay and local indicators"] --> n3["HTTP telemetry"]
```

## Project notes

- The demonstrator reads a DHT temperature sensor and an SW420 vibration sensor. Status indicators and the relay output follow the configured states.
- The current reading is simulated in this version.

## Pin assignments

| Board | Signal | Pin | Notes |
| --- | --- | --- | --- |
| ESP32 Dev Module | DHT11 data | GPIO4 | Temperature input. |
| ESP32 Dev Module | SW420 vibration input | GPIO34 | Digital vibration input. |
| ESP32 Dev Module | Relay command | GPIO33 | Controller logic output. |
| ESP32 Dev Module | Green / yellow / red indicators | GPIO25 / GPIO26 / GPIO27 | Normal, warning and stress state indicators. |
| ESP32 Dev Module | Buzzer | GPIO14 | Stress-state alert output. |

## Setup and verification

1. Exercise temperature and vibration states on a low-voltage test fixture with machine power disconnected.
2. Check the status indicators and the LCD or serial display against the expected state.
3. Use an operator-owned test endpoint when reviewing telemetry. The current reading is simulated.

## Configuration notes

- Pin source: src/main.cpp, SHA-256 prefix dc6e412a0c84. The LCD address is explicit but this revision relies on the framework default I2C GPIOs, which are omitted here.
