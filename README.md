# Apple Metal Splat Workflow

A Codex skill for making Gaussian splats from local video or drone footage using open-source tools on macOS, especially Apple Silicon Macs.

This is a CLI-first workflow helper. It is meant to help Codex guide a user from source footage to a verified `.ply` splat without editing source media, hiding long jobs in chat, or treating a half-built COLMAP model as ready for training.

## Requirements

### Hardware

- Apple Silicon Mac recommended.
- 32 GB unified memory minimum for small or proof runs.
- 64 GB unified memory recommended for higher-quality selected-frame runs.
- 200 GB or more free disk space recommended for source footage, extracted frames, COLMAP databases/models, trainer packages, and exported PLY files.
- Fast local SSD storage strongly recommended. External drives can work, but avoid slow or unreliable removable storage for active COLMAP/Brush runs.

### Software

Install these before using the skill:

- [Codex](https://developers.openai.com/codex) with Agent Skills support.
- [Homebrew](https://brew.sh/).
- `ffmpeg` and `ffprobe`.
- `colmap`.
- [Brush](https://github.com/ArthurBrussee/brush) built or installed locally.
- Python 3.
- `rg` / ripgrep, recommended for inspecting logs and generated files.

Optional:

- Node.js and `@playcanvas/splat-transform` for converting large `.ply` files to `.sog` for web delivery.
- DJI `.SRT` sidecar files if your drone records them.

Example Homebrew installs:

```bash
brew install ffmpeg colmap ripgrep python
```

Brush changes quickly, so use the local `brush --help` output as the source of truth for supported flags.

## Install The Skill

Clone the repo, then symlink the skill into your user skills folder:

```bash
git clone https://github.com/StoneHub/apple-metal-splat-workflow.git
mkdir -p ~/.agents/skills
ln -s "$PWD/apple-metal-splat-workflow/skills/apple-metal-splat-workflow" ~/.agents/skills/apple-metal-splat-workflow
```

Restart Codex if the skill does not appear.

## Use

Ask Codex:

```text
Use $apple-metal-splat-workflow to help me make a splat from this local video: /path/to/video.MP4
```

Codex should guide you through:

1. Checking installed tools.
2. Creating a run folder.
3. Extracting frames with `ffmpeg`.
4. Running COLMAP feature extraction, matching, and mapping.
5. Verifying real sparse model files exist.
6. Creating a `PINHOLE` trainer package when the COLMAP camera model is distorted.
7. Running a short Brush proof export.
8. Verifying the exported PLY before attempting a longer quality run.

## Safety Rules

- Do not edit or delete original source footage.
- Do not call a model "train ready" unless COLMAP produced real `cameras`, `images`, and `points3D` files.
- Do not hide long COLMAP or Brush jobs in a chat sandbox. Use a visible terminal or a logged workflow.
- Do not trust old Brush command examples over your installed `brush --help`.
- Do not publish a keeper splat until it opens in a viewer with acceptable orientation and scale.

## License

MIT
