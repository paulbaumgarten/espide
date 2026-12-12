# School customizations (frozen fork)

This file records school-specific changes added on top of the frozen fork, with minimal core edits to simplify annual upstream sync.

## 2026-12-12 — Year 7–9 Blockly add-ons for ESP32-S3

### Added files

1. `esp_ide_v2/addons_school/school_neopixel_matrix.newblk`
   - Adds beginner-friendly matrix blocks:
     - `school_neopixel_set_8x8`
     - `school_neopixel_grid_8x8`
   - Uses column-serpentine addressing compatible with existing BIPES classroom content.

2. `esp_ide_v2/addons_school/school_joystick_helpers.newblk`
   - Adds beginner-friendly joystick helper blocks:
     - `school_joystick_init`
     - `school_joystick_x`
     - `school_joystick_y`
     - `school_joystick_button`
     - `school_joystick_x_is`
     - `school_joystick_y_is`
   - Uses direct ADC-based reads for reliability with existing school joystick hardware.

### Minimal core edits

3. `esp_ide_v2/index.html`
   - Added `preloadBundledSchoolAddons()` helper to load bundled `.newblk` files from `esp_ide_v2/addons_school/`.
   - Hooked preload into startup after `safeLoadExtensionsOnStartup()`.
   - Uses existing add-on parser/validator/integration pipeline and persists loaded add-ons in `localStorage`.
   - Version marker key: `schoolAddonsVersion`.

No other core files were modified for this customization set.
