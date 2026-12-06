# KAOS-RT

**English** · [Русский](https://github.com/kaos-rt/.github/blob/main/profile/README.ru.md)

A lightweight cooperative kernel and ecosystem for event-driven single-core embedded systems.

## Projects

- [KAOS-RT](https://github.com/kaos-rt/kaos-rt) — core, ports, and examples.
- [CH32V203C8T6 demo](https://github.com/kaos-rt/kaos-rt-demo-ch32v203c8) — a MounRiver Studio 2 project with nonblocking SDI output and a periodic uptime report.
- [STM32F407 demo](https://github.com/kaos-rt/kaos-rt-demo-stm32f407) — a starter project for STM32CubeMX, STM32 HAL, and CMake.

## Principles

- Cooperative event-driven execution.
- Static memory and explicit configuration.
- Short, bounded state-machine steps.
- Platform ports and optional integrations remain outside the core.

## Getting started

Start with the KAOS-RT repository and its POSIX or STM32 example.

## Ecosystem

Integrations will be published as separate repositories when they are ready:
serial I/O, shell, buses, storage, networking, and protocols.
