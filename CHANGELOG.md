# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.0] - 2026-11-29

### Added
- **Fan speed smoothing** (`smooth_fan`, default off, requested in #1): optional smoothing of part-cooling fan setpoints (`M106`/`M107`, main fan only) along Z with a single Gaussian pass, so cooling ramps between layers instead of jumping. Auxiliary fans are never touched, command count and positions stay unchanged, and `M107` becomes `M106 S<value>` only where the smoothed value rises above zero. Available in both config dialogs; the slicing log reports how many fan setpoints were smoothed.

## [1.5.1] - 2026-11-29

### Fixed
- On Windows the post-processed G-code was written with CRLF line endings, so `; curr_bed_type = ...` lines ended with `\r` and the printer stopped at "Identifying build plate" with `0500-8051` "The build plate does not match the slicer settings". The G-code is now read and written with `newline=""`, keeping the slicer's own LF endings; the plate is recognised again.
- README, the in-app page and the slicing log now state where the smoothing is visible: OrcaSlicer runs post-processing in place after slicing only for Bambu Lab printer profiles, so the Speed preview shows the smoothing there (OrcaSlicer 2.5.0+ with PR #15005). Every other vendor runs post-processing only at export time, on a copy, so the preview always maps the unsmoothed G-code while the exported `.gcode` is smoothed either way.

## [1.5.0] - 2026-11-08

### Added
- **Wheels for every supported platform**: new `win_arm64` (Windows on ARM), `linux_arm64` (e.g. Qualcomm Snapdragon laptops) and `macosx_x86_64` (Intel Mac) packages alongside the existing Windows x64, Linux x64 and Apple Silicon ones. Pure Python, same code in each wheel; the filename is what OrcaCloud's platform gate matches. Fixes "No plugin package is available for this operating system" on those three platforms.
## [1.4.1] - 2026-11-06

### Changed
- After smoothing, the plugin shifts the `M73 ... R` remaining-time lines and the `model printing time / total estimated time` header by the time the new speeds add or remove (estimated from move length and feed rate; arcs count as chords). Orca's estimate is made before post-processing.

### Fixed
- README and the in-app page no longer claim the Speed preview does not show the smoothing; it does.

## [1.4.0] - 2026-11-04

### Added
- **Per wall checkboxes**: `smooth_outer_walls` (default on) and `smooth_internal_walls` (default off) let each wall be smoothed independently, requested in OrcaSlicer/OrcaSlicer#16399. Inner walls get their own smoothing series seeded by the per-layer inner-wall maximum, so fast inner moves never weaken the outer wall target and slow inner moves are never raised. With both toggles off the plugin leaves the file untouched. Available in both config dialogs and in simple and advanced modes.

## [1.3.2] - 2026-11-03

### Fixed
- **Smoothing algorithm now matches Bambu Studio / Creality Print source** (`libslic3r/GCode/Smoothing.cpp`): the per-layer seed is the outer-wall **maximum** speed with overhang moves excluded (previously a minimum that included overhangs), and the rewrite compares against the sampled modal feedrate along the path (previously the line-local `F` with a layer-max fallback). Validated against real before/after exports from both slicers: outer-wall time delta +18s vs upstream +19s (Bambu Studio) and +12s vs +10s (Creality Print), with no other features touched.

### Changed
- **`smooth_overhang_layers` redefined**: it now only clamps overhang moves faster than the smoothing target, instead of pulling them into the smoothing seed. This removes the aggressive clamp that previously cost +142% outer-wall time on the reference model (now +0.2%).

## [1.3.1] - 2026-11-03

### Added
- **Styled configuration dialog**: the slicing-pipeline capability now supplies a custom config UI (`has_config_ui` / `get_config_ui`) instead of OrcaSlicer's raw JSON editor, with labeled rows, dropdowns, numeric fields with units, conditional advanced rows, and Restore defaults / Save / Refresh buttons. The tab and the dialog now share one config store, so a save in either place applies everywhere.

### Fixed
- **Bambu flavour G-code was silently skipped**: the parser only recognized Orca/Prusa markers (`;LAYER_CHANGE`, `;TYPE:Outer wall`), so Bambu exports (`; layer num/total_layer_count:`, `; FEATURE: Outer wall`) produced `total_layers: 0` and no speed changes. Both marker families are now recognized.
- **Arc segments kept old feedrates**: `G2`/`G3` moves in the outer wall are now sampled and rewritten along with `G0`/`G1` moves.

## [1.3.0] - 2026-10-29

### Added
- **Dedicated UI Configuration Tab ("Smooth Z Speed")**:
  - Registered native `PagesPluginCapabilityBase` adding a top-level tab in OrcaSlicer's main navigation bar.
  - Interactive dark-mode control panel eliminating the need to edit raw JSON strings in plugin preferences.
  - One-click toggle between **Simple Mode** (1:1 Bambu/Creality engine logic) and **Advanced Mode** (custom kernel tuning).
  - Built-in HTML5 Canvas Gaussian kernel curve visualizer dynamically rendering weight distribution and simulated velocity smoothing ramps.
  - Dedicated **Restore Defaults** and **Save Configuration** buttons with visual status indicators.
- **Persistent Two-Way Configuration Synchronization**:
  - Automatically syncs settings between the UI tab and slicing pipeline executions via `smooth_z_wall_speed_config.json`.
  - Zero-restart workflow: saving changes in the UI tab immediately applies to the next slice/export.
- **High-Resolution Full-Bleed Plugin Icon**:
  - Replaced squircle-framed icon with an edge-to-edge 3D gradient nozzle artwork (`1024x1024` master and `320x320` OrcaCloud square) avoiding nested container frames.
- **Reference Test Model**:
  - Added `resources/models/speed_smoothing_test_tower.stl` (wide base $\rightarrow$ steep overhangs $\rightarrow$ narrow cooling spire $\rightarrow$ top flare) to easily verify and inspect smoothed outer wall feedrates (`F...`) in exported G-code.
- **Documentation Overhaul**:
  - Replaced legacy/third-party slicer references in `README.md` with actual OrcaSlicer UI preview screenshots.
  - Added explicit guide on setting location (**Process $\rightarrow$ Others $\rightarrow$ Slicing Pipeline Plugin**) and clarified why in-memory 3D preview displays un-smoothed toolpaths while post-processed exported G-code contains the continuous Z-ramped speeds.

### Changed
- Refactored plugin entrypoint to export dual capability registrations (`SmoothZWallSpeedPage` and `SmoothZWallSpeedCapability`) cleanly under `@orca.plugin`.

---

## [1.2.0] - 2026-10-29

### Added
- **Dual Operating Modes**:
  - **Simple Mode (Default)**: 1:1 match with Bambu Studio & Creality Print 5 (`libslic3r/GCode/Smoothing.cpp`). Uses hardcoded iterative 1D Gaussian kernel relaxation ($W=11, r=2.0$, stop threshold $5.0\text{ mm/s}$). Zero configuration required.
  - **Advanced Mode**: Unlocks fine-tuning for Gaussian standard deviation radius (`gaussian_radius`), kernel window size (`gaussian_window_size`), convergence stop threshold (`gaussian_stop_threshold_mm_s`), max iterations (`max_steps_count`), and linear gradient ramp limiting.
- **Multi-Platform OrcaCloud Wheels**:
  - Automated building of platform-suffixed wheels (`_win_x86_64.whl`, `_linux_x86_64.whl`, `_macosx_arm64.whl`) strictly required by OrcaCloud plugin validation rules.
- **First-Layer Safety Guard**:
  - Added `skip_first_layers` configuration (default: 1) to protect first-layer print speeds and bed adhesion.

---

## [1.1.0] - 2026-10-29

### Added
- Direct Python implementation of `libslic3r/GCode/Smoothing.cpp` iterative 1D Gaussian kernel relaxation algorithm.
- Discrete 1D Gaussian kernel generation ($W=11, r=2.0$) with boundary reflection clamping.
- Iterative convergence stopping condition ($\le 5\text{ mm/s}$ or 300 mm/min max adjacent layer delta).
- Configuration parameters: `gaussian_radius`, `gaussian_window_size`, `gaussian_stop_threshold_mm_s`, `max_steps_count`.
- Comprehensive test coverage for kernel symmetry, convergence limits, and G-code parser speed extraction.

---

## [1.0.0] - 2026-10-29

### Added
- Initial release of **Smoothing Wall Speed Along Z** plugin for OrcaSlicer.
- Native `slicing-pipeline` capability hook at `psGCodePostProcess`.
- Bidirectional vertical gradient speed smoothing algorithm (forward and backward passes).
- Automatic detection and preservation of inner walls, infill, bridges, travels, and vase mode prints.
- Configurable settings: `max_speed_change_per_mm`, `min_outer_wall_speed_mm_s`, `skip_first_layers`, `smooth_overhang_layers`.
- Standalone CLI execution support (`python smooth_z_wall_speed.py input.gcode -o output.gcode`).
- Packaging scripts for wheel (`.whl`) and archive (`.zip`) distribution.
