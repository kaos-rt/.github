# KAOS-RT

[English](https://github.com/kaos-rt/.github/blob/main/profile/README.md) · **Русский**

Компактное кооперативное ядро и экосистема для одноядерных встраиваемых систем с событийным управлением.

## Проекты

- [KAOS-RT](https://github.com/kaos-rt/kaos-rt) — ядро, порты и примеры.
- [Демо для CH32V203C8T6](https://github.com/kaos-rt/kaos-rt-demo-ch32v203c8) — проект для MounRiver Studio 2 с неблокирующим выводом через SDI и периодической печатью времени работы.
- [Демо для STM32F407](https://github.com/kaos-rt/kaos-rt-demo-stm32f407) — стартовый проект на STM32CubeMX, STM32 HAL и CMake.

## Принципы

- Кооперативное выполнение по событиям.
- Статическое выделение памяти и явная конфигурация.
- Короткие шаги конечных автоматов с ограниченным временем выполнения.
- Платформенные порты и дополнительные интеграции находятся вне ядра.

## С чего начать

Для работы с платой клонируйте демо вместе с подмодулями. В его README описано, как собрать и прошить проект и посмотреть вывод uptime.

- [STM32F407 Black Board](https://github.com/kaos-rt/kaos-rt-demo-stm32f407/blob/main/README.ru.md) — сборка и прошивка из VS Code через ST-Link, вывод через RTT или USART1.
- [CH32V203C8T6](https://github.com/kaos-rt/kaos-rt-demo-ch32v203c8/blob/main/README.ru.md) — сборка в MounRiver Studio 2, прошивка через WCH-LinkE, вывод через SDI или USART1.

Чтобы попробовать КАОС на компьютере без платы, запустите [пример POSIX](https://github.com/kaos-rt/kaos-rt/tree/main/example/posix).
