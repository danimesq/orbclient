# Redox ARMv7 OrbClient porting notes

This document tracks the work needed to validate OrbClient on Redox ARMv7-A /
AArch32, initially using QEMU's Cortex-A7 / Allwinner H3 model before the
Orange Pi One board.

## Project scope

OrbClient is the Orbital client library and also provides an SDL2-backed
development path on supported host platforms. The Redox-specific dependencies
are selected with `target_os = "redox"`, so operating-system selection and
CPU-architecture support must be checked separately.

## Porting and validation checklist

- Compile the Redox backend for the selected ARMv7 target with the matching
  `libredox` and syscall ABI.
- Review pointer-width, alignment, and any architecture-specific assumptions
  in pixel buffers, event handling, and FFI boundaries.
- Validate drawing, image loading, window updates, keyboard input, and pointer
  events against an ARMv7 Orbital session.
- Test the SDL2 host backend independently; it is not evidence that the Redox
  backend works on AArch32.
- Check rendering and memory use at the display modes supported by the target
  board and attached monitor.

## Status

**Not yet validated for Redox ARMv7.** This document records validation work;
it does not claim that the Redox backend already works on the target.
