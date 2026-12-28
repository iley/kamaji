# Kamaji quiz game system

See [kamaji.cc](http://kamaji.cc) for assembly instructions and additional information.

**The recommended version for new builds is "Classic V1".**

V2 and V3 are not actively developed anymore, but we keep firmware changes
compatible with those as there are previously built systems still in use.

![](https://github.com/iley/kamaji/workflows/CI/badge.svg)

Run `git submodule update --init --recursive` after cloning.

Directories:

* `firmware`: main source code;
* `demo`: code samples;
* `3d`: [OpenSCAD](http://www.openscad.org/) models for the enclosure;
* `pcb`: schematic and printed circuit board layout in [KiCAD](http://kicad-pcb.org/) format;
* `misc`: the rest.

## Compile and flash firmware

We use [PlatformIO](http://platformio.org) with [Arduino](http://platformio.org/frameworks/arduino) framework.

For v1 and v3 custom fuses must be programmed before first flashing.

```
pio run -e v1 -t fuses
```

Select the correct board version (v1, v2, v3) and flash it with:

```
pio run -e v1 -t upload
```

## Hardware

* V1 uses an ATmega328p running at 8MHz without an external oscillator. [USBasp](http://www.fischl.de/usbasp/) can be used for programming.
* V2 uses ATmega32u4 and a 128x64 graphics screen.
* V3 runs on ATmega328p with a 16MHz oscillator and and utilizes a PCF8574 I/O extender chip.
* "Classic V1" is an updated revision of V1. The hardware is fully compatible with the V1 firmware.
* "Headless" is a USB MIDI device without a screen or buttons. Built around "Pro Micro" boards (ATMega32U4).

## Code style

We use [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html).
