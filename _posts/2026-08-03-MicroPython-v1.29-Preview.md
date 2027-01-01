---
layout: post
title: MicroPython v1.29.0 Released
---

MicroPython **v1.29.0 shipped on August 24, 2026**. This post originally announced the preview; it now links to our [final interactive What's New page]({{ '/whatsnew/v1.29/' | relative_url }}).

Highlights from the [official release notes](https://github.com/micropython/micropython/releases/tag/v1.29.0):

- A brand new **PSOC Edge** port from Infineon, initially supporting the KIT_PSE84_AI board
- `machine.CAN` on **alif and mimxrt**, joining stm32 with the consistent API introduced in v1.28
- `machine.mem_backup()` for access to backup memory on seven ports, plus manifest `c_module()` declarations to simplify custom builds with user C modules
- Improved **Unicode support**, including `'ignore'`/`'replace'` decoding error handlers, encoding validation and character-aware `str.center()`
- **13 new boards** across esp32, psoc-edge, rp2 and stm32, including new ESP32-H2 chip support
- ESP32 Wi-Fi CSI, ESP-NOW v2.0 and virtual timers; RP2 DMA pacing timers; and opt-in USB NCM networking for custom builds
- TLS-PSK support, PEM certificate parsing and an update to mbedTLS 3.6.6

There are compatibility changes to review before upgrading: unsupported encoding names now raise `LookupError`, ESP32 and STM32 SDCard block methods return integers rather than booleans, and all nrf boards now report `sys.platform == "nrf"`. See the [interactive release page]({{ '/whatsnew/v1.29/' | relative_url }}) and official notes for the full migration details.
