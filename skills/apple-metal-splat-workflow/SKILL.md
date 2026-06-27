---
name: apple-metal-splat-workflow
description: Use when helping a user create Gaussian splats from local video or drone footage with CLI tools on macOS or Apple Silicon. Covers source-footage preservation, ffmpeg frame extraction, COLMAP CPU reconstruction, PINHOLE trainer-package checks, Brush proof exports, long-job visibility, and final PLY verification.
---

# Apple Metal Splat Workflow

Use this skill to help a user make a Gaussian splat from local video using open-source CLI tools.

## Hard Gates

- Do not edit, overwrite, or delete original `.MP4`, `.MOV`, `.SRT`, `.LRF`, or other source files.
- Gather local evidence before giving commands: current folder, input video path, available tools, disk space, and installed `brush --help`.
- Do not run long COLMAP or Brush jobs hidden in chat. Give the user a visible Terminal command or use a logged workflow they can monitor.
- Do not call a run train-ready until the chosen COLMAP sparse component contains real `cameras`, `images`, and `points3D` files.
- If COLMAP uses a distorted camera model such as `SIMPLE_RADIAL`, `RADIAL`, or `OPENCV`, create and verify an undistorted `PINHOLE` trainer package before judging Brush output.
- Treat Brush checkpoint/export files as durable progress truth. Terminal progress can be hidden by TUI output, pipes, or app wrappers.
- Use absolute `--export-path` values for Brush proof jobs unless the user is intentionally running from a known dataset parent.
- Verify the exported PLY exists, has non-trivial size, and opens in a viewer before suggesting a longer quality run.
- Treat viewer orientation as a delivery gate; if the splat opens sideways or tilted, record that and produce an aligned copy before calling it done.

## Preflight

Start by asking for or confirming:

```text
input video path:
working folder:
target run name:
available disk space:
```

Run lightweight checks:

```bash
command -v ffmpeg ffprobe colmap brush rg
brush --help | sed -n '1,120p'
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,r_frame_rate,avg_frame_rate,duration,codec_name \
  -of default=nw=1 '<video>.MP4'
df -h .
```

If a required tool is missing, stop and report the missing tool. Do not silently switch to a different pipeline.

## Folder Layout

Use one parent folder per attempt:

```text
splat-runs/<run-name>/
  images/
  database.db
  sparse/
  sparse-text/
  trainer-undistorted/
  brush-exports/
  logs/
```

Create the run folder:

```bash
mkdir -p 'splat-runs/<run-name>/images' \
  'splat-runs/<run-name>/sparse' \
  'splat-runs/<run-name>/sparse-text' \
  'splat-runs/<run-name>/trainer-undistorted' \
  'splat-runs/<run-name>/brush-exports' \
  'splat-runs/<run-name>/logs'
```

## Extract Frames

For a first smoke run from a long video, start conservative:

```bash
ffmpeg -hide_banner -loglevel error -i '<video>.MP4' \
  -vf fps=1 -q:v 2 'splat-runs/<run-name>/images/frame_%05d.jpg'

find 'splat-runs/<run-name>/images' -maxdepth 1 -type f -iname '*.jpg' | wc -l
```

For short object-orbit clips, `2 fps` to `4 fps` may be reasonable after a smoke run. Do not jump to high FPS on long footage without estimating COLMAP matching cost.

## COLMAP Baseline

Use CPU-safe COLMAP defaults on macOS unless the user is explicitly testing an accelerator:

```bash
colmap feature_extractor \
  --database_path 'splat-runs/<run-name>/database.db' \
  --image_path 'splat-runs/<run-name>/images' \
  --ImageReader.single_camera 1 \
  --ImageReader.camera_model SIMPLE_RADIAL \
  --FeatureExtraction.use_gpu 0

colmap sequential_matcher \
  --database_path 'splat-runs/<run-name>/database.db' \
  --FeatureMatching.use_gpu 0 \
  --SiftMatching.cpu_brute_force_matcher 1 \
  --SequentialMatching.overlap 10 \
  --SequentialMatching.quadratic_overlap 1

colmap mapper \
  --database_path 'splat-runs/<run-name>/database.db' \
  --image_path 'splat-runs/<run-name>/images' \
  --output_path 'splat-runs/<run-name>/sparse' \
  --Mapper.ba_refine_focal_length 0 \
  --Mapper.ba_refine_extra_params 0
```

