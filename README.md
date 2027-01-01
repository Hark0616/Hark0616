# Huber Iván Fuentes

**Edge & Industrial IoT Engineer | Python, Linux, Docker | HIL Test Automation & STM32 C/C++**

Mechatronics Engineer in Cali, Colombia (`UTC-5`, full US EST/CST overlap). After two years commissioning factory PLCs, SCADA, and OT networks, I moved into industrial R&D: Dockerized Python edge services on Linux, Raspberry Pi HIL test benches, and STM32 C/C++ valve-actuator firmware.

---

## Public Repositories (75 Automated CI Tests)

| Repository | What It Does | Exact Repo Stack | CI Status |
| :--- | :--- | :--- | :--- |
| [**iiot-edge-protocol-monitor**](https://github.com/Hark0616/iiot-edge-protocol-monitor) | Polls multiple Modbus TCP PLCs into Mosquitto MQTT over Docker Compose with deadband/heartbeat filtering, `GOOD`/`STALE`/`BAD` quality states, and a SQLite WAL FIFO buffer for WAN outages. Includes a zero-dependency Python binary `.pcap` parser (`Ethernet II` + `802.1Q/802.1ad` VLAN -> `IPv4` -> `TCP` -> `MBAP/PDU`). | `Python 3.11` (stdlib), `Docker` / `Docker Compose`, `Mosquitto`, `SQLite`, `paho-mqtt`, `pytest` | **11 tests** + CLI PCAP smoke check [![CI](https://github.com/Hark0616/iiot-edge-protocol-monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/Hark0616/iiot-edge-protocol-monitor/actions/workflows/ci.yml) |
| [**modbus-hil-actuator-bench**](https://github.com/Hark0616/modbus-hil-actuator-bench) | Runs automated Linux HIL tests for valve actuators. Combines a continuous plant model (`dt`-invariant motion, gearbox backlash, RC thermal rise) and out-of-band fault injection (`PlantController`) with an async Modbus TCP fault proxy + `.pcap`/`.jsonl` tracer, virtual RS-485 bus, word-order tearing checks, SQLite baseline gating, and SVG/HTML/JUnit reports. | `Python 3.11`, `PyModbus`, `pyserial`, `asyncio`, `SQLite`, `pytest` | **24 tests** + TCP/RTU bench & `compare` gate [![CI](https://github.com/Hark0616/modbus-hil-actuator-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/Hark0616/modbus-hil-actuator-bench/actions/workflows/ci.yml) |
| [**stm32-industrial-actuator-fw**](https://github.com/Hark0616/stm32-industrial-actuator-fw) | Bare-metal `C11` valve-actuator firmware with dynamic allocation blocked at link time (`-Wl,--defsym=malloc=0`, `free=0`, `calloc=0`). Implements anti-windup PID with slew/stiction handling, an I²t + 10 ms safety FSM, lock-free SPSC ISR ring buffer, Modbus RTU `FC03/04/06/16` (`T1.5`/`T3.5`, `CRC-16`), N-bank wear-leveling CRC-32 NVM, and a Python backlash SIL gate. Cross-compiles to `STM32F407VG` and `STM32F401CC` (~14 KB Flash, 368 B max static stack). | Pure `C11` (`-Wall -Wextra -Werror`), `GCC ASan/UBSan`, `-fanalyzer`, `arm-none-eabi-gcc`, `Python` SIL gate | **40 C11 unit tests** (ASan/UBSan) + `-fanalyzer` + SIL gate + dual ARM ELF [![CI](https://github.com/Hark0616/stm32-industrial-actuator-fw/actions/workflows/ci.yml/badge.svg)](https://github.com/Hark0616/stm32-industrial-actuator-fw/actions/workflows/ci.yml) |

> **Scope note:** The public repositories above are clean-room reference projects built with minimal dependencies (`Python` stdlib/`PyModbus`/`SQLite` and bare-metal `C11`). In production R&D and plant projects, I also use `FreeRTOS`, `C++`, `Scapy`, `Pandas`, `PostgreSQL`, `PROFIBUS DP-V0`, `EtherNet/IP`, `Rockwell Studio 5000`, `Schneider M580/TM221`, and `AVEVA Edge`.

---

## Technical Stack

* **Edge, Linux & Containers:** `Python` (`PyModbus`, `pytest`, `Scapy`, `Pandas`), `Linux` (`Debian/Ubuntu`, `Raspberry Pi`, `Bash`), `Docker` / `Docker Compose`, `SQLite`, `PostgreSQL`, `GitHub Actions`
* **Industrial Protocols & OT Networks:** `Modbus RTU/TCP`, `MQTT` (`Mosquitto`, `Paho`), `EtherNet/IP`, `PROFIBUS DP-V0 (GSD)`, `PROFINET`, `RS-485 / UART`, `Wireshark / PCAP`, `802.1Q VLANs`, `Purdue / ISA/IEC 62443`
* **HIL Testing & Embedded Systems:** `Hardware-in-the-Loop (HIL)`, `STM32 (ARM Cortex-M)`, `Embedded C / C++` (`bare-metal/HAL`, `FreeRTOS`), `Altium Designer` (`DFM/DFT`), `ST-LINK / SWD`
* **PLC & SCADA:** `Rockwell Studio 5000`, `Schneider EcoStruxure (M580 / TM221 / M241)`, `AVEVA Edge` (`VBScript`), `FactoryTalk View`, `AutoCAD Electrical`, `FAT/SAT`

---

## Contact

* **LinkedIn:** [linkedin.com/in/huber-fuentes](https://www.linkedin.com/in/huber-fuentes/)
* **Email:** `huber0616@gmail.com`
* **Availability:** Open to remote roles (`UTC-5`, daily English collaboration with U.S. engineering teams)
