# Prometheus

A **custom hybrid magnetic + mechanical keyboard**, designed from scratch — the project through which I taught myself electrical engineering. Now a **75% layout**, evolved across multiple board revisions.

## About

Prometheus is a ground-up hardware design: a versatile, high-performance keyboard built around **analog magnetic (TMR) sensing** for adjustable actuation, rather than traditional digital switches alone. Every part of the board — schematic, component selection, and layout — was designed by hand in **KiCad**, after months of research into hybrid magnetic/mechanical switch designs and the right components.

## Hardware

| Subsystem | Part |
|---|---|
| MCU | **STM32F405RGT6** (ARM Cortex-M4) |
| Switch sensing | **TMR265x** tunneling-magnetoresistive (magnetic) sensors |
| Matrix | **TMUX13xx** analog multiplexers + SN74AUC08 logic |
| Power | **TPS7A470x** low-noise LDO regulator |

Schematics are split by concern (`Key`, `LEDs`, `Multiplexer`, `Power`, `TMR`, MCU) under `pcb/`, with datasheets and custom footprints included.

## Status

Actively evolving — a personal learning project that has grown from a 60% into today's 75% design as my EE knowledge has deepened.

---

Designed by [Anshul Noori](https://github.com/anshulnoori).
