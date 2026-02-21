# GEAR-SONIC Sim2Sim

Run NVIDIA's GEAR-SONIC whole-body controller for the Unitree G1 humanoid robot in MuJoCo simulation.

GEAR-SONIC is a unified 29-joint whole-body controller trained on human motion data. It can walk, run, crawl, kneel, jump, box, and more — all from a single neural network policy.

<p>
  <a href="https://nvlabs.github.io/GEAR-SONIC/"><strong>Website</strong></a> |
  <a href="https://huggingface.co/nvidia/GEAR-SONIC"><strong>Model</strong></a> |
  <a href="https://arxiv.org/abs/2511.07820"><strong>Paper</strong></a> |
  <a href="https://nvlabs.github.io/GR00T-WholeBodyControl/"><strong>Docs</strong></a>
</p>

## Architecture

The sim2sim setup uses **two terminals**:

```
Terminal 1: MuJoCo Physics Sim (Python)
    ↕ Unitree SDK2 (DDS over loopback)
Terminal 2: C++ Policy Deployment Binary (TensorRT/ONNX)
```

- **Terminal 1** runs MuJoCo, simulating the G1 robot physics and rendering the viewer
- **Terminal 2** runs the neural network policy (encoder + decoder + planner), reads joint states from DDS, computes actions, and publishes joint commands back over DDS

## Prerequisites

| Requirement | Version |
|---|---|
| OS | Ubuntu 22.04/24.04 (or WSL2) |
| GPU | NVIDIA with driver supporting CUDA ≤12.7 |
| CUDA Toolkit | 12.x |
| TensorRT | **10.7.0+cuda12.6** (see note below) |
| Python | 3.10 (auto-installed via uv) |

> **TensorRT version is critical.** TensorRT 10.15+cuda13.1 will fail with `CUDA error 35` (insufficient driver) on systems with CUDA driver ≤12.7. Use **10.7.0+cuda12.6** instead.

## Setup

### Step 1: Clone and Enter the Repo

```bash
git clone https://github.com/avparkhi/GEAR-SONIC-Sim2Sim.git
cd GEAR-SONIC-Sim2Sim
git lfs pull
```

### Step 2: Download Model Checkpoints

Download ONNX models from HuggingFace (`nvidia/GEAR-SONIC`):

```bash
pip install huggingface_hub
python download_from_hf.py
```

This downloads into `gear_sonic_deploy/`:
- `policy/release/model_encoder.onnx` (~48 MB)
- `policy/release/model_decoder.onnx` (~40 MB)
- `policy/release/observation_config.yaml`
- `planner/target_vel/V2/planner_sonic.onnx` (~739 MB)

### Step 3: Set Up MuJoCo Simulation Environment

```bash
bash install_scripts/install_mujoco_sim.sh
```

