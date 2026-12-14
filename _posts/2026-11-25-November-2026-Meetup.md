---
layout: post
title: November 2026 Meetup
---

_Matt_ delivers the news roundup.

## Recordings

<iframe width="560" height="315" src="https://www.youtube.com/embed/9E7b4L9Pw7Y" title="November 2026 Meetup: News roundup" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Headlines

### Qwenputer

![Qwenputer](../images/2026-11/qwenputer.png)

[Qwenputer](https://divagr.com/blog/qwenputer) is a stock Qwen 3.5 4B model with
a RISC-V CPU compiled into its weights, running on its own Gated DeltaNet layers
as RAM created by Divyansh Agrawal. It's an interesting architecture twist to
the current LLM models that provides a way to integrate a CPU into a model.
Qwenputer has the ability to provide deterministic results for anything that is
'run' on the processor. 

Including MicroPython.

Because the integrated processor was a RISC-V, it was relatively easy to compile
MicroPython and have that run on the processor. You can then ask the LLM model
to create and run MicroPython code:

```bash
uv run python -m chipformer.rv.chat qwenputer-rv \
  --firmware path/to/micropython.elf \
  --ask "Run a MicroPython script to compute the first 10 Fibonacci numbers."
```

---

### Melbourne MicroPython meetup blog update

![Melbourne MicroPython Meetup](../images/logos/mplogo_snake_on_chip.jpg)

An issue we have with these news roundup notes is that video recordings of the
meetups are published *after* the news blog post. I never seemed to be able to
go back and update the blog posts with the video links when they were published.

So it was nice to revisit *all* of the blog posts at this site to add the meetup
videos! 

---

### mim Update

![mim](../images/2026-11/mim.png)

[Oliver](https://github.com/HowManyOliversAreThere/) has rolled out some updates
to mim ([checkmim.com](https://checkmim.com)), the excellent MicroPython library index. 

In particular, development of libraries using LLMs is better supported - it's
now possible to generate a token so an LLM can submit a library on your behalf
and there is a clear [llms.txt](https://checkmim.com/llms.txt) that you can
point your clanker to so it can find, use and submit packages.

I was able to use these features to [index nearly 20
libraries](https://checkmim.com/?q=mattytrentini) in the past couple of weeks.
My LLM now prompts me: "Would you like to submit this library to mim?". 

---

## Hardware news

### STM32G5 and STM32A series

![STM32 News](../images/2026-11/stm_news.jpg)

ST had a couple of big announcements. Relevant to us was the STM32G5 family will
be launched, effectively as a successor to the popular G4. And the A series was
revealed, intended for use in 'reliable' domains like automotive, medical etc.

[STM32 Summit 2026: STMicroelectronics announces its unified MCU platform, addressing technology convergence across industrial, automotive and physical AI applications](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-announces-its-unified-mcu-platform-addressing-technology-convergence-across-industrial-automotive-and-physical-ai-applications-t4802.html).

---

### Pimoroni Art Matrix

![Pimoroni Art Matrix](../images/2026-11/pimoroni-artmatrix.png)

Pimoroni have released the [Art
Matrix](https://shop.pimoroni.com/en-au/products/artmatrix?variant=56571766014331),
a beautiful 128x128 RGB LED matrix display powered by the Raspberry Pi 2350.
That's 16,384 pixels!

Hackster.io: [Pimoroni's MicroPython-Powered Art Matrix Puts an RP2350 in
Control of 16,384
LEDs](https://www.hackster.io/news/pimoroni-s-micropython-powered-art-matrix-puts-an-rp2350-in-control-of-16-384-leds-4f4c3130b33e)

Specs:

- RP2350B, 8MB PSRAM, 16MB Flash
- Raspberry Pi RM2 wireless module (CYW43439), 2.4GHz Wi-Fi and Bluetooth
- 45 plugins at launch, covering art, weather, space and more
- 4x rear ambient RGB LEDs
- 4x push buttons
- 2x Qw/ST (Qwiic/STEMMA QT) connectors for attaching breakouts
- Black aluminium frame, including magnets for metal surfaces
- MicroPython

**A$268**

---

### Scout wireless probe

![Scout wireless probe](../images/2026-11/scout.png)

The [Scout wireless probe](https://ohmic-test.com/) is an all-in-one debugger,
logic analyzer, protocol generator, and ultra-low current sensor.

No pricing yet but you can sign up to be notified when it's available.

---

## Matts New Hardware

### M5Stack CoreMatrix

![CoreMatrix](../images/2026-11/corematrix.jpg)

The
[CoreMatrix](https://shop.m5stack.com/products/m5stack-core-matrix-dev-kit-esp32-c61)
is M5Stack's latest Core dev board. It features the relatively new
[ESP32-C61](https://docs.espressif.com/projects/esp-techpedia/en/latest/chip-comparator-web/ESP32_Chip_Comparator_Portable.html#chip/ESP32-C61/technical)
(close to a C6 but with PSRAM support) and a white LED 16x16 matrix on the face.

Specs:

- ESP32-C61, 16MB flash, 8MB RAM
- 16x16 white LEDs controlled by a TM1680
- 6-axis IMU BMI270
- Built-in [Stamp Timer Power2](https://shop.m5stack.com/products/m5stamp-timer-power-2-py32l020) for power management

I have a [PR for the board
definition](https://github.com/micropython/micropython/pull/20000) (PR #20,000!)
as well as an application repository
([m5stack-core-matrix-app](https://github.com/mattytrentini/m5stack-core-matrix-app))
that installs all the drivers and has some examples. 

**US$30**

---

### M5Stack RollerCAN Lite

![RollerCAN Lite](../images/2026-11/m5stack_rollercan_lite.png)

The [RollerCAN
Lite](https://shop.m5stack.com/products/rollercan-lite-unit-without-slip-ring-stm32)
is a brushless DC motor featuring CAN (or I2C) control. It's helping continue my
deep-dive with CAN devices... 

**US$35**

---

### DoF10, Step16

![DoF10](../images/2026-11/m5stack_dof10.png) ![Step16](../images/2026-11/m5stack_step16.png)

I threw in a couple of I2C devices: [Unit
DoF10](https://shop.m5stack.com/products/10-dof-imu-unit-bmi270-bmm350-spa06-003)
is a 10-axis attitude sensor, basically squishing in a 6-axis IMU, a 3-axis
magnetometer and a barometric pressure sensor.  Step16 is a 16-step rotary
encoder, spin it around, display a hex digit and query it over I2C. 

**US$10** and **US$6** respectively. 

---

### ESP-Mosaico

![ESP-Mosaico](../images/2026-11/esp-mosaico.png)

The [ESP-Mosaico](https://store.mosaico.ai/) is a new dev board from Espressif,
seemingly to showcase one of their latest chips, the
[ESP32-S31](https://docs.espressif.com/projects/esp-techpedia/en/latest/chip-comparator-web/ESP32_Chip_Comparator_Portable.html#chip/ESP32-S31/technical). 

The S31 is a pretty potent chip, with a lot of the grunt of the P4 but with a
radio. And support for 1Gbps Ethernet. 

Specs:

- ESP32-S31, dual-core 320MHz RISC-V
  - 512K RAM, 16MB PSRAM, 16MB NOR Flash, 128MB NAND Flash
- 480x480 2.16" QSPI cap-touch display
- 6-axis IMU + dual magnetometers
- 65mAh battery
- Magnets!

**US$60** 

---

### WeAct Studio boards

I also picked up a few WeAct Studio boards.

![WeAct Studio STM32C552](../images/2026-11/weact_stm32c552.png)

This STM32C552 board has 128KB RAM, 512KB Flash.

**A$9**

![WeAct Studio STM32G474](../images/2026-11/weact_stm32g474ceu6.png) ![WeAct
Studio STM32G474 Long](../images/2026-11/weact_stm32g474ceu6-long.png)

Both of these are powered by the STM32G474 and also have 128KB RAM, 512KB Flash.

**A$14 ea**

---

## Software

### Mars Racer

<iframe width="560" height="315" src="https://www.youtube.com/embed/rL0GV3c3niE?si=uhRqUl6SHDGV1MTf" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


### I built my own garage door opener! 

Dan Aukes build his own garage door opener...

<iframe width="560" height="315" src="https://www.youtube.com/embed/wDVnkxW5Fyw?si=jnBqf4KuaZGkSdEz" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---

### Automatic Lego water tap control

Laurens Valk built an automatic tap control, for his cat...using Lego.

<iframe width="560" height="315" src="https://www.youtube.com/embed/XWZoklddZrE?si=QSklsqlk0t8CN4Dv" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---

## Quick Bytes

### What's included in the XIAO STM32C5?

<iframe width="315" height="560"
src="https://www.youtube.com/embed/5og9apONAiU"
title="YouTube video player"
frameborder="0"
allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
allowfullscreen></iframe>


---

## Final Thoughts

### Unexpected Maker Smart Hub

![Unexpected Maker Smart Hub](../images/2026-11/um_smarthub.png)

Seon (Unexpected Maker) has released a very handy new device; a [Smart 6-port
USB
Hub](https://unexpectedmaker.com/shop.html#!/Smart-6-Port-USB-Hub/p/866426918).
What makes it *smart* is that you can control - over a wifi connection - which
ports are on/off and you can monitor the power consumption of each port. You can
also configure power scheduling on each port - so you could turn devices off
overnight for example. 

**A$45** (or A$60 with a case)

---

### M-Vave FM-1

![M-Vave FM-1](../images/2026-11/m-vave-fm-1.jpg)

The [M-Vave FM-1](https://www.cuvave.com/product?id=fm-1) has generated a *ton*
of buzz recently! It's a tiny little pocket synth that most assumed was little
more than a toy. However, the community [reverse
engineered](https://github.com/AL-255/FM-1-RE) the device and architecture and
open-sourced all the information and found that this little synth packs a punch! 

There are now [hundreds of interesting firmwares](https://thefirmwarehub.com/)
that have been released, ranging from serious synth grooveboxes to ambient audio
generators...to fart players. Even better, the company has encouraged the
community development and even open-sourced their - originally closed -
[firmware](https://github.com/m-vave/fm1_open).

**US$60-80** (best to buy from AliExpress but check the shipping conditions
carefully)


---

## Midjourney fun

Our loveable avatar for MicroPython, stuck within the giant LLM.

![Midjourney fun](../images/2026-11/midjourney.png)