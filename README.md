# GEAR-SONIC Sim2Sim

<p><strong>GEAR-SONIC</strong> (Supersizing Motion Tracking for Natural Humanoid Whole-Body Control) is a unified 29-joint whole-body controller for the Unitree G1 humanoid robot, trained on large-scale human motion capture data. Instead of hand-crafting reward functions or splitting control between separate subsystems, SONIC uses a single encoder-decoder neural network that controls every joint simultaneously — legs, waist, arms, and wrists — by learning to track how humans move.</p>

<p>
  <a href="https://nvlabs.github.io/GEAR-SONIC/"><strong>Website</strong></a> |
  <a href="https://huggingface.co/nvidia/GEAR-SONIC"><strong>Model</strong></a> |
  <a href="https://arxiv.org/abs/2511.07820"><strong>Paper</strong></a> |
  <a href="https://nvlabs.github.io/GR00T-WholeBodyControl/"><strong>Docs</strong></a>
</p>

---

## Code Overview

<h3>Decoupled WBC vs SONIC</h3>

<p>SONIC is the big upgrade over the Decoupled WBC approach in the GR00T stack — a completely different approach to humanoid control.</p>

<table>
<thead>
<tr><th>Aspect</th><th>Decoupled WBC</th><th>SONIC</th></tr>
</thead>
<tbody>
<tr><td>Controls</td><td>Lower body only (12 leg joints), arms via IK</td><td>All 29 joints — legs, waist, arms, wrists</td></tr>
<tr><td>Trained on</td><td>RL reward functions in Isaac Sim</td><td>Large-scale human motion capture data</td></tr>
<tr><td>Architecture</td><td>Separate lower-body RL policy + upper-body interpolation/IK, stitched together</td><td>Single encoder-decoder neural network</td></tr>
<tr><td>Input</td><td>Simple velocity/height commands + separate teleop for arms</td><td>Full-body motion references from kinematic planner or VR teleop</td></tr>
<tr><td>Capabilities</td><td>Walking, standing, basic arm tracking</td><td>27 locomotion modes — walk, run, crawl, jump, box, stealth, and more</td></tr>
<tr><td>Used in</td><td>GR00T N1.5 / N1.6</td><td>Latest generation</td></tr>
</tbody>
</table>

<p>The Decoupled WBC splits the problem: one RL policy handles legs, inverse kinematics handles arms, and they're stitched together. SONIC replaces all of that with a single neural network that controls every joint simultaneously, trained by watching how humans move.</p>

<h3>What Makes SONIC Different</h3>

<p>The core idea: instead of designing reward functions that describe what "good walking" looks like, SONIC learns directly from large-scale human motion capture data. The policy takes a full-body motion reference as input and tracks it with the robot's body — hence "Supersizing Motion Tracking."</p>

<p>This means the robot can do things that are nearly impossible to specify with reward functions:</p>

<ul>
<li>Natural arm swing and weight shifting while walking</li>
<li>Coordinated whole-body movements (crawling, kneeling, getting up)</li>
<li>27 distinct locomotion styles from a single policy checkpoint</li>
<li>Smooth transitions between movement types without mode switching</li>
</ul>

<h3>Sim2Sim Architecture</h3>

<p>The system runs in two processes communicating over DDS (CycloneDDS via Unitree SDK2):</p>

<pre><code>Terminal 1: MuJoCo Physics Sim (Python)
  gear_sonic/scripts/run_sim_loop.py
  ├── MuJoCo model + viewer (200 Hz physics, 50 Hz viewer)
  ├── PD torque control on all 29 joints
  └── UnitreeSdk2Bridge
      ├── Subscribe: rt/lowcmd (motor commands from policy)
      └── Publish: rt/lowstate, rt/odostate, rt/secondary_imu
         ↕ DDS over loopback
Terminal 2: C++ Policy Deployment (TensorRT/ONNX)
  gear_sonic_deploy/deploy.sh → g1_deploy_onnx_ref binary
  ├── Input Thread (100 Hz)    → keyboard/gamepad/ZMQ → movement state
  ├── Planner Thread (10 Hz)   → kinematic planner ONNX (739 MB) → motion trajectory
  ├── Control Thread (50 Hz)   → encoder + decoder ONNX → joint position targets
  └── Command Writer (500 Hz)  → publishes LowCmd via DDS</code></pre>

<p>The <strong>kinematic planner</strong> generates full-body motion reference trajectories at 30 Hz based on the selected locomotion mode (walk, run, crawl, etc.) and user steering input. The <strong>encoder</strong> takes the current robot state (joint positions/velocities, IMU, gravity, 4-frame history) and produces a latent token. The <strong>decoder</strong> takes that token plus the planner's motion reference and outputs 29 joint position targets. PD control on the MuJoCo side converts those targets to torques.</p>

<h3>Repository Structure</h3>

<pre><code>GEAR-SONIC-Sim2Sim/
├── gear_sonic/                  → Python: MuJoCo sim + DDS bridge + robot model
│   ├── scripts/run_sim_loop.py  → Entry point for physics simulation
│   ├── utils/mujoco_sim/        → MuJoCo env, DDS bridge, YAML configs
│   ├── data/robot_model/        → G1 URDF, meshes, Pinocchio FK/IK
│   └── trl/utils/               → SMPL-X body model, motion retargeting utils
├── gear_sonic_deploy/           → C++: real-time policy inference (TensorRT/ONNX)
│   ├── src/g1/                  → Main binary: encoder, decoder, planner, input handlers
│   ├── policy/release/          → Downloaded ONNX models (~88 MB)
│   ├── planner/                 → Kinematic planner ONNX (~739 MB)
│   └── reference/example/       → 13 reference motion files
├── decoupled_wbc/               → Legacy: separated lower/upper body control
│   ├── control/teleop/          → VR teleoperation (Pico, Vive, Manus gloves)
│   └── sim2mujoco/              → Older sim2sim with decoupled architecture
├── external_dependencies/
│   └── unitree_sdk2_python/     → Unitree SDK2 Python DDS bindings
├── install_scripts/             → Setup scripts (MuJoCo venv, Pico, ROS, LeapMotion)
└── download_from_hf.py          → Downloads model checkpoints from HuggingFace</code></pre>

<p><code>gear_sonic</code> handles the simulation side — it loads the G1 robot into MuJoCo, runs PD control at 200 Hz, and bridges to the policy via DDS. <code>gear_sonic_deploy</code> is the real-time C++ inference engine that runs the neural network at 50 Hz using TensorRT or ONNX Runtime. <code>decoupled_wbc</code> contains the older separated controller plus the full VR teleoperation stack (Pico headset, HTC Vive, Manus gloves) used for data collection.</p>

<h3>Key Configuration</h3>

<p>The G1 robot is configured as 29 DOF: 12 leg joints (hips, knees, ankles) + 3 waist joints + 14 arm/wrist joints. Each joint has tuned PD gains (Kp: 4–400, Kd: 0.1–5.0) and the policy runs with 4-frame observation history at 0.02s intervals for temporal context. The observation vector includes base velocity, IMU gravity projection, all joint positions/velocities, previous actions, and phase signals.</p>

---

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

---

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
