# Repository Guidelines

## Project Structure & Module Organization
- `main/` hosts firmware entrypoints; `main/application.cc` wires subsystems, with feature modules in `audio/`, `display/`, `led/`, `ota/`, and device state helpers in `device_state*`.
- `main/boards/` provides per-device pin maps and config glue; start there when adding new hardware. Shared assets live in `main/assets/` and the registry in `assets.cc`.
- `scripts/` contains release automation (`release.py`), asset builders, and audio tooling used by CI.
- `partitions/` tracks OTA-ready partition tables per major release; match the table with your board variant before flashing.
- `docs/` captures protocol notes and board guides; point contributors here for background.

## Build, Test, and Development Commands
- `source $IDF_PATH/export.sh` (ESP-IDF ≥5.4) prepares the toolchain; keep the container version aligned with `espressif/idf:release-v5.5`.
- `idf.py set-target esp32s3 && idf.py build` builds against the default SDK config; swap the target or use `sdkconfig.defaults.<chip>` as needed.
- `idf.py flash monitor` flashes and tails serial logs; use `idf.py -p /dev/cu.*` to pick a port.
- `python scripts/release.py lichuang-dev --name nightly` reproduces the CI merge binary for the selected board.
- `python scripts/build_default_assets.py` regenerates fonts and emoji bundles after updating `main/assets/`.

## Coding Style & Naming Conventions
- Follow Google C++ style: two-space indentation, `UpperCamelCase` types, `snake_case` functions/variables, `kConstantCase` constants.
- Prefer scoped enums, `std::unique_ptr`, and early returns; keep ESP-IDF headers grouped separately from project headers.
- Run `clang-format -style=Google` on touched files before sending patches.

## Testing Guidelines
- There is no unit-test suite; rely on hardware smoke tests and serial validation.
- After `idf.py flash monitor`, confirm wake-word detection, audio loopback, and board-specific peripherals you touched.
- Use `scripts/audio_debug_server.py` to sanity-check capture/playback changes; include log snippets in PRs for regressions.

## Commit & Pull Request Guidelines
- History favors `subsystem: imperative summary` subjects (e.g., `audio: trim opus frame size`); cap the first line at 72 chars and explain rationale in the body if needed.
- Keep PRs focused per board/feature, link related issues, and document tested boards plus firmware versions.
- Attach screenshots or serial excerpts when UI or display behavior changes; mention asset generation commands you ran.

## Configuration & Security Notes
- Derive board configs from the closest directory under `main/boards/` and adjust only the deltas; never commit secrets from runtime provisioning.
- Store Wi-Fi or API tokens in local `.env` files or `sdkconfig` variables excluded from version control.
