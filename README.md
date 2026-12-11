# ESP32-WROOM-32 Tracker – PCB Design

## Project Overview

This project involves designing a compact, dual-layer PCB integrating an ESP32 microcontroller, MPU6050 motion sensor, USB-C programming interface, and LiPo battery charging and power management circuitry.

The board is designed to support USB-C programming, dual power input (USB-C or external battery), and motion sensing through the MPU6050.

The schematic and PCB layout were developed using **KiCad**, with emphasis on compact component placement, efficient routing, and essential circuit integration.

## Key Features

- ESP32-WROOM-32D microcontroller with Wi-Fi and Bluetooth capabilities.
- MPU6050 6-axis accelerometer and gyroscope integration through I2C.
- USB Type-C interface for programming and power input.
- CH340C USB-to-UART bridge for ESP32 programming.
- TP4056-based LiPo battery charging circuit.
- AP2112K 3.3V voltage regulation.
- Dual-layer PCB with a dedicated bottom-layer ground plane.

## Components Used

| Component | Purpose |
|---|---|
| ESP32-WROOM-32D | Main microcontroller |
| MPU6050 | Motion sensing |
| CH340C | USB-to-UART communication |
| TP4056 | LiPo battery charging |
| AP2112K-3.3 | 3.3V voltage regulation |
| USB Type-C | Programming and power input |
| BC847 Transistors | Auto-reset circuitry |

## Design Tools

- KiCad – Schematic Design and PCB Layout
- Gerber Generation – PCB Manufacturing Files

## Design Implementation

1. **Schematic Design:** Developed the circuit schematic integrating the ESP32, MPU6050, USB-to-UART interface, and power management circuitry.

2. **Component Placement:** Arranged components to maintain a compact PCB layout while considering USB connectivity, power circuitry, and ESP32 antenna clearance.

3. **PCB Routing:** Designed a two-layer PCB with signal routing and a dedicated bottom-layer GND copper plane.

4. **Design Verification:** Performed Design Rule Checks (DRC) to verify clearances, track widths, and connectivity.

## Verification and Manufacturing

- DRC completed with 0 errors and 0 unconnected items, as documented in the design overview.
- Gerber and drill files generated for PCB manufacturing.

## Design Previews

Add schematic, PCB top-view, and PCB bottom-view images here.

## Project Documentation

Refer to the accompanying project overview PDF for component details, design methodology, BOM, and PCB layout documentation.

---

**Tools:** KiCad | **Domain:** Embedded Hardware | PCB Design
