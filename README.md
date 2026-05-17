# Low-Voltage Traction Inverter Emulator
### SVPWM-Driven PMSM with Field-Oriented Control and CAN Telemetry

> A benchtop 3-phase inverter emulating the core control architecture of a production EV traction drive. Hand-written FOC (not ST's Motor Control SDK), SVPWM with 7-segment center-aligned sequencing at 20 kHz, and CAN 2.0B telemetry with a custom DBC file.

**Status:** 🟡 In Progress — hardware procurement and bringup phase

---

## Overview

This project implements the same fundamental control architecture found in production electric vehicle traction inverters, scaled down to a safe, bench-friendly 12V system. It is designed as a portfolio centerpiece targeting  power electronics roles in traction inverter, OBC, DC-DC converter, and e-drive systems.


**What makes this different from typical student projects:**
- FOC written from scratch — no ST Motor Control SDK or black-box libraries
- SVPWM (7-segment center-aligned), not sinusoidal PWM
- CAN 2.0B telemetry with a custom `.dbc` file, not UART debug output
- Automotive-grade safety considerations (hardware overcurrent, shoot-through lockout, dead-time insertion) documented and verified on oscilloscope
- Professional documentation package including theory, build guide, and measured results

---

## Skills Demonstrated

| Domain | Skills |
|---|---|
| Power Electronics | 3-phase inverter design, gate driver integration, MOSFET switching, dead-time insertion |
| Motor Control | FOC, Clarke/Park transforms, PI current controllers with anti-windup, SVPWM |
| Embedded Firmware | STM32 HRTIM, ADC synchronization, SPI (encoder), bare-metal C |
| Automotive Systems | CAN 2.0B, custom DBC file, SavvyCAN monitoring, functional safety mindset |
| Control Theory | Loop bandwidth design, pole-zero cancellation, phase margin verification |

---

## System Architecture

```
┌─────────────────────────────────────────────────────┐
│                  STM32G474RE (NUCLEO)                │
│                                                     │
│  ┌──────────┐   SVPWM    ┌───────────────────────┐  │
│  │   FOC    │ ─────────► │  HRTIM (6 channels)   │  │
│  │ Id/Iq PI │            └──────────┬────────────┘  │
│  └────┬─────┘                       │               │
│       │ Clarke/Park                 │ PWM signals   │
│       │                             ▼               │
│  ┌────┴─────┐            ┌───────────────────────┐  │
│  │   ADC    │ ◄────────  │  BOOSTXL-DRV8301      │  │
│  │ (3-phase │  currents  │  Gate Driver + Inverter│  │
│  │ currents)│            └──────────┬────────────┘  │
│  └──────────┘                       │               │
│                                     │ 3-phase AC    │
│  ┌──────────┐   SPI                 ▼               │
│  │ AS5047P  │ ──────► rotor   ┌──────────┐          │
│  │ Encoder  │        angle    │  PMSM    │          │
│  └──────────┘                 │  Motor   │          │
│                               └──────────┘          │
│  ┌──────────┐                                       │
│  │ CAN 2.0B │ ──────► CANable ──► SavvyCAN          │
│  │ 500 kbps │         adapter     dashboard         │
│  └──────────┘                                       │
└─────────────────────────────────────────────────────┘
```

---

## Technical Specifications

### Control

| Parameter | Value |
|---|---|
| Inner loop (current) | FOC — Id/Iq PI controllers, 20 kHz execution |
| Outer loop (speed) | Optional PI controller, 1 kHz execution |
| Modulation | SVPWM — 7-segment center-aligned sequence |
| Switching frequency | 20 kHz |
| Target bandwidth | 2000 rad/s (~318 Hz) |
| Phase margin | 60° |
| PI tuning method | Pole-zero cancellation using measured Rs, Ls |
| Anti-windup | Back-calculation method |
| Cross-coupling | Decoupling terms included in voltage output |

### Hardware

| Component | Part | Cost |
|---|---|---|
| Microcontroller | NUCLEO-G474RE (STM32G474RE)
| Gate Driver + Inverter | BOOSTXL-DRV8301
| Motor | Turnigy D2836/9 BLDC (24V, 8-pole)
| Magnetic Encoder | AS5047P Breakout Board
| DC Power Supply | 12V 5A adapter
| Fuse + Holder | 3A fast-blow inline
| CAN Adapter | CANable (candleLight firmware)
| Wiring & connectors | Assorted

### Power Stage

| Parameter | Value |
|---|---|
| Supply voltage | 12V DC |
| Max DC voltage | 24V DC |
| Current sensing | 3× low-side shunt resistors, DRV8301 amplifiers |
| ADC sampling | Synchronized to V0 vector (center of PWM period) |
| Protection | Hardware overcurrent (cycle-by-cycle), shoot-through lockout, dead-time insertion |

### Telemetry

| Parameter | Value |
|---|---|
| Protocol | CAN 2.0B |
| Baud rate | 500 kbps |
| DBC file | Custom — included in `/can/` |
| Monitoring | SavvyCAN via CANable adapter |

---

## Repository Structure

```
├── firmware/               # STM32 firmware (STM32CubeIDE project)
│   ├── Core/
│   │   ├── Src/
│   │   │   ├── foc.c       # Field-Oriented Control implementation
│   │   │   ├── svpwm.c     # Space Vector PWM
│   │   │   ├── encoder.c   # AS5047P SPI driver
│   │   │   ├── can.c       # CAN telemetry
│   │   │   └── main.c
│   │   └── Inc/
│   └── ...
├── can/
│   └── inverter.dbc        # Custom DBC file for SavvyCAN
├── simulation/             # Control loop design (MATLAB / GNU Octave)
│   ├── current_loop.m      # PI tuning and bandwidth verification
│   └── bode_plots/
├── docs/
│   ├── DOCUMENTATION.md    # Full theory, build guide, test results
│   └── oscilloscope/       # Scope captures (step response, SVPWM, dead-time)
└── README.md
```

---

## Getting Started

### Prerequisites

- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) — firmware development
- [SavvyCAN](https://savvycan.com/) — CAN bus monitoring
- [GNU Octave](https://octave.org/) or MATLAB — control loop simulation
- CANable adapter with candleLight firmware

### Hardware Setup

1. Connect BOOSTXL-DRV8301 to NUCLEO-G474RE per the pin mapping in `docs/DOCUMENTATION.md`
2. Wire AS5047P encoder via SPI (see docs for pinout)
3. Connect CANable adapter to STM32 CAN pins and PC USB
4. Power from 12V DC supply via inline 3A fuse
5. Connect motor phases to DRV8301 output terminals

### Firmware

```bash
git clone https://github.com/Holmberg18/lv-traction-inverter-emulator
```

Open `firmware/` as a project in STM32CubeIDE, build, and flash via ST-Link on the NUCLEO board.

### CAN Telemetry

1. Open SavvyCAN
2. Connect CANable adapter at 500 kbps
3. Load `can/inverter.dbc` for signal decoding
4. Run firmware — telemetry streams automatically on startup

---

## Safety

> ⚠️ All voltages in this system are ≤ 24V DC. This project is designed for safe operation in a home office environment.

- Maximum supply voltage: **24V DC**
- Inline fuse: **3A fast-blow** on DC input
- Emergency stop: hardware switch on DC bus
- Firmware shoot-through protection: software interlock on complementary PWM pairs
- Hardware overcurrent: cycle-by-cycle protection via DRV8301 overcurrent comparator
- Dead-time insertion: configured in HRTIM, verified on oscilloscope

---

## Performance Targets

| Metric | Target | Status |
|---|---|---|
| Current loop bandwidth | 2000 rad/s (~318 Hz) | 🔲 Pending |
| Phase margin | ≥ 60° | 🔲 Pending |
| Switching frequency | 20 kHz | 🔲 Pending |
| Phase current THD | < 5% | 🔲 Pending |
| Dead-time verified on scope | Yes | 🔲 Pending |
| CAN telemetry streaming | Yes | 🔲 Pending |

---

## Roadmap

- [x] System design and BOM finalization
- [x] Control loop design and simulation (Octave)
- [x] README and documentation drafted
- [x] Hardware procurement
- [ ] PCB/wiring assembly and bench setup
- [ ] STM32 HRTIM + ADC configuration
- [ ] SPI encoder driver (AS5047P)
- [ ] SVPWM implementation and scope verification
- [ ] FOC inner loop (Clarke/Park + PI controllers)
- [ ] CAN telemetry + DBC file
- [ ] Step response measurement and bandwidth verification
- [ ] Dead-time verification on oscilloscope
- [ ] Demo video

---


## Author

**Jon Holmberg**
MS Electrical & Computer Engineering · University of Colorado Boulder
Copenhagen, Denmark · [holmberg18@gmail.com](mailto:holmberg18@gmail.com) · [jonholmberg.dev](https://jonholmberg.dev)
