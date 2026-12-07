# Embedded Engineering Roadmap

A structured, revision-friendly learning system for embedded firmware, IoT, embedded Linux, validation and Edge AI.

**Owner:** Gagan Kirthi P N  
**Learning loop:** Learn → implement → measure → test → document → revise.

## Start here

1. Read [the curriculum](docs/CURRICULUM.md).
2. Use [the learning module template](templates/LEARNING-MODULE.md) for every topic.
3. Record each session in [the learning log](LEARNING-LOG.md).
4. Track progress in [the progress tracker](PROGRESS.md).
5. Connect every concept to an implementation and an industry use case.

## Your repository ecosystem

| Repository | Purpose |
|---|---|
| [C/C++ Programming Lab](https://github.com/GaganKirthiPN/c-cpp-programming-lab) | C, C++, data structures, memory and coding exercises |
| [Embedded Firmware Lab](https://github.com/GaganKirthiPN/embedded-firmware-lab) | MCU fundamentals, drivers, RTOS and firmware |
| [Engineering Resources](https://github.com/GaganKirthiPN/embedded-systems-resources) | Datasheets, manuals, standards pointers and cheat sheets |
| [Engineering Datasets](https://github.com/GaganKirthiPN/embedded-engineering-datasets) | Sensor datasets, metadata and experiments |
| [Edge AI / TinyML Lab](https://github.com/GaganKirthiPN/edge-ai-tinyml-lab) | Signal processing, ML and constrained-device deployment |
| [Validation & Testing Lab](https://github.com/GaganKirthiPN/embedded-validation-testing-lab) | Unit tests, integration tests, debugging and automation |
| [Industry Projects](https://github.com/GaganKirthiPN/embedded-industry-projects) | Independent end-to-end engineering projects |

## Learning sequence

1. **Programming foundations:** C, pointers, arrays, structures, bitwise operations, memory, data structures and essential C++.
2. **Hardware foundations:** binary/hex, MCU architecture, memory map, GPIO, clocks, timers, interrupts, ADC, PWM and watchdogs.
3. **Firmware engineering:** register-level programming, HAL, peripheral drivers, modular design, build systems and debugging.
4. **Connectivity:** UART, I2C, SPI, CAN, RS-485, Modbus, BLE, Wi-Fi and MQTT.
5. **Real-time systems:** tasks, scheduling, queues, semaphores, mutexes, timing analysis and fault handling.
6. **Linux systems:** shell, processes, files, cross-compilation, device-tree concepts, Buildroot/Yocto and driver fundamentals.
7. **Data and Edge AI:** Python, data handling, DSP, feature extraction, model evaluation, quantization and TinyML deployment.
8. **Quality and delivery:** unit/integration testing, static analysis, CI, hardware validation, documentation and release discipline.

## Definition of done

A topic is complete only when you can explain it in your own words, implement a small example, test normal/boundary/error cases, debug a failure, explain constraints and industry use, and revise it without copying the original tutorial.

## Engineering principles

- Prefer official vendor documentation and datasheets.
- Record exact board, MCU, toolchain and library versions.
- Distinguish measured results from estimates and simulations.
- Never fabricate test results, hardware evidence or dataset provenance.
- Keep secrets, private keys, tokens and personal data out of Git.
- Use small, descriptive commits and reproducible build instructions.
- Check licences before redistributing datasets, manuals or third-party code.

## Suggested weekly rhythm

- 3 sessions: concept learning and notes.
- 2 sessions: coding or hardware experiment.
- 1 session: testing, debugging and documentation.
- 1 short session: recall without notes and update the learning log.

## Current status

This repository is the curriculum framework. Mark a module complete only after its implementation and evidence exist. The project list is a plan, not a claim that projects are already built.
