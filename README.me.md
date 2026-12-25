# I2C Bus MITM & Lightweight Defense

![Status](https://img.shields.io/badge/Status-Ongoing_2027-f59e0b)
![Hardware](https://img.shields.io/badge/Hardware-ESP32_%7C_LM75_%7C_RP2040_Pico-0f172a)
![Security](https://img.shields.io/badge/Defense-HMAC_%7C_Nonce_%7C_Fail--Safe-2563eb)
![Tools](https://img.shields.io/badge/Tools-PulseView_%7C_Python-3776AB?logo=python&logoColor=white)

A hardware IoT security project investigating **Man-in-the-Middle (MITM)** attacks on the physical **I2C bus** of a smart rack cooling system, paired with lightweight cryptographic authentication (**Counter/Nonce + HMAC**) and a **fail-safe cooling policy**.

> **Project Status:** Proposal completed (`17 Dec 2026`). Hardware implementation, inline attack benchmarking, and cryptographic latency measurements are planned for **2027**.

---

## Problem Statement

The standard I2C protocol lacks built-in security mechanisms at the bus layer:

1. **No Authentication:** Any spliced device on the bus can impersonate the sensor address (`0x48`).
2. **No Integrity:** Temperature bytes can be altered silently in transit.
3. **No Freshness:** Old "cool" readings can be replayed indefinitely to suppress cooling.

Inspired by real-world cold-storage attacks where controllers trusted unverified readings, this project studies the same vulnerability on a physical **I2C** sensor link.

---

## System Architecture (Smart Rack Cooling)

- **Temperature Sensor (`LM75`):** Reads raw rack temperature over a local I2C link (`0x48`).
- **Sensor Node (`ESP32`):** Dual-interface node collecting sensor readings and exporting ground-truth telemetry over USB serial.
- **Controller (`ESP32`):** Verifies incoming I2C frames and drives the cooling **Relay & Fan**.
- **Cooling Policy:**
  - `ON` when temperature `> 30 °C`
  - `OFF` when temperature `< 28 °C`
  - `Timeout → Fan ON` (fail-safe)

---

## Threat Model (Inline MITM via RP2040 Pico)

An inline **Raspberry Pi Pico (`RP2040`)** spliced between the sensor node and the controller can execute five attack classes (e.g., real rack at `45 °C` while the controller sees `22 °C`):

1. **Listen:** Silently sniffs I2C traffic.
2. **Modify:** Rewrites `45 °C → 22 °C` to suppress the fan.
3. **Replay:** Resends recorded "cool" frames.
4. **Pre-play:** Harvests signed "cool" frames for later use.
5. **Delay / Drop:** Blocks or stalls sensor readings.

---

## Proposed Defense & Fail-Safe Policy

| Mode | Mechanism | Protection Scope |
| :--- | :--- | :--- |
| **D0 · Baseline** | Plaintext I2C | No protection (benchmark baseline) |
| **D1a · Counter + HMAC** | Monotonic counter + HMAC tag | Stops *Modify* & *Replay* (vulnerable to *Pre-play*) |
| **D1b · Nonce + HMAC** | Fresh controller challenge + HMAC | Stops *Modify*, *Replay*, and *Pre-play* |
| **Fail-Safe Policy** | Timeout handler | *Delay / Drop* → **Fan ON** when in doubt |

---

## Evaluation & Measurement Plan

- **RQ1 (Attack Impact):** Can an inline RP2040 Pico suppress cooling, and how fast does the rack overheat?
- **RQ2 (Crypto Defense):** Does `D1b` stop pre-play where `D1a` fails, and at what latency overhead?
- **RQ3 (Fail-Safe Policy):** Does *Fan ON on timeout* outperform *Keep last value* under drop/delay attacks?
- **Methodology:** `10` repeated trials per attack/defense configuration.
  - **USB Serial + Python CSV:** Logs ground-truth temperature vs. controller relay decision.
  - **Logic Analyzer (`PulseView`):** Captures exact I2C frame timing and crypto latency overhead.

---

## Planned Repository Structure

```text
I2C-Bus-MITM-Lightweight-Defense/
├── README.md
├── docs/
│   └── IoT_Security_Proposal.pdf
├── firmware/
│   ├── esp32_sensor_node/
│   ├── esp32_controller/
│   └── rp2040_mitm_pico/
└── analysis/
    └── serial_logger.py
```

---

## Contributors

- **Rima Kasem**
- **Jhenalyn Subol**