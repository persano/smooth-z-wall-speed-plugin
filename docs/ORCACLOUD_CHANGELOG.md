# OrcaCloud Release Changelog

## 1.6.0 - Fan speed smoothing (2026-11-29)

### Added
- New `smooth_fan` option (default off): smooths part-cooling fan setpoints (`M106`/`M107`, main fan only) along Z with a single Gaussian pass, so cooling ramps between layers instead of jumping. Auxiliary fans are never touched and command positions never change. Checkbox in both config dialogs; the slicing log reports how many setpoints were smoothed.

## 1.5.1 - Windows line endings fix (2026-11-29)

### Fixed
- On Windows the post-processed G-code was written with CRLF line endings, so `; curr_bed_type = ...` lines ended with `\r` and the printer stopped at "Identifying build plate" with `0500-8051`. The slicer's own LF endings are now kept and the plate is recognised again.
- README, the in-app page and the slicing log now state where the smoothing is visible: the Speed preview shows it on Bambu Lab printer profiles only (OrcaSlicer 2.5.0+ with PR #15005); every other vendor post-processes only at export, so check the exported `.gcode`.

## 1.5.0 - Wheels for Windows ARM64, Linux arm64 and Intel Mac (2026-11-08)

### Added
- New `win_arm64`, `linux_arm64` and `macosx_x86_64` wheels next to the existing Windows x64, Linux x64 and Apple Silicon ones. The plugin code is pure Python and unchanged; only the package filenames are new, so install no longer fails with "No plugin package is available for this operating system" on Windows on ARM, Linux on ARM (e.g. Qualcomm Snapdragon laptops) or Intel Macs.

## 1.4.0 - Optional inner wall smoothing (2026-11-04)

### Added
- `smooth_outer_walls` (default on) and `smooth_internal_walls` (default off) let each wall be smoothed independently. Inner walls use their own smoothing series seeded by the per-layer inner-wall maximum, so fast inner moves never weaken the outer wall target and slow inner moves are never raised.
- Available in both config dialogs and in simple and advanced modes. Default behavior (outer wall only) is unchanged; with both toggles off the plugin leaves the file untouched.

## 1.3.2 - Algorithm aligned with Bambu Studio / Creality Print source (2026-11-03)

### Changed
- Now only clamps overhang moves faster than the smoothing target. Removes the aggressive clamp that previously cost +142% outer-wall time on the reference model (now +0.2%).

### Fixed
- The per-layer seed is the outer-wall maximum speed with overhang moves excluded (was a minimum that included overhangs), and the rewrite compares against the sampled modal feedrate along the path (was the line-local `F` with a layer-max fallback), matching `libslic3r/GCode/Smoothing.cpp` in Bambu Studio and Creality Print.
- Validated against real before/after exports from both slicers: outer-wall time delta +18s vs upstream +19s (Bambu Studio) and +12s vs +10s (Creality Print), no other features touched.

## 1.3.1 - Bambu flavour G-code support & styled config dialog (2026-11-03)

### Added
- The slicing-pipeline capability now renders a custom config UI (labels, dropdowns, numeric fields with units, conditional advanced rows, Restore defaults / Save / Refresh) instead of the raw JSON editor, and shares one config store with the "Smooth Z Speed" tab.

### Fixed
- The parser only recognized Orca/Prusa markers (`;LAYER_CHANGE`, `;TYPE:Outer wall`), so Bambu flavour exports (`; layer num/total_layer_count:`, `; FEATURE: Outer wall`) reported `total_layers: 0` and no feedrates were rewritten. Both marker families are now recognized, and `G2`/`G3` arc moves in the outer wall follow the smoothed feedrate too.

## 1.3.0 — Interactive UI Tab, Live Curve Visualizer & Slicing Pipeline Sync (2026-10-29)

### Added
- **Top-Level Slicer Tab**: Registered native `PagesPluginCapabilityBase` (`Smooth Z Speed`), embedding a polished dark-themed configuration page directly in OrcaSlicer's top navigation bar.
- **Mode Switching at a Glance**:
  - **Simple Mode (Default)**: 1:1 match with Bambu Studio & Creality Print 5 (`libslic3r/GCode/Smoothing.cpp`). Uses the hardcoded iterative 1D Gaussian kernel relaxation ($W=11, r=2.0, \Delta \le 5.0\text{ mm/s}$). Zero parameter tuning required.
  - **Advanced Mode**: Unlocks full slider and numeric controls for Gaussian standard deviation radius (`gaussian_radius`), kernel window size (`gaussian_window_size`), convergence delta threshold (`gaussian_stop_threshold_mm_s`), max relaxation iterations (`max_steps_count`), speed floor clamps (`min_outer_wall_speed_mm_s`), and initial layer skip count (`skip_first_layers`).
- **Interactive Gaussian Curve Visualizer**: Embedded HTML5 Canvas dynamically plots the discrete Gaussian weight distribution and simulated layer velocity ramp in real time.
- **One-Click Actions**: Includes **Restore Defaults** and **Save Configuration** with persistent status feedback.
- Added `resources/models/speed_smoothing_test_tower.stl` (variable-speed geometry with wide base, steep overhangs, and narrow cooling spire) to easily demonstrate and verify smoothed outer wall feedrates (`F...`) in exported G-code.

### Changed
- Configuration changes saved in the `Smooth Z Speed` tab immediately persist to `smooth_z_wall_speed_config.json` and sync with `psGCodePostProcess` without requiring an OrcaSlicer restart.
- Both plugin capabilities (`PagesPluginCapabilityBase` and `SlicingPipelineCapabilityBase`) now cleanly co-exist under the same plugin registration.
- Replaced squircle-framed icon with a crisp, full-bleed 3D gradient nozzle artwork (`1024x1024` master and `320x320` OrcaCloud square) that fills the icon slot without awkward double-borders.
- Updated documentation and screenshots with actual OrcaSlicer UI preview.

---

## 1.2.0 — Dual Operating Modes & Multi-Platform Packaging (2026-10-29)

### Added
- **Simple vs Advanced Modes**: Added mode switch allowing users to stick with the proven zero-config Bambu/Creality algorithm or customize parameters for specialized filaments.
- **Platform-Tagged Wheel Distribution**: Built platform-specific wheels (`win_x86_64`, `linux_x86_64`, `macosx_arm64`) to comply with OrcaCloud packaging standards.
- **Initial Layer Protection**: Configurable first-layer skip count (`skip_first_layers`) to safeguard bed adhesion feedrates.

---

## 1.1.0 — 1:1 Bambu Studio & Creality Print Gaussian Engine (2026-10-29)

### Added
- Direct Python implementation of `libslic3r/GCode/Smoothing.cpp` iterative 1D Gaussian relaxation filter ($W=11, r=2.0$, stop threshold $5.0\text{ mm/s}$).
- Eliminates horizontal speed banding, sheen mismatches, and pressure bulges on Silk PLA, PETG, and ABS by smoothing sudden velocity drops along the vertical Z axis.
- Boundary reflection clamping for robust smoothing at top and bottom layer edges.
- Full unit test suite covering Gaussian kernel symmetry, convergence limits, and G-code parsing.

---

## 1.0.0 — Initial Release (2026-10-29)

### Added
- Native OrcaSlicer `slicing-pipeline` plugin capability hooking into `psGCodePostProcess`.
- Preserves inner walls, infill, bridges, and travel speeds while continuously smoothing outer perimeter velocities.
- Automatic spiral vase mode bypass.
- Standalone CLI execution support (`python smooth_z_wall_speed.py input.gcode -o output.gcode`).
