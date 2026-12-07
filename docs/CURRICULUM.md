# Embedded Engineering Curriculum

This curriculum combines the MRC Training Center themes with a staged engineering learning path. Treat the sequence as a guide; do not skip prerequisites just to reach advanced tools.

## Stage 0 — Engineering workflow

**Learn:** Git, GitHub, command line, compiler/toolchain basics, reading technical documentation, issue tracking and technical writing.

**Practice:** Create a small repository, use branches, write meaningful commits, build from a clean checkout and document setup.

**Evidence:** Reproducible build instructions, clean commit history and a useful README.

## Stage 1 — C and data structures

**Topics**
- Types, operators, control flow, functions and scope.
- Arrays, strings, pointers, pointer arithmetic and function pointers.
- Structures, unions, enums and bitwise operations.
- Stack, heap, lifetime, allocation and memory safety.
- Linked lists, stacks, queues, ring buffers and basic algorithms.
- Compiler warnings, debugging and unit tests.

**Practice:** Implement a bounded circular buffer, bit-mask helpers and a robust input parser.

**Industry connection:** Firmware data paths, UART buffers, register access, protocol parsing and memory-constrained systems.

## Stage 2 — C++ foundations

**Topics**
- Classes, objects, encapsulation, inheritance and polymorphism.
- References, const correctness, RAII and object lifetime.
- Templates and standard library containers/algorithms.
- Error handling and resource ownership.
- Embedded-oriented C++ design and compile-time constraints.

**Practice:** Implement a small host-side sensor or device abstraction and test it.

**Industry connection:** Firmware architecture, reusable components, test tools and systems software.

## Stage 3 — Electronics and MCU foundations

**Topics**
- Binary/hexadecimal, digital logic and basic electronics refresh.
- MCU architecture, CPU registers, memory map, clock/reset and boot flow.
- GPIO, timers, interrupts, ADC, DAC, PWM and watchdog.
- Sensor interfaces, signal conditioning and electrical limits.
- Datasheet and reference-manual reading.

**Practice:** Read a selected MCU datasheet and document a GPIO/timer experiment.

**Industry connection:** Board bring-up, hardware-software integration and peripheral control.

## Stage 4 — Embedded C and drivers

**Topics**
- Volatile and memory-mapped I/O (understand its limits).
- Register masks and safe register updates.
- Bare-metal superloop and interrupt-driven design.
- UART, SPI and I2C drivers.
- HAL versus register-level implementation.
- Driver APIs, error handling, timeouts and state machines.

**Practice:** Implement and test one peripheral at a time on an identified board.

**Industry connection:** Firmware development, peripheral drivers, HAL and board support.

## Stage 5 — RTOS and real-time engineering

**Topics**
- Tasks/threads, scheduling, priorities and timing.
- Queues, semaphores, mutexes, event groups and timers.
- Interrupt-to-task communication.
- Race conditions, deadlocks, stack sizing and watchdog recovery.
- Latency, jitter and deadline reasoning.

**Practice:** Build a multi-task sensor acquisition and telemetry demo; record timing measurements.

**Industry connection:** Real-time controllers, automotive ECUs, industrial devices and connected products.

## Stage 6 — Protocols and IoT

**Topics**
- UART, SPI, I2C, CAN and RS-485.
- Modbus RTU/TCP, BLE, Wi-Fi and MQTT.
- Framing, CRC/checksums, timeouts, retries and reconnection.
- Basic network security and secure credential handling.

**Practice:** Create a protocol parser and a small telemetry gateway.

**Industry connection:** Industrial automation, automotive networks, gateways and IoT products.

## Stage 7 — Embedded Linux and BSP

**Topics**
- Linux shell, files, processes, permissions and services.
- Build systems, cross-compilation and toolchains.
- Bootloader and boot sequence concepts.
- Device tree and kernel/user-space boundaries.
- Buildroot and Yocto introductory workflows.
- Driver concepts and system debugging.

**Practice:** Build and run a small Linux service that reads a device interface or simulated input.

**Industry connection:** Linux gateways, BSP, device integration and edge computing.

## Stage 8 — Python, data and Edge AI

**Topics**
- Python fundamentals, virtual environments, NumPy and pandas.
- Data cleaning, visualisation and metadata.
- Sampling, filtering, FFT and feature extraction.
- ML fundamentals, train/validation/test split and evaluation.
- Anomaly detection, TinyML, quantization and deployment constraints.

**Practice:** Compare a rule-based baseline with a small ML model, then measure device memory and latency if deployed.

**Industry connection:** Condition monitoring, intelligent sensors, edge analytics and predictive maintenance.

## Stage 9 — Validation and delivery

**Topics**
- Unit, integration, system and hardware testing.
- GDB, SWD/JTAG, logic analyzers and oscilloscopes.
- Static analysis, coding guidelines and defensive programming.
- Python test automation and GitHub Actions.
- Requirements traceability, defect reports and release notes.

**Practice:** Add tests and a test report to every flagship project.

**Industry connection:** Firmware validation, product quality, system verification and reliability engineering.

## Parallel specialization tracks

### Automotive
CAN, diagnostics, state machines, fault handling, functional-safety awareness and automotive software processes.

### Semiconductor / digital design
Digital logic, Verilog, simulation, testbench fundamentals, SystemVerilog and verification concepts. Embedded projects alone do not demonstrate RTL design competence.

### Industrial automation and power
Sensors, electrical measurement, RS-485, Modbus, motor/transformer monitoring, isolation and safe test practices.

## Suggested priority

Build strong C fundamentals, MCU peripherals, debugging and testing first. Add RTOS and communication protocols next. Pursue Linux and Edge AI as deliberate specializations rather than trying to master everything simultaneously.
