# Huber Iván Fuentes

**Edge & Industrial IoT Engineer · HIL Test Automation · Embedded Firmware (`STM32 C/C++`) · PLC/SCADA & OT Networks**

Mechatronics Engineer based in Cali, Colombia (`UTC-5` · full US EST/CST overlap) with 4+ years bridging plant-floor PLC/SCADA systems and modern software engineering — from bare-metal `STM32` firmware and fieldbus gateways to containerized Linux/Python edge pipelines and automated Hardware-in-the-Loop (`HIL`) test benches.

---

## Featured Engineering Repositories (75 Automated Tests in CI)

| Repository | Verified Engineering Scope | Exact Repo Stack | CI Verification |
| :--- | :--- | :--- | :--- |
| [**iiot-edge-protocol-monitor**](https://github.com/Hark0616/iiot-edge-protocol-monitor) | Multi-PLC Modbus TCP-to-MQTT edge gateway (`deadband`, `heartbeat`, `GOOD`/`STALE`/`BAD` quality), SQLite WAL FIFO store-and-forward buffer & pure-Python binary `.pcap` analyzer (`Ethernet II` + `802.1Q/802.1ad` VLAN → `IPv4` → `TCP` → `MBAP/PDU`). | `Python 3.11` (stdlib), `Docker` / `Docker Compose`, `Mosquitto`, `SQLite`, `paho-mqtt`, `pytest` | **11 tests** + CLI PCAP smoke check [![CI](https://github.com/Hark0616/iiot-edge-protocol-monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/Hark0616/iiot-edge-protocol-monitor/actions/workflows/ci.yml) |
| [**modbus-hil-actuator-bench**](https://github.com/Hark0616/modbus-hil-actuator-bench) | Automated Linux HIL bench with continuous-time valve physics (`dt`-invariant kinematics, backlash, thermal RC), out-of-band `PlantController` fault injection, async Modbus TCP fault proxy + `.pcap`/`.jsonl` wire tracer, virtual RS-485 bus, register-contract/tearing checks, SQLite regression gate & SVG/HTML/JUnit reports. | `Python 3.11`, `PyModbus`, `pyserial`, `asyncio`, `SQLite`, `pytest` | **24 tests** + TCP/RTU bench & `compare` gate [![CI](https://github.com/Hark0616/modbus-hil-actuator-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/Hark0616/modbus-hil-actuator-bench/actions/workflows/ci.yml) |
| [**stm32-industrial-actuator-fw**](https://github.com/Hark0616/stm32-industrial-actuator-fw) | Deterministic `C11` valve-actuator firmware with link-enforced zero dynamic allocation (`malloc=0/free=0/calloc=0`): anti-windup PID with slew/stiction, $I^2t$ + 10 ms safety FSM, lock-free SPSC ISR ring buffer, Modbus RTU `FC03/04/06/16` (`T1.5`/`T3.5`, `CRC-16`), N-bank wear-leveling CRC-32 NVM, DC-geared backlash SIL physics + SQLite gate & dual bare-metal ARM Cortex-M4F targets (`STM32F407VG`, `STM32F401CC`, ~14 KB Flash, 368 B worst-case static stack). | Pure `C11` (`-Wall -Wextra -Werror`), `GCC ASan/UBSan`, `-fanalyzer`, `arm-none-eabi-gcc`, `Python` SIL gate | **40 C11 unit tests** (ASan/UBSan) + `-fanalyzer` + SIL gate + dual ARM ELF [![CI](https://github.com/Hark0616/stm32-industrial-actuator-fw/actions/workflows/ci.yml/badge.svg)](https://github.com/Hark0616/stm32-industrial-actuator-fw/actions/workflows/ci.yml) |

> **Scope note:** Public portfolio repositories are clean-room reference implementations (`Python` stdlib/`PyModbus`/`SQLite` and pure `C11` bare-metal). In production R&D and industrial plant projects, I also work with `FreeRTOS`, `C++`, `Scapy`, `Pandas`, `PostgreSQL`, `PROFIBUS DP-V0`, `EtherNet/IP`, `Rockwell Studio 5000`, `Schneider M580/TM221`, and `AVEVA Edge`.

---

## Core Engineering Stack

* **Edge, Linux & Containers:** `Python` (`PyModbus`, `pytest`, `Scapy`, `Pandas`) · `Linux` (`Debian/Ubuntu`, `Raspberry Pi`, `Bash`) · `Docker` / `Docker Compose` · `SQLite` · `PostgreSQL` · `GitHub Actions`
* **Industrial Protocols & OT Networks:** `Modbus RTU/TCP` · `MQTT` (`Mosquitto`, `Paho`) · `EtherNet/IP` · `PROFIBUS DP-V0 (GSD)` · `PROFINET` · `RS-485 / UART` · `Wireshark / PCAP` · `802.1Q VLANs` · `Purdue / ISA/IEC 62443`
* **HIL Test Automation & Embedded Systems:** `Hardware-in-the-Loop (HIL)` · `STM32 (ARM Cortex-M)` · `Embedded C / C++` (`bare-metal/HAL`, `FreeRTOS`) · `Altium Designer` (`DFM/DFT`) · `ST-LINK / SWD`
* **Industrial Automation (PLC / SCADA):** `Rockwell Studio 5000` · `Schneider EcoStruxure (M580 / TM221 / M241)` · `AVEVA Edge` (`VBScript`) · `FactoryTalk View` · `AutoCAD Electrical` · `FAT/SAT`

---

## Connect

* **LinkedIn:** [linkedin.com/in/huber-fuentes](https://www.linkedin.com/in/huber-fuentes/)
* **Email:** `huber0616@gmail.com`
* **Availability:** Open to remote international roles (`UTC-5` · English daily collaboration with U.S. engineering teams)