This creates `.venv_sim/` with Python 3.10 (via [uv](https://github.com/astral-sh/uv)), and installs:
- `gear_sonic[sim]` (mujoco, tyro, pinocchio, pyyaml)
- `unitree_sdk2_python` (DDS bridge)

### Step 4: Install TensorRT 10.7.0+cuda12.6

First, set up the NVIDIA CUDA apt repository if not already done:

```bash
# For Ubuntu 24.04 x86_64:
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt-get update

# For Ubuntu 22.04 x86_64, replace ubuntu2404 with ubuntu2204
```

Install TensorRT (pin to cuda12.6 version):

```bash
sudo apt-get install -y libnvinfer-dev=10.7.0.23-1+cuda12.6 libnvinfer10=10.7.0.23-1+cuda12.6 libnvinfer-headers-dev=10.7.0.23-1+cuda12.6 libnvinfer-headers-plugin-dev=10.7.0.23-1+cuda12.6 libnvinfer-lean-dev=10.7.0.23-1+cuda12.6 libnvinfer-lean10=10.7.0.23-1+cuda12.6 libnvinfer-dispatch-dev=10.7.0.23-1+cuda12.6 libnvinfer-dispatch10=10.7.0.23-1+cuda12.6 libnvinfer-plugin-dev=10.7.0.23-1+cuda12.6 libnvinfer-plugin10=10.7.0.23-1+cuda12.6 libnvinfer-vc-plugin-dev=10.7.0.23-1+cuda12.6 libnvinfer-vc-plugin10=10.7.0.23-1+cuda12.6 libnvonnxparsers-dev=10.7.0.23-1+cuda12.6 libnvonnxparsers10=10.7.0.23-1+cuda12.6 tensorrt-dev=10.7.0.23-1+cuda12.6
```

### Step 5: Install Build Dependencies and Build

```bash
cd gear_sonic_deploy

# Install clang, cmake, onnxruntime, just, and other dependencies
chmod +x scripts/install_deps.sh
./scripts/install_deps.sh

# Set up environment variables
source scripts/setup_env.sh

# Build the C++ deployment binary
just build
```

The binary is built at `gear_sonic_deploy/target/release/g1_deploy_onnx_ref`.

### Step 6: WSL2-Only — Increase Socket Buffer Sizes

**Must be run each time WSL2 boots.** CycloneDDS requires larger socket buffers than WSL2 defaults:

```bash
sudo sysctl -w net.core.rmem_max=2097152 net.core.rmem_default=2097152 net.core.wmem_max=2097152 net.core.wmem_default=2097152
```

Without this, MuJoCo sim will fail with `[ChannelFactory] create domain error`.

## Running Sim2Sim

### Terminal 1 — MuJoCo Simulator

```bash
source .venv_sim/bin/activate
python gear_sonic/scripts/run_sim_loop.py
```

The MuJoCo viewer opens showing the G1 robot.

### Terminal 2 — C++ Policy Deployment

```bash
cd gear_sonic_deploy
source scripts/setup_env.sh
bash deploy.sh sim --input-type keyboard
```

On first run, TensorRT converts ONNX models to optimized `.trt` engines (~1 minute).

## Keyboard Controls

### Startup Sequence

1. Press **`]`** in Terminal 2 to start the policy
2. Press **`9`** in the MuJoCo viewer to drop the robot to the ground
3. Press **`Enter`** in Terminal 2 to switch to **Planner mode**
4. **Press `1` to select SLOW_WALK mode** (required before WASD works!)
5. Use WASD to walk

### Movement (Planner Mode)

| Key | Action |
|---|---|
| `W` / `S` | Walk forward / backward |
| `A` / `D` | Adjust left / right |
| `,` / `.` | Strafe left / right |
| `Q` / `E` | Turn left / right |

> **Important:** WASD is disabled while in a static mode (IDLE). You **must** press a number key (1-8) to select a movement style before WASD will respond.

### Movement Styles

| Key | Mode | Description |
|---|---|---|
| `1` | Slow Walk | Cautious walking |
| `2` | Walk | Normal walking |
| `3` | Run | Fast running |
| `4` | Jump | Forward jump |
| `5` | Stealth Walk | Low, sneaky walk |
| `6` | Injured Walk | Limping gait |
| `7` | Crawl | On hands and knees |
| `8` | Elbow Crawl | Army crawl |

Press the same number key multiple times to cycle through related modes within a motion set (e.g., pressing `1` cycles through standing modes, pressing `7` cycles through squat/crawl modes).

### Other Controls

| Key | Action |
|---|---|
| `]` | Start/stop policy |
| `Enter` | Toggle Reference Motion / Planner mode |
| `T` | Play reference motion (in Reference mode) |
| `O` | Emergency stop |
| `9` | (MuJoCo viewer) Drop robot to ground |

## Troubleshooting

| Problem | Solution |
|---|---|
| `CUDA initialization failure with error: 35` | Downgrade TensorRT to `10.7.0.23-1+cuda12.6` (see Step 4). |
| `[ChannelFactory] create domain error` | Socket buffer sizes too small. Run the `sysctl` commands from Step 6. |
| `'UnitreeSdk2Bridge' object has no attribute 'low_cmd_lock'` | Race condition in `unitree_sdk2py_bridge.py`. Move lock definitions before `ChannelSubscriber` initialization. Fix is already applied in this repo. |
| WASD not working in Planner mode | Select a non-static movement mode by pressing **`1`** or another number key first. |
| MESA/ZINK OpenGL warnings (WSL2) | Non-fatal. MuJoCo uses software rendering on WSL2. Simulation works fine. |
| DDS multicast disabled on loopback | Expected warning. Unicast works fine for sim2sim over loopback. |
| First run is slow | TensorRT converts ONNX to `.trt` on first launch (~50s for planner). Cached on subsequent runs. |

## Project Structure

```
GEAR-SONIC-Sim2Sim/
├── gear_sonic/                    # Python package
│   ├── scripts/
│   │   └── run_sim_loop.py        # MuJoCo simulation entry point
│   └── utils/mujoco_sim/
│       ├── unitree_sdk2py_bridge.py   # DDS bridge (Python side)
│       └── wbc_configs/               # Robot config YAMLs
├── gear_sonic_deploy/             # C++ deployment
│   ├── deploy.sh                  # Main launcher
│   ├── scripts/
│   │   ├── install_deps.sh        # Install build dependencies
│   │   └── setup_env.sh           # Environment setup
│   ├── src/                       # C++ source (policy, planner, input)
│   ├── policy/release/            # ONNX models (downloaded)
│   ├── planner/                   # Planner ONNX (downloaded)
│   └── reference/example/         # 13 reference motion files
├── external_dependencies/
│   └── unitree_sdk2_python/       # Unitree SDK2 Python bindings
├── install_scripts/
│   └── install_mujoco_sim.sh      # MuJoCo venv setup
├── download_from_hf.py            # Model checkpoint downloader
└── pyproject.toml                 # Python project config
```

## References

- [GEAR-SONIC on HuggingFace](https://huggingface.co/nvidia/GEAR-SONIC)
- [GR00T-WholeBodyControl Documentation](https://nvlabs.github.io/GR00T-WholeBodyControl/)
- [GEAR-SONIC Paper](https://arxiv.org/abs/2511.07820)

## Citation

```bibtex
@article{luo2025sonic,
    title={SONIC: Supersizing Motion Tracking for Natural Humanoid Whole-Body Control},
    author={Luo, Zhengyi and Yuan, Ye and Wang, Tingwu and Li, Chenran and Chen, Sirui and Casta\~neda, Fernando and Cao, Zi-Ang and Li, Jiefeng and Minor, David and Ben, Qingwei and Da, Xingye and Ding, Runyu and Hogg, Cyrus and Song, Lina and Lim, Edy and Jeong, Eugene and He, Tairan and Xue, Haoru and Xiao, Wenli and Wang, Zi and Yuen, Simon and Kautz, Jan and Chang, Yan and Iqbal, Umar and Fan, Linxi and Zhu, Yuke},
    journal={arXiv preprint arXiv:2511.07820},
    year={2025}
}
```

## License

- **Source Code**: Apache License 2.0
- **Model Weights**: NVIDIA Open Model License

See [LICENSE](LICENSE) for details.
