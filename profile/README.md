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

On a board, clone the demo with its submodules and follow its README to build, flash, and view the uptime output.

- [STM32F407 Black Board](https://github.com/kaos-rt/kaos-rt-demo-stm32f407/blob/main/README.md) — build and flash from VS Code with ST-Link. View the output over RTT or USART1.
- [CH32V203C8T6](https://github.com/kaos-rt/kaos-rt-demo-ch32v203c8/blob/main/README.md) — build in MounRiver Studio 2 and flash with WCH-LinkE. View the output over SDI or USART1.

To try KAOS-RT on a computer without a board, run the [POSIX example](https://github.com/kaos-rt/kaos-rt/tree/main/example/posix).
