# LightCraft Blood

Pure Blood 0.0.24 non-destructive photo development library and headless CLI — App #2 of the Craft Suite Blood conversion (`craft-suite/lightcraft` -> `lightcraft-blood`).

## Features

- **Non-destructive develop pipeline** (`src/pipeline.blood`, `src/recipe.blood`):
  - Crop & straighten (bilinear resampling)
  - White balance (temperature & tint)
  - Exposure (EV in linear light), Contrast, Highlights & Shadows recovery
  - 256-entry Tone Curve LUT
  - Vibrance & Saturation
  - Vignette & 3x3 Unsharp Mask Sharpening
  - Before/After comparison strips (`SideBySide`, `SplitVertical`, `DifferenceAmp`)
  - Full JSON recipe serialization (`@derive(std.Json)`) + presets
- **Undo/Redo History** (`src/history.blood`): bounded snapshot stack with dirty/saved tracking.
- **Procedural HDR Test Scenes** (`src/scenes.blood`): deterministic `AlpineLake`, `OceanSunset`, `ColorChecker`, `MistyForest`.
- **AI Provider Hooks with Explicit Consent** (`src/ai.blood`): OpenPaths, ManifoldGen, and Netwrck hooks gated by `ConsentLedger` with zero ambient network privileges (`AiHttp` service).
- **Pure-Blood Image Codecs** (`src/image.blood`): PPM (P6) and PNG (stored-deflate + CRC32/Adler32) with zero C/SDL2 FFI.
- **Headless CLI & VisualBench** (`src/main.blood`, `visualbench/compare.py`): `--develop`, `--self-test-ui`, `--bench`.

## Usage

```bash
blood check
blood test
blood lint
blood run -- --self-test-ui --out-dir visualbench/blood
blood run -- --bench
uv run visualbench/compare.py
```
