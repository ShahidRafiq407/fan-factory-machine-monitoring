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
