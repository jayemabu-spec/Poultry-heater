# Poultry Heater Controller

## Embedded Engineering Project

A poultry incubator heating controller designed with KiCad EDA suite, featuring ATtiny85 microcontroller, temperature monitoring, and relay-based heating control for poultry farming applications.

## Project Overview

This project demonstrates embedded systems design from schematic capture through PCB layout, including:

- **12V DC heater control** for poultry incubators
- **ATtiny85-20SU** microcontroller for temperature-regulated heating
- **DHT11** digital temperature and humidity sensor
- **G5LE-14 relay** for switching heater power
- **Terminal block connector** (WJ500V-5.08-2P) for heater connection
- **External fuse/thermostat** requirement noted in design

## PCB Design

**KiCad Version**: Designed in KiCad with professional PCB layout

**Board Features**:
- Compact PCB design for incubator mounting
- High-current traces for heater paths
- Relay footprint for G5LE-14 5VDC relay
- Terminal block connector for heater power input
- ISP programming header (PZ254V-12-6P) for firmware updates

**Schematic Components**:
- ATtiny85-20SU MCU for temperature-regulated control
- DHT11 sensor for temperature/humidity monitoring
- 2N7002K MOSFET for signal switching
- 10k resistor for pull-up/down
- 100nF and 10uF capacitors for power filtering
- 5V power regulation flags
- G5LE-14 5VDC relay with coil and contacts
- WJ500V-5.08-2P terminal block for heater connection
- DHT11 symbol with data, VDD, and GND pins

**PCB Images**:

<div align="center">
  <img src="top.png" alt="PCB Top View" width="400"/>
  <br>
  <img src="front.png" alt="PCB Front View" width="400"/>
</div>

<sub>Top image = PCB top view; Front image = PCB front panel view showing component layout</sub>

## Embedded Firmware

- ATtiny84/AVR temperature-regulated heating algorithm
- DHT11 sensor reading with error handling
- Relay switching for heater ON/OFF control
- ISP programming interface for firmware updates
- 12V DC heater power management

## Getting Started

### Hardware Requirements
- KiCad 7.0 or later for PCB editing
- ATtiny85-20SU microcontroller
- DHT11 temperature/humidity sensor
- G5LE-14 5VDC relay
- 12V DC heater supply
- WJ500V-5.08-2P terminal block
- Standard electronic components

### Software Requirements
- KiCad EDA for design files
- AVR ISP programmer (e.g., USBasp) for firmware flashing
- Git for version control

## License

MIT License - Free to use and modify for educational and commercial purposes.

---

*Designed for poultry farming applications - automated temperature control for incubators and brooding chambers. External high-limit thermostat and fuse required for safety compliance.*