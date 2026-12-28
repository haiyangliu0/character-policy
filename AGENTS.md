# AGENTS.md — character-policy Execution Guide for Coding Agents

This file defines the deterministic environment setup, I/O tensor schemas, and execution commands for coding agents operating on `haiyangliu0/character-policy`.

---

## 1. Environment Setup (`uv`)

Run from the repository root (`character-policy/`):

```bash
uv venv .venv --python 3.10
source .venv/bin/activate

uv pip install "setuptools<70" pip wheel "numpy<1.24"
uv pip install torch==2.10.0 torchvision==0.25.0 torchaudio==2.10.0 librosa==0.9.2 soundfile scipy scikit-learn tqdm pyyaml wandb
uv pip install transformers==4.46.3 huggingface_hub accelerate einops timm omegaconf matplotlib diffusers
uv pip install smplx==0.1.28 trimesh pyrender pyopengl imageio moviepy==1.0.3 opencv-python wget
uv pip install --no-build-isolation chumpy

# Clone the official evaluation & SMPL-X asset repository if not present
if [ ! -d "./emage_evaltools" ]; then
    hf download haiyangliu0/emage_evaltools --local-dir ./emage_evaltools
fi
```

*Note for headless Linux rendering*: export `PYOPENGL_PLATFORM=egl` (or `osmesa`) before running `--visualization` or `fast_render`. Rendering needs ffmpeg and an NVIDIA GPU; without a GPU, drop `--visualization` to get only the `.npz`.

---

## 2. Input / Output Data Schema

### Input Audio
* Format: `.wav` mono audio, resampled automatically to `16,000 Hz`.
* Default example directory: `./examples/audio/` (contains `2_scott_0_103_103_28s.wav`).

### Output Motion (`<name>_output.npz`)
Saved by `emage_utils.motion_io.beat_format_save`. Keys and shapes for a sequence of `T` frames at `30 FPS` (`T ≈ int(audio_seconds * 30)`):

| Key | Shape & Dtype | Description |
|-----|---------------|-------------|
| `poses` | `(T, 165)` `float32` | SMPL-X 55-joint axis-angle rotations (`0:3` global orient, `3:66` 21 body joints, `66:69` jaw, `69:75` left/right eyes, `75:165` 30 hand joints) |
| `expressions` | `(T, 100)` `float32` | FLAME 100-D facial expression parameters |
| `trans` | `(T, 3)` `float32` | Root 3D translation in meters |
| `betas` | `(300,)` `float32` | SMPL-X shape parameters |
| `mocap_frame_rate` | scalar `int` (`30`) | Frame rate (`30` FPS) |
| `gender` | scalar `str` (`"neutral"`) | SMPL-X gender |
| `model` | scalar `str` (`"smplx2020"`) | Mesh topology identifier |

---

## 3. Atomic Tasks & Commands

### Task A: Inference + 3D Mesh Video Rendering + Evaluation

```bash
# 1. EMAGE (Full-body + Hands + Face, CVPR 2024)
python test_emage_audio.py --audio_folder ./examples/audio --save_folder ./examples/motion --visualization --nopytorch3d

# 2. CaMN (Upper-body + Hands, ECCV 2022)
python test_camn_audio.py --audio_folder ./examples/audio --save_folder ./examples/motion --visualization --nopytorch3d

# 3. DisCo (Upper-body + Hands, ACM MM 2022)
python test_disco_audio.py --audio_folder ./examples/audio --save_folder ./examples/motion --visualization --nopytorch3d
```

**Expected output**: `2_scott_0_103_103_28s_output.npz` in `./examples/motion/`, plus an `.mp4` with `--visualization`. The three commands write the same file name, so use another `--save_folder` to keep each result.

### Task B: Minimal Python API Inference (Custom Single `.wav`)

```python
import os
import torch
from models.emage_audio import EmageAudioModel, EmageVQVAEConv, EmageVAEConv, EmageVQModel
from test_emage_audio import inference

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
repo = "haiyangliu0/emage_audio"
vq = {k: EmageVQVAEConv.from_pretrained(repo, subfolder=f"emage_vq/{k}") for k in ("face", "upper", "lower", "hands")}
motion_vq = EmageVQModel(
    face_model=vq["face"], upper_model=vq["upper"], lower_model=vq["lower"], hands_model=vq["hands"],
    global_model=EmageVAEConv.from_pretrained(repo, subfolder="emage_vq/global")).to(device).eval()
model = EmageAudioModel.from_pretrained(repo).to(device).eval()

os.makedirs("./examples/motion", exist_ok=True)
# Writes ./examples/motion/2_scott_0_103_103_28s_output.npz
inference(model, motion_vq, "./examples/audio/2_scott_0_103_103_28s.wav", device, "./examples/motion", model.cfg.audio_sr, model.cfg.pose_fps)
```

### Task C: Standalone Video Rendering from `.npz` + `.wav`

```python
from emage_utils import fast_render

fast_render.render_one_sequence_no_gt(
    res_npz_path="./examples/motion/2_scott_0_103_103_28s_output.npz",
    output_dir="./examples/motion/",
    audio_path="./examples/audio/2_scott_0_103_103_28s.wav",
    model_folder="./emage_evaltools/smplx_models/",
)
```

### Task D: Standalone Evaluation (`emage_evaltools`)

```python
import numpy as np
import torch
from emage_evaltools.mertic import FGD, BC, L1div, LVDFace, MSEFace
from emage_utils.motion_rep_transfer import get_motion_rep_numpy
import emage_utils.rotation_conversions as rc

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
fgd_eval = FGD(download_path="./emage_evaltools/")
bc_eval = BC(download_path="./emage_evaltools/", sigma=0.3, order=7)
l1_eval = L1div()
```

### Task E: Training on BEAT2 or Custom Speaker Data

1. **Download BEAT2 Dataset**:
   ```bash
   hf download haiyangliu0/BEAT2 --repo-type dataset --local-dir ./BEAT2
   python ./datasets/foot_contact.py
   ```
2. **Train EMAGE**:
   ```bash
   # Train VQ-VAEs (optional; pretrained VQ-VAEs are automatically downloaded from haiyangliu0/emage_audio if skipped)
   torchrun --nproc_per_node=1 train_emage_audio.py --config ./configs/emage_audio.yaml --train_vq

   # Train Audio-to-Gesture Policy
   torchrun --nproc_per_node=1 train_emage_audio.py --config ./configs/emage_audio.yaml --evaluation
   ```
3. **Train CaMN or DisCo**:
   ```bash
   torchrun --nproc_per_node=1 train_camn_audio.py --config ./configs/camn_audio.yaml --evaluation
   torchrun --nproc_per_node=1 train_disco_audio.py --config ./configs/disco_audio.yaml --evaluation
   ```