Inspect the result:

```bash
find 'splat-runs/<run-name>/sparse' -maxdepth 2 -type f | sort
colmap model_analyzer --path 'splat-runs/<run-name>/sparse/0'
```

Stop if the selected component does not contain real model files:

```bash
find 'splat-runs/<run-name>/sparse/0' -maxdepth 1 -type f \( \
  -name 'cameras.*' -o -name 'images.*' -o -name 'points3D.*' \
\) | sort
```

## Convert And Check Camera Model

Convert the sparse model to text for inspection:

```bash
mkdir -p 'splat-runs/<run-name>/sparse-text/0'
colmap model_converter \
  --input_path 'splat-runs/<run-name>/sparse/0' \
  --output_path 'splat-runs/<run-name>/sparse-text/0' \
  --output_type TXT

sed -n '1,20p' 'splat-runs/<run-name>/sparse-text/0/cameras.txt'
```

If the camera is distorted, create a trainer package:

```bash
colmap image_undistorter \
  --image_path 'splat-runs/<run-name>/images' \
  --input_path 'splat-runs/<run-name>/sparse/0' \
  --output_path 'splat-runs/<run-name>/trainer-undistorted' \
  --output_type COLMAP \
  --max_image_size -1
```

Verify the trainer package:

```bash
mkdir -p 'splat-runs/<run-name>/trainer-undistorted/sparse-text'
colmap model_converter \
  --input_path 'splat-runs/<run-name>/trainer-undistorted/sparse' \
  --output_path 'splat-runs/<run-name>/trainer-undistorted/sparse-text' \
  --output_type TXT

sed -n '1,20p' 'splat-runs/<run-name>/trainer-undistorted/sparse-text/cameras.txt'
find 'splat-runs/<run-name>/trainer-undistorted/images' -maxdepth 1 -type f -iname '*.jpg' | wc -l
```

Train from `trainer-undistorted` if it exists and is valid. Otherwise train only from a verified non-distorted COLMAP package.

## Brush Proof Run

Use `brush --help` from the installed Brush binary to confirm flags before running. Prefer a short proof export before quality runs.

Command shape varies by Brush version. Build the command from local help, but preserve these requirements:

```text
dataset path points at the verified trainer package
proof iterations around 1000
periodic export enabled for proof runs
absolute export path
export name includes {iter} if supported
```

Example shape, adapt flags to local `brush --help`:

```bash
brush '<absolute-path-to-splat-runs>/<run-name>/trainer-undistorted' \
  --total-steps 1000 \
  --max-resolution 1600 \
  --export-every 1000 \
  --export-path '<absolute-path-to-splat-runs>/<run-name>/brush-exports' \
  --export-name '<run-name>_proof_{iter}.ply'
```

After the proof run, verify exports:

```bash
find 'splat-runs/<run-name>/brush-exports' -maxdepth 1 -type f -iname '*.ply' -print -exec ls -lh {} \;
```

If no PLY appears, check the process working directory and export path before rerunning.

## Quality Run

Only start a longer run after the proof PLY is usable in a viewer. A conservative quality target is:

```text
PINHOLE trainer package
max resolution around 1600-2160
8000-15000 iterations or steps
periodic exports unless final-only is intentional
```

Change one variable at a time: frame selection, COLMAP settings, trainer package, Brush resolution, iteration count, or max splats.

## Failure Triage

| Symptom | Stop and check |
| --- | --- |
| No `sparse/0/cameras.*`, `images.*`, or `points3D.*` | COLMAP did not produce a train-ready model. Inspect matcher/mapper logs and component folders. |
| Many sparse components | Choose the coherent component by registered images, points, reprojection error, and visual/path sanity. Do not train from a tiny accidental component. |
| Distorted camera model | Build and verify `trainer-undistorted` before training. |
| Brush writes no PLY | Re-check `brush --help`, absolute export path, export cadence, and working directory. |
| Brush PLY is tiny or visually empty | Stop. Inspect COLMAP quality, trainer camera model, image count, and proof settings before extending the run. |
| Splat opens sideways or tilted | Treat orientation as unfinished. Create an aligned copy or record the skipped reason. |

## Final Verification

Before saying the splat is done, report:

```text
input video:
run folder:
registered images:
camera model:
trainer package:
Brush command shape:
exported PLY path:
PLY size:
viewer/orientation status:
remaining risk:
```
