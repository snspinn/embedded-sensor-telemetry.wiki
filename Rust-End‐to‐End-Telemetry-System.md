## Problem statement

Embedded systems that produce sensor data are often siloed — the data lives on the device, is hard to access, and provides no persistent record. This project builds a complete, production-patterned telemetry pipeline in Rust: an STM32F3Discovery board reads onboard IMU sensors, applies onboard filtering to produce meaningful orientation data, and streams it over USB-UART to a host machine that ingests, timestamps, stores, and exposes the data via a REST API. 

## Core Features
### Firmware — Sensor Reading

The firmware reads all three onboard sensors:

- LSM303DLHC — accelerometer and magnetometer
- L3GD20 — gyroscope

All three sensor streams are read continuously on the embedded device using Embassy's async peripheral abstractions.

### Firmware — Complementary Filter & Orientation

A complementary filter runs on-device, fusing accelerometer and gyroscope data to compute roll and pitch angles. This reduces noise and ensures only meaningful, filtered data leaves the device — not raw ADC noise.

### Firmware — UART Streaming

The firmware serializes each data packet (raw sensor values + computed orientation) and transmits it over UART via the USB connection to the host machine at a fixed baud rate.

### Host Service — UART Ingestion & Enrichment

A long-running Rust host service listens on the USB-UART serial port, deserializes incoming packets, and enriches each reading with a host-side UTC timestamp on receipt.

### Host Service — TimescaleDB Storage

The enriched data is written to a local [TimescaleDB](https://github.com/timescale/timescaledb) (community edition) instance. The time-series table stores both raw sensor readings and computed orientation angles per packet.

### REST API — Query Interface

The host service exposes a REST API with two endpoints:

- Get last N readings — returns the most recent N data packets.
- Get readings by time range — returns all packets between a start and end timestamp.