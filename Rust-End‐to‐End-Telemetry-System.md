## Problem statement

Embedded systems that produce sensor data are often siloed — the data lives on the device, is hard to access, and provides no persistent record. This project builds a complete, production-patterned telemetry pipeline in Rust: an STM32F3Discovery board reads onboard IMU sensors, applies onboard filtering to produce meaningful orientation data, and streams it over USB-UART to a host machine that ingests, timestamps, stores, and exposes the data via a REST API. 
