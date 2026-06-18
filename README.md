# Sign Language Segmentation Demo

A small, step-by-step demo of the sign language **segmentation** model from
[sign-language-processing/segmentation](https://github.com/sign-language-processing/segmentation).

The segmentation model takes a sign language video, extracts pose keypoints, and
predicts **sign** and **sentence/phrase** boundaries — i.e. where each sign
starts and ends within a continuous signing video.

## Steps

### Step 1 — Download a test video

We grab a single sign video from [Spread the Sign](https://www.spreadthesign.com/)
to use as our input.

```bash
curl https://media.spreadthesign.com/video/mp4/13/93828.mp4 --output test.mp4
```

Result: `test.mp4` (~150 KB MP4 video).

### Step 2 — Create a conda environment

The segmentation model depends on `pose-format`, `mediapipe`, and PyTorch, which
work best on Python 3.10/3.11. We create a dedicated conda environment:

```bash
conda create -y -n segmentation python=3.11
conda activate segmentation
```

Result: a fresh `segmentation` env running Python 3.11.13.

### Step 3 — Install dependencies

**Pose estimation** packages (extract keypoints from video):

```bash
pip install -q mediapipe   # MediaPipe Holistic pose estimation
pip install -q vidgear     # video reading/streaming
pip install -q pose-format # .pose file format + video_to_pose CLI
```

**Segmentation + ELAN** packages (predict boundaries, write annotations):

```bash
pip install -q pympi-ling                                            # read/write ELAN .eaf files
pip install -q git+https://github.com/sign-language-processing/segmentation
```

Installed versions (key packages):

| Package | Version |
| --- | --- |
| mediapipe | 0.10.21 |
| vidgear | 0.3.5 |
| pose-format | (latest) |
| pympi-ling | 1.71 |
| sign-language-segmentation | 0.0.1 |
| torch | 2.2.2 |
| pytorch-lightning | 2.6.5 |

This also installs two command-line tools we'll use next:

- `video_to_pose` — run pose estimation on a video → `.pose` file
- `pose_to_segments` — run the segmentation model on a `.pose` file → ELAN `.eaf`

### Step 4 — Extract pose keypoints from the video

The segmentation model operates on **pose keypoints**, not raw video. We run
MediaPipe Holistic pose estimation over `test.mp4` and save the keypoints to a
`.pose` file.

> Adapted from the Colab command (which used `/content/` paths) to local paths.

```bash
video_to_pose -i test.mp4 --format mediapipe -o test.pose
```

Result: `test.pose` (~1 MB) — 110 frames of MediaPipe Holistic keypoints
(face, hands, and body pose).

### Step 5 — Run the segmentation model

Finally, run the segmentation model on the `.pose` file. It predicts **sign**
and **sentence** boundaries and writes them as tiers in an ELAN `.eaf` file
(linked to the video so you can inspect it in [ELAN](https://archive.mpi.nl/tla/elan)).

```bash
pose_to_segments --pose=test.pose --elan=test.eaf --video=test.mp4
```

Result: `Found 4 signs, 1 sentences` → `test.eaf`.

The `.eaf` contains two time-aligned tiers:

| Tier | Segment | Start–End (ms) |
| --- | --- | --- |
| SENTENCE | 1 | 0 – 3720 |
| SIGN | 1 | 560 – 1200 |
| SIGN | 2 | 1400 – 1680 |
| SIGN | 3 | 2080 – 2360 |
| SIGN | 4 | 2560 – 3160 |

#### ⚠️ Gotcha: Apple Silicon / PyTorch architecture

The current (2026) segmentation model uses `torch.nn.RMSNorm`, which requires
**PyTorch ≥ 2.4**. The original conda env was created from an Intel (x86_64)
Anaconda install running under Rosetta, and PyTorch ships **no macOS x86_64
wheels past 2.2.2** — so inference failed with:

```
AttributeError: module 'torch.nn' has no attribute 'RMSNorm'
```

Fix: recreate the env as **native arm64** so newer PyTorch is available:

```bash
conda env remove -y -n segmentation
CONDA_SUBDIR=osx-arm64 conda create -y -n segmentation python=3.11
conda activate segmentation
conda config --env --set subdir osx-arm64   # keep this env arm64 for future installs
# then re-run the Step 3 pip installs
```

After this, `pip` pulls arm64 wheels (we got torch 2.11.0) and the model runs.

## Summary

```
test.mp4  --video_to_pose-->  test.pose  --pose_to_segments-->  test.eaf
```

1. Download a sign video from Spread the Sign.
2. Create a (native arm64) conda env with Python 3.11.
3. Install pose + segmentation dependencies.
4. Extract MediaPipe pose keypoints → `.pose`.
5. Run the segmentation model → ELAN `.eaf` with SIGN + SENTENCE tiers.

