# Project 06 — Four-Channel 32-Bit Counter Engine (APB4)

## Overview
This repository contains the RTL design, verification testbench, physical design configuration, and synthesis/timing reports for an **AMBA APB4-compliant Four-Channel 32-Bit Counter Engine**. The peripheral provides four independent, software-configurable 32-bit hardware timers/counters designed for SoC integration and taken through an open-source RTL-to-GDSII ASIC physical design flow.

---

## Key Features
* **Four Independent 32-Bit Channels:** Concurrent counting operation across 4 standalone channels.
* **Configurable Counting Modes:** Supports programmable **Up** and **Down** counting directions.
* **Auto-Reload & Rollover Control:** Automatically reloads pre-programmed terminal values or wraps/freezes on boundary conditions without CPU intervention.
* **AMBA APB4 Bus Interface:**
  * Memory-mapped configuration, status, reload, and counter registers.
  * **Byte Strobes (`PSTRB[3:0]`):** Enables sparse byte-level register writes without read-modify-write overhead.
  * **Wait States (`PREADY`):** Supports multi-cycle transfer handshaking for safe bus synchronization.
* **Interrupt Generation:** Dedicated per-channel interrupt flags (`INT_CH[3:0]`) triggered on terminal count or rollover events.

---

## Architecture Block Diagram

```text
       ══════════════════════════ AMBA APB4 SYSTEM BUS ══════════════════════════
          │         │        │         │          │          │          │
        PCLK     PRESETn   PSEL     PENABLE    PWRITE      PADDR     PWDATA
          │         │        │         │          │          │          │
   ┌──────▼─────────▼────────▼─────────▼──────────▼──────────▼──────────▼──────┐
   │                    APB4 TARGET INTERFACE & ADDRESS DECODER                │
   └──────┬─────────────────┬───────────────────┬───────────────────┬──────────┘
          │                 │                   │                   │
          ▼ [Channel 0]     ▼ [Channel 1]       ▼ [Channel 2]       ▼ [Channel 3]
   ┌───────────────┐ ┌───────────────┐   ┌───────────────┐   ┌───────────────┐
   │ Register File │ │ Register File │   │ Register File │   │ Register File │
   └──────┬────────┘ └──────┬────────┘   └──────┬────────┘   └──────┬────────┘
          │                 │                   │                   │
          ▼                 ▼                   ▼                   ▼
   ┌───────────────┐ ┌───────────────┐   ┌───────────────┐   ┌───────────────┐
   │  32-Bit Core  │ │  32-Bit Core  │   │  32-Bit Core  │   │  32-Bit Core  │
   │ (Up/Down/Rld) │ │ (Up/Down/Rld) │   │ (Up/Down/Rld) │   │ (Up/Down/Rld) │
   └──────┬────────┘ └──────┬────────┘   └──────┬────────┘   └──────┬────────┘
          │                 │                   │                   │
          ▼                 ▼                   ▼                   ▼
   ┌───────────────┐ ┌───────────────┐   ┌───────────────┐   ┌───────────────┐
   │ Interrupt Gen │ │ Interrupt Gen │   │ Interrupt Gen │   │ Interrupt Gen │
   └──────┬────────┘ └──────┬────────┘   └──────┬────────┘   └──────┬────────┘
          │                 │                   │                   │
          └─────────────────┴─────────┬─────────┴───────────────────┘
                                      ▼
                             [ INT_CH[3:0] Out ]
