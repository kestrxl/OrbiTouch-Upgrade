Overview

A split, modular dual-joystick USB input device inspired by the orbiTouch, built from two Makers Making Change 3.5 mm TRRS joysticks and a Seeed Studio XIAO nRF52840. Unlike fixed-slab keyboards or host-side remappers, it enumerates natively over USB-C as a composite USB HID keyboard and mouse (plus an optional USB CDC serial stream), so typing works on OS login screens, UAC prompts, disk-encryption screens, and BIOS menus without host software.

Hardware & Wiring

• Controller: Seeed Studio XIAO nRF52840 (64 MHz Cortex-M4F, 1 MB internal flash, 256 KB SRAM, 2 MB onboard QSPI flash, native USB-C, BLE 5.0, and BQ25101 LiPo battery charger).
• Inputs: Two Makers Making Change analog joysticks (e.g., Oak Compact or Spruce Mini) connected via two 3.5 mm TRRS jacks.
• Pin mapping: Wire both jacks' power and ground to 3V3 and GND, stick 1 X/Y to D0/D1 (A0/A1, P0.02/P0.03), and stick 2 X/Y to D2/D3 (A2/A3, P0.28/P0.29).
• Expansion headroom: Keep D4/D5 (SDA/SCL) free for an optional I2C OLED legend display, and wire optional 3.5 mm mono buddy switches (Shift, Enter, Backspace, or profile lock) to digital pins D6–D10.
• Ergonomics: Independent TRRS pods allow shoulder-width, angled, or cuff/residual-limb mounting with swappable palm or cradle toppers and optional octagonal restrictor gates.

Firmware & Input Modes

Compiled in Arduino C++ using the Seeed nRF52 Boards package (XIAO BLE or XIAO BLE Sense, matching the LipSync board variant) with TinyUSB as the native USB stack (CircuitPython also fits comfortably thanks to the 1 MB flash, 256 KB SRAM, and 2 MB QSPI flash). All directions are stored relative to the body (inward, outward, up, down), with a single handedness config flag swapping dominant/non-dominant sticks and mirroring the horizontal axis automatically:
1. Mirrored Mouse & Scroll (default): Dominant stick drives proportional analog cursor movement. Action stick maps inward to left-click (lower-effort adduction), outward to right-click, and up/down to continuous proportional scrolling (plus optional diagonal shortcuts such as double-click or drag-lock).
2. Macro / Dictation Helper: Each stick's 8 wedges trigger single everyday keys or shortcuts (Enter, Backspace, Tab, Copy/Paste, dictation toggle) for zero-chord pairing with voice dictation.
3. 8 × 8 Chord Typing: Quantizes each stick into center (0) or 8 equal 45° wedges (1–8) using inner/outer deadzone hysteresis and a 40–80 ms settle timer, firing one keystroke per deflection from a 64-entry table (with Shift/symbol layers).

Calibration, Optional Overlay & Wireless Path

• Startup calibration: Samples resting stick positions to zero out potentiometer drift across individual joystick builds.
• Event-only serial stream: Outputs L,R,layer lines over USB CDC only when zone or layer state changes, ignored during normal typing and ready for an optional desktop or Web Serial learning overlay later.
• Future wireless option: Onboard BLE 5.0 and LiPo charging support untethered phone or tablet use later, while wired USB-C remains the fallback for pre-boot and BIOS screens.
