# Task 3 - VLA-Based Control in Simulation

Goal: run a pretrained Vision-Language-Action model in simulation so the Go2
takes **camera input + a natural-language instruction** and produces
navigation actions, closing the loop end to end.

## Status

**Working end to end** (2026-10-28). NaVILA (8-bit) drives the simulated
Go2 in Isaac Sim through NaVILA-Bench's Matterport3D scenes, on a single
RTX A4500 (20 GB) shared with Isaac Sim.

- **Full benchmark, all 1,077 episodes: 34.4% success, 51.7% oracle
  success, SPL 0.307** (paper, Go2 vision: 50.2% / 58.7% / 0.455). See
  [Results](#results).
- Most of the gap is **stopping**: NaVILA reaches the goal area nearly as
  often as in the paper, but stops there less often.
- **8-bit is not the main cause**: fp16 makes the same decision as 8-bit
  96.8% of the time on identical inputs (see
  [8-bit vs fp16 test](#8-bit-vs-fp16-test)).
- **Stop-aware controller:** NaVILA's own stop probability is a real
  signal for "at the goal", but a simple threshold on it does not
  measurably raise success: 49% vs 48% for plain NaVILA on the same 100
  episodes under the same setup (see
  [Stop-aware controller](#stop-aware-controller)).
- **Custom instructions:** short everyday wording does worse than the
  benchmark's detailed wording (25% vs 67%), mostly by never stopping
  (see [Custom instructions](#custom-instructions)).

**Closes Task 2's open item**: the Task 2 README couldn't confirm that
simulated *sensors* were exercised (the planner demo only proved control).
`navila_eval.py` uses the robot's simulated RGB camera (`camera_obs`,
512x512) for every NaVILA decision, and the environment also exposes
`depth_obs` (1x512x512). Sensing + control in sim are both confirmed.

No physical robot is needed for this task - everything runs on the lab
machine.

## How it works

```
 Isaac Sim (vlnce-isaac env)                         VLM server (navila env)
 +-----------------------------------+   TCP :54321  +-------------------------+
 | navila_eval.py                    |  8 JPEG frames| vlm_server_8bit.py      |
 |  - Go2 in a Matterport3D scene    |  + instruction|  NaVILA llama3-8b-8f    |
 |  - robot camera frame every 0.5 s |-------------->|  (8-bit, ~1.3-1.7 s per |
 |  - low-level walking policy       |               |   decision)             |
 |    (pretrained, 2024-09-25_...)   |<--------------|                         |
 |  - get_vel_command(): text -> vel | "The next     +-------------------------+
 +-----------------------------------+  action is move forward 75 cm."
```

Per decision, `navila_eval.py`:
1. Samples **8 frames** from the camera history (7 evenly spaced + the latest;
   pads with black frames at the start of an episode - hence the harmless
   `Not enough images received, padding.` messages).
2. Sends them + the instruction to the server over a socket.
3. Turns NaVILA's text answer into a velocity command and a duration with
   simple keyword matching (`get_vel_command()` in NaVILA-Bench's
   [`eval_utils.py`](navila_bench/utils/eval_utils.py)):

   | NaVILA says | Velocity (vx, vy, wz) | Duration |
   |---|---|---|
   | move forward 25 / 50 / 75 cm | (0.5 m/s, 0, 0) | 0.5 / 1.0 / 1.5 s |
   | turn left 15 / 30 / 45 degree | (0, 0, +pi/6 rad/s) | 0.5 / 1.0 / 1.5 s |
   | turn right 15 / 30 / 45 degree | (0, 0, -pi/6 rad/s) | 0.5 / 1.0 / 1.5 s |
   | stop | (0, 0, 0) | ends episode |
   | anything else | (0.5 m/s, 0, 0) | 0.5 s |

4. Runs the walking policy on that command for that many sim steps, then
   asks again.

An episode ends when NaVILA says **stop**, the robot is stuck for 1000
steps, or it hits the step limit (50 s of sim time = 100 x the 0.5 s
camera interval). Results are
written to `eval_results/<task>_loco_<run>/`:
`measurements/<episode_id-1>.json` and `videos/output_<episode_id-1>.mp4`
(robot camera + third-person view, with the instruction and NaVILA's current
decision drawn on the frames).

**Metrics** (NaVILA-Bench's [`measures.py`](navila_bench/utils/measures.py)):
- **Success** - NaVILA said stop **and** the robot is within the goal radius
  (~3 m). Being close without stopping does *not* count.
- **Oracle success** - got within the radius at any point.
- **SPL** - success weighted by path efficiency (shortest path / path taken).
- **Distance to goal**, **oracle navigation error** (closest approach),
  **path length** - metres.

These are the standard vision-and-language navigation metrics, and the
NaVILA paper reports the same ones on this benchmark (Table IV, Go2 with the
vision walking policy): **50.2% success, 58.7% oracle success, SPL 45.5**
over all 1,077 episodes at full precision. The metric definitions are
NaVILA-Bench's; the numbers in [Results](#results) are from our own runs.

## Which code is whose

Task 3 runs mostly on NaVILA-Bench's code, unchanged. Our repo adds the
scripts we wrote, plus reference copies of the NaVILA-Bench files we use.

### Files we use from NaVILA-Bench

Source: [yang-zj1026/NaVILA-Bench](https://github.com/yang-zj1026/NaVILA-Bench)
(MIT license). Reference copies, pinned to commit `e9d2db1`, are in
[`navila_bench/`](navila_bench/) - see its [README](navila_bench/README.md).

| File (path in NaVILA-Bench) | What it does for us | Copy in this repo |
|---|---|---|
| `scripts/navila_eval.py` | Runs one episode: loads the scene, captures camera frames, asks NaVILA, moves the robot, saves results | [`navila_bench/scripts/navila_eval.py`](navila_bench/scripts/navila_eval.py) |
| `isaaclab_exts/omni.isaac.vlnce/omni/isaac/vlnce/utils/eval_utils.py` | `get_vel_command()`: turns NaVILA's words into a velocity and a duration | [`navila_bench/utils/eval_utils.py`](navila_bench/utils/eval_utils.py) |
| `isaaclab_exts/omni.isaac.vlnce/omni/isaac/vlnce/utils/measures.py` | Computes success, oracle success, SPL and distances | [`navila_bench/utils/measures.py`](navila_bench/utils/measures.py) |
| `scripts/vlm_server.py` | The original NaVILA server (16-bit only); our patch script builds `vlm_server_8bit.py` from it | [`navila_bench/scripts/vlm_server.py`](navila_bench/scripts/vlm_server.py) |
| `scripts/run_benchmark.py` | Their batch runner, which we replaced with our `run_many.sh` | [`navila_bench/scripts/run_benchmark.py`](navila_bench/scripts/run_benchmark.py) |
| `scripts/demo_planner.py` | The Task 2 demo | not copied (see Task 2) |
| `logs/rsl_rl/go2_vision/2024-09-25_23-22-02/` | The pretrained walking policy (below) | not copied (model weights) |

On the lab machine these are under `~/go2-sim/NaVILA-Bench/`, for example
`~/go2-sim/NaVILA-Bench/scripts/navila_eval.py`. `vlm_server_8bit.py` is
not in NaVILA-Bench or in this repo: it only exists on the lab machine,
generated by our `patch_vlm_server_8bit.py`.

The copies are for reading and reference. The runs use the files in
`~/go2-sim/NaVILA-Bench/` on the lab machine.

### The walking policy (the "legs")

The low-level walking policy also comes from NaVILA-Bench. It is the
`--load_run=2024-09-25_23-22-02` passed to `navila_eval.py`, and its files
are in their repo:

```
logs/rsl_rl/go2_vision/2024-09-25_23-22-02/
    model_26499.pt          <- the trained policy (checkpoint)
    exported/policy.jit     <- exported version
```

- The NaVILA authors trained it with reinforcement learning in Isaac Lab.
  Their paper says they trained it on an RTX 4090. We didn't train it; we
  load it.
- It's a much smaller neural network than NaVILA, and it runs fast and
  continuously. It takes the velocity command plus the robot's own body
  sensing and outputs the 12 leg-motor commands that make the Go2 walk at
  that speed while staying balanced.
- It's the paper's "vision" policy: it also uses LiDAR / height-scan data of
  the ground around the robot, which lets it step around obstacles. In the
  paper it beat a "blind" policy without that data by 14 points of success.

The full chain for one decision:

```
NaVILA: "move forward 75 cm"
  -> get_vel_command(): [0.5, 0, 0] for 1.5 s            (NaVILA-Bench code)
  -> walking policy: 12 leg-motor commands, many per second (NaVILA-Bench's pretrained model)
  -> Go2 walks ~75 cm in Isaac Sim
```

### What we wrote

Only these files are ours, in [`scripts/`](scripts/):

| Our file | Purpose |
|---|---|
| [`patch_vlm_server_8bit.py`](scripts/patch_vlm_server_8bit.py) | Creates `vlm_server_8bit.py` from NaVILA-Bench's server |
| [`fix_transformers_8bit.sh`](scripts/fix_transformers_8bit.sh) | The one-line Transformers fix |
| [`test_vlm_server.py`](scripts/test_vlm_server.py) | Sends a test request to the server |
| [`run_many.sh`](scripts/run_many.sh) | Our resumable batch runner |
| [`summarize_results.py`](scripts/summarize_results.py) | Reads the saved result files, averages the metrics and sorts failures into types (the metrics themselves are computed by `measures.py`) |
| [`patch_eval_record.py`](scripts/patch_eval_record.py) | Creates `navila_eval_record.py`, which saves every NaVILA request (for the 8-bit vs fp16 test) |
| [`record_8bit.sh`](scripts/record_8bit.sh) | Runs a few episodes with recording on, into a separate results folder |
| [`compare_precision.py`](scripts/compare_precision.py) | Replays the saved requests to a server and compares its answers with the 8-bit ones |
| [`patch_vlm_server_stopcheck.py`](scripts/patch_vlm_server_stopcheck.py) | Creates `vlm_server_stopcheck.py`: the 8-bit server plus stop probability and yes/no questions |
| [`stop_check_offline.py`](scripts/stop_check_offline.py) | Tests both stop signals on the saved requests, no Isaac Sim |
| [`patch_eval_stopaware.py`](scripts/patch_eval_stopaware.py) | Creates `navila_eval_stopaware.py`: the eval loop with our stop-aware controller and per-decision logging |
| [`run_controller.sh`](scripts/run_controller.sh) | Runs an episode list with the controller |
| [`compare_runs.py`](scripts/compare_runs.py) | Controller run vs baseline on the same episodes |
| [`subset_100.txt`](scripts/subset_100.txt), [`subset_200.txt`](scripts/subset_200.txt) | Fixed random episode subsets (seed 0); the 100 are inside the 200 |
| [`custom_instructions.json`](scripts/custom_instructions.json) | Our own instructions on 5 benchmark routes |
| [`make_custom_episodes.py`](scripts/make_custom_episodes.py) | Builds an episode file from them (original + custom wording, repeated) |
| [`compare_custom.py`](scripts/compare_custom.py) | Original vs custom wording, per route |
| [`try_instruction.py`](scripts/try_instruction.py) | Type any instruction and run it once on a benchmark route |

## Machine

| | |
|---|---|
| OS | Ubuntu 22.04.5, kernel 6.8 |
| CPU / RAM | Intel Xeon w5-3425 (12C/24T), 62 GB RAM |
| GPU | NVIDIA RTX A4500, **20,470 MiB** (driver 535.288, CUDA 12.2) |
| Disk | ~1 TB, shared `lab_user` account, ~95-98% full |

GPU was the only real constraint - RAM (58 GB free) and disk (after cleanup)
were fine.

## Setup (what actually worked)

Two conda envs, talking only over a local socket:

| Env | Runs | Key versions |
|---|---|---|
| `vlnce-isaac` (from Task 2) | Isaac Sim 4.1.0, Isaac Lab 1.1.0, `navila_eval.py` | torch 2.2.2, **pillow 10.2.0** |
| `navila` (new) | NaVILA model server | torch 2.3.0+cu121, flash-attn 2.5.8, transformers 4.37.2 (patched) |

**Why a separate env:** NaVILA needs torch 2.3.0, a flash-attn wheel built
for exactly that torch, and an old Transformers with NaVILA's own files
copied over it. Installing that into `vlnce-isaac` would upgrade its torch
and risk breaking Isaac Sim - the hardest part of Task 2. Separate envs cost
~3-5 GB of disk and nothing else. The NVIDIA driver/CUDA is system-wide and
shared automatically.

Paths on the lab machine:
```
~/go2-sim/
|-- NaVILA-Bench/                   # from Task 2
|   |-- scripts/vlm_server.py       # original (fp16 only)
|   |-- scripts/vlm_server_8bit.py  # created in Step 4
|   |-- run_many.sh                 # Step 7
|   `-- eval_results/...
|-- NaVILA/                         # cloned in Step 1
|-- checkpoints/navila-llama3-8b-8f/   # Step 2 (16 GB)
|-- vlm_server.log                  # background server output
`-- run_many.log                    # batch progress
```
Helper scripts are in [`scripts/`](scripts/).

### Always use `$PY`, never bare `python`/`pip`

On this account, `conda activate` does **not** put the env first on `PATH`
(something in the shell startup puts `/usr/bin` ahead of it):
```
(navila) $ which python pip
/usr/bin/python
/usr/bin/pip
```
Bare `pip install` therefore hits the **system** pip 22.0, which fails with
`Permission denied: '/usr/local/lib/python3.10/dist-packages/...'`, pulls
unpinned packages (it tried to install torch 2.14 / CUDA 13), and can't do
editable installs (`build backend is missing the 'build_editable' hook`).
Same root cause as Task 2's `ModuleNotFoundError: No module named 'omni'`.

Every new terminal:
```bash
conda activate navila            # or vlnce-isaac
export PYTHONNOUSERSITE=1        # never look in ~/.local
export PIP_NO_CACHE_DIR=1        # disk is nearly full
unset PYTHONPATH
PY=~/miniconda3/envs/navila/bin/python     # or .../envs/vlnce-isaac/bin/python
```
Then use `$PY` and `$PY -m pip` for everything.

### Step 0 - Check resources

```bash
free -h                 # RAM: 62 GB total, 58 GB available
nvidia-smi              # VRAM: 20470 MiB total, ~0.5 GB used by desktop + Firefox
df -h ~                 # disk: was 33 GB free
```
Freed 16 GB by clearing the pip cache (`rm -rf ~/.cache/pip`). Close Firefox
before big runs (~250 MiB VRAM).

### Step 1 - `navila` env + NaVILA

```bash
conda create -n navila python=3.10 -y
conda activate navila
export PYTHONNOUSERSITE=1; export PIP_NO_CACHE_DIR=1; unset PYTHONPATH
PY=~/miniconda3/envs/navila/bin/python

cd ~/go2-sim
git clone https://github.com/AnjieCheng/NaVILA.git
cd NaVILA

# torch first, so the flash-attn wheel doesn't drag in the newest torch
$PY -m pip install torch==2.3.0 torchvision==0.18.0
# prebuilt wheel matching CUDA 12.2 + torch 2.3 (no compiling)
$PY -m pip install https://github.com/Dao-AILab/flash-attention/releases/download/v2.5.8/flash_attn-2.5.8+cu122torch2.3cxx11abiFALSE-cp310-cp310-linux_x86_64.whl
$PY -m pip install -e .
$PY -m pip install -e ".[train]"
$PY -m pip install -e ".[eval]"

# pinned Transformers + NaVILA's patched files
$PY -m pip install git+https://github.com/huggingface/transformers@v4.37.2
site_pkg_path=$($PY -c 'import site; print(site.getsitepackages()[0])')
echo $site_pkg_path     # MUST be .../miniconda3/envs/navila/lib/python3.10/site-packages
cp -rv ./llava/train/transformers_replace/* $site_pkg_path/transformers/
cp -rv ./llava/train/deepspeed_replace/* $site_pkg_path/deepspeed/
```
This follows NaVILA's own `environment_setup.sh`, minus its optional
`conda install -c nvidia cuda-toolkit` (several GB, not needed with the
prebuilt wheel).

Verify:
```bash
$PY -c "import torch, transformers, flash_attn, llava; print('torch', torch.__version__, 'cuda', torch.cuda.is_available()); print('transformers', transformers.__version__)"
# torch 2.3.0+cu121 cuda True
# transformers 4.37.2
```
(A one-time "Migrating your old cache" message from Transformers is harmless.)

### Step 2 - Download the checkpoint (16 GB)

```bash
mkdir -p ~/go2-sim/checkpoints
$PY -c "
from huggingface_hub import snapshot_download
p = snapshot_download('a8cheng/navila-llama3-8b-8f', local_dir='/home/lab_user/go2-sim/checkpoints/navila-llama3-8b-8f')
print('DONE ->', p)
"
```
Re-running resumes an interrupted download. Result: `config.json`,
`trainer_state.json`, `llm/`, `vision_tower/`, `mm_projector/` - 16 GB.
No Hugging Face login was needed.

### Step 3 - Test the server alone (fp16)

Terminal 1:
```bash
cd ~/go2-sim/NaVILA-Bench/scripts
$PY vlm_server.py --model_path ~/go2-sim/checkpoints/navila-llama3-8b-8f --port 54321
# ... VLM Server listening on localhost:54321
```
Terminal 2 (navila env): [`scripts/test_vlm_server.py`](scripts/test_vlm_server.py)
sends 8 grey images + an instruction:
```
NaVILA says: The next action is move forward 75 cm.
```

| fp16 | VRAM used (whole GPU) |
|---|---|
| idle (model loaded) | 17,013 MiB (NaVILA process: 16,538) |
| during inference | 19,514 MiB (NaVILA process: 19,032) |

Works, but leaves <1 GB at peak - no room for Isaac Sim. Generation took
~1.7 s per decision.

The `attention_mask` / `pad_token_id` warnings in the server log are
standard Hugging Face warnings and harmless. Ctrl+C often doesn't stop the
server (it blocks waiting for a connection) - use `pkill -f vlm_server`.

### Step 4 - Switch to 8-bit

NaVILA's loader (`llava/model/builder.py: load_pretrained_model`) already
supports `load_8bit` via bitsandbytes, but `vlm_server.py` hard-codes fp16
and two things break when you turn 8-bit on.

**4a. Server patch** - [`scripts/patch_vlm_server_8bit.py`](scripts/patch_vlm_server_8bit.py)
writes `vlm_server_8bit.py` next to the original (original untouched):
1. accepts `--precision W8A16`;
2. calls `load_pretrained_model(..., load_8bit=True, torch_dtype=torch.float16)`
   - `torch_dtype` must be passed explicitly because NaVILA's
   `prepare_config_for_eval()` does `kwargs.pop("torch_dtype")`, which
   only exists on the fp16 path;
3. skips `model.to(device)` for 8-bit (the model is already placed by
   `device_map="auto"`).

```bash
cd ~/go2-sim/NaVILA-Bench/scripts
$PY patch_vlm_server_8bit.py     # -> wrote vlm_server_8bit.py
```

**4b. Transformers fix** - first 8-bit start crashed with:
```
File ".../transformers/modeling_utils.py", line 780, in _load_state_dict_into_meta_model
    set_module_quantized_tensor_to_device(
TypeError: set_module_quantized_tensor_to_device() got an unexpected keyword argument 'fp16_statistics'
```
Cause: the `modeling_utils.py` that NaVILA copies over Transformers 4.37.2
(Step 1) comes from an older Transformers, where the argument was
`fp16_statistics`; 4.37.2 renamed it to `quantized_stats` (a dict,
`{"SCB": ...}`). fp16 never hits this code path, which is why nobody using
NaVILA normally sees it. [`scripts/fix_transformers_8bit.sh`](scripts/fix_transformers_8bit.sh)
renames the argument in the installed file (backup kept as `.bak`):
```bash
F=~/miniconda3/envs/navila/lib/python3.10/site-packages/transformers/modeling_utils.py
cp $F $F.bak
sed -i 's/value=param, fp16_statistics=fp16_statistics/value=param, quantized_stats=({"SCB": fp16_statistics} if fp16_statistics is not None else None)/' $F
grep -n 'quantized_stats=({"SCB"' $F      # exactly one line, ~781
```

**4c. Run 8-bit:**
```bash
$PY vlm_server_8bit.py --model_path ~/go2-sim/checkpoints/navila-llama3-8b-8f --port 54321 --precision W8A16
```

| | fp16 | **8-bit** |
|---|---|---|
| VRAM idle (whole GPU) | 17,013 MiB | **10,410 MiB** |
| VRAM peak during inference | 19,514 MiB | **12,884 MiB** |
| Test answer | "move forward 75 cm" | "move forward 75 cm" (same) |
| Generation time | ~1.7 s | ~1.3 s |

~7.5 GB left for Isaac Sim - enough.

### Step 5 - Full loop, one episode

Terminal 1: 8-bit server running. Terminal 2:
```bash
conda activate vlnce-isaac
export PYTHONNOUSERSITE=1; unset PYTHONPATH
PY=~/miniconda3/envs/vlnce-isaac/bin/python
cd ~/go2-sim/NaVILA-Bench
$PY scripts/navila_eval.py --task=go2_matterport_vision --num_envs=1 --history_length=9 \
  --load_run=2024-09-25_23-22-02 --headless --enable_cameras --episode_idx=0
```

**Pillow fix.** The first attempt started Isaac Sim, then crashed:
```
File ".../omni/isaac/vlnce/vlnce/mdp/actions/navigation_actions.py", line 13, in <module>
    import torchvision
  ...
  File ".../isaacsim/extscache/omni.kit.pip_archive/pip_prebundle/PIL/ImageFont.py", line 40, in <module>
    from ._util import is_directory, is_path
ImportError: cannot import name 'is_directory' from 'PIL._util' (.../envs/vlnce-isaac/lib/python3.10/site-packages/PIL/_util.py)
```
Isaac Sim ships its own **Pillow 10.2.0** (`pip_prebundle/`) but the env had
**Pillow 11.3.0**, which removed `is_directory`; the two copies get mixed
when torchvision imports PIL. The same mismatch also caused an earlier
`Failed to import python module omni.kit.window.material_graph.tests` error
during startup. Task 2's `demo_planner.py` never imports torchvision, so it
didn't show up there.
```bash
ls ~/miniconda3/envs/vlnce-isaac/lib/python3.10/site-packages/isaacsim/extscache/omni.kit.pip_archive/pip_prebundle/ | grep -i pillow
# pillow-10.2.0.dist-info
$PY -m pip install "pillow==10.2.0"
```
Fixes both errors; no Traceback afterwards.

Then the episode ran end to end: Isaac Sim started (~5 s once the shader
cache is warm; the very first start took ~60 s), 100 warmup steps, then 24
NaVILA decisions ending in its own
`I think I should stop because I have finished the instruction.`
Total ~2 min. Harmless log noise you can ignore: `omni.hydra ... corrupted
data in primvar` (Go2 mesh UVs), `Possible version incompatibility ...
IPath`, `IOMMU is enabled`, `ActorCritic.__init__ got unexpected arguments
['history_length']`.

### Step 6 - Run the server in the background

For long runs, the server must survive closing the terminal. tmux isn't
installed (and needs sudo), so use `nohup`:
```bash
pkill -f vlm_server_8bit.py; sleep 3
cd ~/go2-sim/NaVILA-Bench/scripts
nohup env -u PYTHONPATH PYTHONNOUSERSITE=1 ~/miniconda3/envs/navila/bin/python -u vlm_server_8bit.py \
  --model_path ~/go2-sim/checkpoints/navila-llama3-8b-8f --port 54321 --precision W8A16 \
  > ~/go2-sim/vlm_server.log 2>&1 &
sleep 90; tail -3 ~/go2-sim/vlm_server.log    # -> VLM Server listening on localhost:54321
```
`-u` matters: without it, the "listening" line sits in Python's output
buffer and never reaches the log.

**Don't check the server by opening an empty connection** (`nc`,
`/dev/tcp`, etc.): `vlm_server.py` does `json.loads('')` on it, the
exception isn't caught, and the server exits. Check the process instead
(`pgrep -f vlm_server_8bit.py`), or send a real request with
`test_vlm_server.py`.

### Step 7 - Many episodes

NaVILA-Bench's `scripts/run_benchmark.py` isn't usable as-is here: it calls
bare `python` (-> `/usr/bin/python`) and always runs to the end of the
dataset (1,077 episodes, ~2 days). [`scripts/run_many.sh`](scripts/run_many.sh)
replaces it:
- runs a chosen index range with `$PY -u`, one log per episode;
- **resumable** - `logs/done.txt` records finished episodes, re-running skips them;
- 15-min `timeout` per episode in case Isaac hangs, plus `-k 30` to
  force-kill it: Isaac Sim can ignore the plain SIGTERM (one episode hung
  at `Simulation App Starting` for 17 h before this was added);
- stops if the server process has died, instead of burning through failures;
- episodes with a Traceback go to `logs/failed.txt`.

```bash
cp run_many.sh ~/go2-sim/NaVILA-Bench/ && chmod +x ~/go2-sim/NaVILA-Bench/run_many.sh
cd ~/go2-sim/NaVILA-Bench
nohup ./run_many.sh 10 209 > ~/go2-sim/run_many.log 2>&1 &

# progress (any terminal)
tail ~/go2-sim/run_many.log
wc -l eval_results/go2_matterport_vision_loco_2024-09-25_23-22-02/logs/done.txt
# stop on purpose
pkill -f run_many.sh; pkill -f navila_eval.py
```
Closing terminals / locking the screen is fine; rebooting or logging out of
the desktop is not. Keep other GPU jobs off the machine while it runs.

Why `-u` again: with plain `| grep`, the `VLM output` lines never appeared,
because Python buffers piped output and Isaac's `fastShutdown` exits the
process before the buffer is flushed. Measurements and videos were still
saved (they're written to files), only the console text was lost.

### Step 8 - Summarize

[`scripts/summarize_results.py`](scripts/summarize_results.py) prints the
averages, an outcome breakdown and a per-episode table. It maps dataset
indexes to result files and uses the per-episode logs to classify each
failure (see [Failure analysis](#failure-analysis)).
```bash
cd ~/go2-sim/NaVILA-Bench
$PY summarize_results.py
```

## Results

All runs: `go2_matterport_vision`, low-level policy `2024-09-25_23-22-02`,
NaVILA `navila-llama3-8b-8f` in **8-bit**, dataset `vln_ce_isaac_v1`
(1,077 episodes).

**File names are not dataset indexes.** Results are saved as
`measurements/<episode_id - 1>.json` and the dataset's IDs skip numbers, so
indexes 0-9 became files 0, 1, 2, 6, 7, 8, 9, 10, 11, 12.

### Run 1 - dataset indexes 0-9

| idx | file | success | oracle | dist. to goal (m) | path (m) |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 4.14 | 8.31 |
| 1 | 1 | 1 | 1 | 1.19 | 9.11 |
| 2 | 2 | 1 | 1 | 0.56 | 8.52 |
| 3 | 6 | 0 | 0 | 3.31 | 7.27 |
| 4 | 7 | 1 | 1 | 1.30 | 9.27 |
| 5 | 8 | 1 | 1 | 0.44 | 10.66 |
| 6 | 9 | 1 | 1 | 1.59 | 8.63 |
| 7 | 10 | 1 | 1 | 0.46 | 6.69 |
| 8 | 11 | 1 | 1 | 1.04 | 8.05 |
| 9 | 12 | 0 | 1 | 2.72 | 16.47 |

| Metric | Run 1 average |
|---|---|
| **Success rate** | **0.700** |
| Oracle success | 0.900 |
| **SPL** | **0.647** |
| Distance to goal | 1.678 m |
| Path length | 9.298 m |

The 7 successes stopped 0.44-1.59 m from the goal. Each episode took
~1.5-3 min of wall time. Run 1 results are backed up at
`eval_results/go2_matterport_vision_loco_2024-09-25_23-22-02_first10_backup/`.

### Run 2 - re-run of the 3 failures, with logs

Indexes 0, 3, 9 were re-run with `$PY -u ... | tee logs/episode_idx_<i>.log`
to capture NaVILA's decisions as text:

| idx | file | Run 1 | Run 2 | Same? |
|---|---|---|---|---|
| 0 | 0 | fail - 4.14 m, oracle 1 | **success** - 1.13 m, closest approach 0.14 m, SPL 0.887 | **No** |
| 3 | 6 | fail - 3.31 m, oracle 0 | fail - 3.31 m, oracle 0 | Yes |
| 9 | 12 | fail - 2.72 m, oracle 1, 16.5 m path | fail - 2.74 m, oracle 1, 16.4 m path | Yes |

Combining Run 1 with Run 2's re-runs gives 0.800 success / 0.900 oracle /
SPL 0.736 - but that mixes two runs, so report it as **70-80% on the same
10 episodes** rather than one number.

**Run-to-run variation.** NaVILA is deterministic (greedy decoding,
`do_sample=False`), so the variation comes from the physics simulation:
tiny differences in how the robot walks produce slightly different camera
frames, which can change a decision, and the difference compounds. Index 0
is a borderline episode that can go either way; indexes 3 and 9 fail
consistently. With only 10 episodes this alone moved the success rate by 10
points - small evaluations need repeated runs or many more episodes.

### Run 3 - dataset indexes 10-209 (overnight)

Started 2026-10-28 19:43 with `run_many.sh 10 209` (~2.2 min/episode).
Episode 20 hung at `Simulation App Starting` and `timeout` couldn't kill it
(Isaac Sim ignored SIGTERM), which stalled the run for 17 h; after adding
`timeout -k 30` it was restarted and finished 2026-10-29 21:36.

| Metric | Indexes 10-209 | All 210 (0-209) |
|---|---|---|
| Episodes completed | 200 | 210 |
| Success rate | 0.385 | 0.405 |
| Oracle success | 0.535 | 0.552 |
| SPL | - | 0.370 |
| Distance to goal | 5.97 m | 5.75 m |
| Path length | 9.82 m | 9.80 m |
| Failed to run (`failed.txt`) | 0 | - |

(The 10-209 column was computed from the per-episode table, which has no
SPL column.) Outcome breakdown, indexes 10-209:

| Outcome | Episodes |
|---|---|
| success | 77 (38.5%) |
| never reached, never stopped | 50 (25.0%) |
| never reached, stopped in wrong place | 43 (21.5%) |
| reached goal, never stopped | 20 (10.0%) |
| reached goal, stopped outside radius | 10 (5.0%) |

**Stuck at the start.** 18 episodes moved less than 3.5 m, some almost not
at all: indexes 36-38 (0.15 m despite 63-81 NaVILA decisions), 123-125
(~0.1 m), 171-173 (~1 m, only 3 decisions). They come in threes because
R2R has 3 instructions per route, so consecutive indexes share a start
point: different instructions failing identically points at the start
position (robot stuck against the mesh), not at NaVILA. Without these 18:
0.423 success, 0.588 oracle success.

### Run 4 - all 1,077 episodes (full split)

`run_many.sh 210 1076` started 2026-10-30 (~32 h). Four episodes (374,
416, 666, 1055) hung and were force-killed by `timeout -k 30`; they leave
no Traceback, so they were counted in `done.txt` and only showed up by
checking each log for `Shutting Down`. All four were re-run successfully
(old logs kept in `logs/hung/`). No episode failed with an error.

| Metric | All 1,077 (ours, 8-bit) | NaVILA paper, Go2 vision (Table IV) |
|---|---|---|
| **Success rate** | **0.344** | 0.502 |
| Oracle success | 0.517 | 0.587 |
| **SPL** | **0.307** | 0.455 |
| Distance to goal (NE) | 6.33 m | 5.49 m |
| Path length | 10.10 m | - |

| Outcome | Episodes |
|---|---|
| success | 370 (34.4%) |
| never reached, never stopped | 333 (30.9%) |
| never reached, stopped in wrong place | 187 (17.4%) |
| reached goal, never stopped | 129 (12.0%) |
| reached goal, stopped outside radius | 58 (5.4%) |

**Stuck at the start, full split:** 38 episodes (3.5%) moved less than 1 m
in total, and 91 failed episodes moved less than 3.5 m (from
`summary_full.txt`). As in Run 3, these point at start positions where the
robot is stuck in the scanned mesh, not at NaVILA.

The first 200 episodes (38.5%) turned out slightly easier than the full
split. Backups on the lab machine: `~/go2-sim/results_backup/`
(`navila_full_20261103_1336.tar.gz` with videos, before the 4 re-runs;
`navila_metrics_final_*.tar.gz` with all 1,077 measurements and logs;
`summary_full.txt`). The raw data (summary, all 1,077 measurement files,
every NaVILA decision, 8-bit test answers) is also in this repo, in
[`results/`](results/).

## Failure analysis

Benchmark success needs **both** "NaVILA said stop" **and** "within the goal
radius". Combining that with oracle success gives four kinds of failure:

| | NaVILA said stop | NaVILA never said stop |
|---|---|---|
| **Reached the goal area** (oracle = 1) | stopped too late / outside radius | wandered near the goal until the step limit |
| **Never reached it** (oracle = 0) | stopped confidently in the wrong place | lost |

All three types seen so far, with NaVILA's decisions from the Run 2 logs:

**Index 9 (file 12) - reached the goal area, never stopped.** 43 decisions,
no "stop" at all. Starts with ~135 degrees of left turns (45, 45, 30, 15), then
forward x6, `right 15` x2, forward x11, and from there keeps correcting
right (`right 15` x3; `right 15, 45, 15, 15`; `right 15, 30`) between short
forward runs without ever committing to stop, until the step limit. Ended 2.7 m from the goal - inside the radius - but without a
stop it doesn't count. Path 16.4 m, about twice the average. Consistent
across both runs.

**Index 3 (file 6) - stopped in the wrong place.** 18 decisions:
`right 15, right 15`, forward x2, `right 15, right 15`, forward x8,
`forward 25`, `right 15`, `forward 75`, **stop**. Confident and efficient-
looking, but it never came within 3 m of the goal (closest 3.30 m) - it
believed it had finished somewhere else. An instruction-grounding error
(wrong room / wrong turn), not a stopping problem. Consistent across both
runs.

**Index 0 (file 0) - borderline; stopped outside the radius in Run 1.**
Run 1: got within 2.65 m of the goal (oracle success), kept going and
stopped 4.14 m away. Run 2: 26 decisions (`left 30, left 15`, `forward 25`,
forward 75 x3, `left 30/15/30/15`, forward x8, `right 15` x4, forward x3, **stop**),
passed within 0.14 m of the goal and stopped 1.13 m away - success. Same
episode, opposite outcome: the stopping point is sensitive to small path
differences. Contributing factor: NaVILA moves in coarse 75 cm steps and
only re-decides after each one, so once it's near the goal one extra
"forward 75 cm" can carry it out of the radius. (Run 1's text log wasn't
captured; its outcome comes from the metrics and video.)

**Takeaways:**
- On the full split the gap to the paper is mostly about **when to stop**,
  not where to go. Oracle success is 7 points below the paper (51.7% vs
  58.7%) but success is 16 points below (34.4% vs 50.2%). When the paper's
  NaVILA reaches the goal area it ends in a success 86% of the time
  (50.2/58.7); ours does 67% of the time (34.4/51.7). 187 episodes (17.4%)
  reached the goal area and didn't stop properly.
- The [8-bit vs fp16 test](#8-bit-vs-fp16-test) rules out quantization as
  the cause of the stopping gap: only 1 of 725 decisions differed on
  "stop".
- "Never stopped" usually means the time limit: `navila_eval.py` ends an
  episode after 50 s of simulated time (`max_episode_steps`), which long
  routes at 0.5 m/s can hit.
- Some failures are the simulator, not NaVILA: the robot stuck at its start
  point (see Run 3; 38 of 1,077 episodes moved less than 1 m, Run 4).
- The coarse action set (fixed 0.5 m/s, pi/6 rad/s, 25/50/75 cm, 15/30/45 degrees)
  limits how precisely it can stop.
- Runs aren't exactly repeatable in simulation; borderline episodes flip,
  but up and down roughly balance. Episodes 10-29 were run twice (Run 3,
  and again while recording for the 8-bit test): 5/20 successes both
  times, but 4 of 20 episodes changed outcome (2 each way). Raw data:
  [`results/quant_test/rerun_10_29/`](results/quant_test/rerun_10_29/).

## 8-bit vs fp16 test

fp16 NaVILA and Isaac Sim don't fit on the 20 GB card together, but fp16
NaVILA alone does. So the test compares **decisions**, not whole episodes:
save exactly what NaVILA was shown during 8-bit episodes (8 images +
instruction), then send the same inputs to an fp16 server with Isaac Sim
off. Decoding is greedy, so any difference comes from precision alone.

What it measures: how often fp16 picks the same action on the same input.
What it doesn't: the effect on success rate (one different turn can change
the rest of the episode; `first_diff` in the output shows how early that
happens).

**1. Record (Isaac Sim + 8-bit server, ~45 min for 20 episodes).** Pause any
long run first (`pkill -f run_many.sh; pkill -9 -f navila_eval`); it resumes
later with the same command.
```bash
cp patch_eval_record.py ~/go2-sim/NaVILA-Bench/scripts/
cp record_8bit.sh compare_precision.py ~/go2-sim/NaVILA-Bench/
cd ~/go2-sim/NaVILA-Bench/scripts && python3 patch_eval_record.py   # -> wrote navila_eval_record.py
cd ~/go2-sim/NaVILA-Bench && chmod +x record_8bit.sh
nohup ./record_8bit.sh 10 29 > ~/go2-sim/record_8bit.log 2>&1 &
```
Requests go to `eval_results/quant_test_requests/`; measurements and
videos to `..._quant_test/`, so the benchmark results aren't touched.

**2. Sanity check: replay to the same 8-bit server.** Should be ~100%
identical; if not, the server isn't deterministic and the fp16 numbers
can't be trusted.
```bash
python3 compare_precision.py --label 8bit
```

**3. fp16: restart the server in fp16 (Isaac Sim must not be running).**
```bash
pgrep -af "run_many|record_8bit|navila_eval" && echo "STOP: Isaac is still running"
pkill -f vlm_server_8bit.py; sleep 3
cd ~/go2-sim/NaVILA-Bench/scripts
nohup env -u PYTHONPATH PYTHONNOUSERSITE=1 ~/miniconda3/envs/navila/bin/python -u vlm_server_8bit.py \
  --model_path ~/go2-sim/checkpoints/navila-llama3-8b-8f --port 54321 --precision W16A16 \
  > ~/go2-sim/vlm_server_fp16.log 2>&1 &
sleep 90; tail -3 ~/go2-sim/vlm_server_fp16.log    # -> VLM Server listening on localhost:54321
cd ~/go2-sim/NaVILA-Bench && python3 compare_precision.py --label fp16
```

**4. Switch back to 8-bit** (Step 6 command) before resuming episode runs.

In the run below, step 3 used the original `vlm_server.py` (the fp16 server
already tested in Step 3 of Setup) instead of `vlm_server_8bit.py
--precision W16A16`; same model either way.

### Test results (2026-11-03)

Episodes 10-29 recorded with 8-bit: 20 episodes, 725 decisions, 144 MB.

| Replay to | Identical text | Same action + amount | Same action type |
|---|---|---|---|
| 8-bit (sanity check) | 100.0% | 100.0% | 100.0% |
| **fp16** | **96.8%** | **96.8%** | **98.5%** |

The sanity check confirms the server is deterministic, so every fp16
difference comes from precision alone.

- **23 of 725 decisions differed.** Most kept the action type and changed
  only the amount: `left 15 -> left 45` (3), `forward 75 -> forward 50`
  (2), `right 15 -> right 30` (2). Eleven changed the type, e.g.
  `right 15 -> forward 75` (2), `left 15 -> right 15` (2).
- **Only one involved stopping**: `forward 25 -> stop`.
- 8 of 20 episodes had no difference at all. In the other 12 the first
  difference came at decision 2-38 (usually 10-20).

**Conclusion:** 8-bit changes about 3% of NaVILA's decisions, mostly in turn
angle or step size, and almost never the stop decision. It is unlikely to
explain the 16-point success gap to the paper, which is mostly a stopping
gap. Caveats: this compares single decisions, not whole episodes (one
different turn can change the rest of an episode, so 8-bit may still cost a
few points of success), and 20 episodes is a small sample.

## Stop-aware controller

Our contribution: a training-free module between NaVILA's answer and the
walking policy, aimed at the stopping gap (187 of 1,077 episodes reached the
goal area but didn't stop correctly). It only uses NaVILA's own outputs;
the simulator's distance to the goal is logged for analysis, never used.

**Stop signals.** NaVILA's answers always start either "I think I should
stop ..." (all 608 stops) or "The next action is ..." (all 34,989 moves),
so the probability of the first token gives a **stop probability** from
NaVILA's normal prompt. The alternative is a direct **yes/no question**
with the same images and instruction. `vlm_server_stopcheck.py` serves
both (`"mode": "stop_prob"` / `"ask"`); normal requests are unchanged.

**Controller** (`navila_eval_stopaware.py`):
- `--stop_rule prob`: stop when stop probability >= `--t_stop`;
  `--stop_rule ask`: stop when NaVILA answers yes (every `--ask_every`
  decisions); `--stop_rule none`: plain NaVILA.
- `--fine_steps`: forward moves capped at 25 cm when stop probability >=
  `--t_fine` or NaVILA's last 4 decisions are turns both ways (searching).
- Nothing changes before decision `--min_decisions` (5); NaVILA's own stops
  are always kept; same 50 s time limit as the baseline.

**Evaluation:** fixed random subsets of the benchmark, compared with the
full run's results for the same episodes. On `subset_100.txt` the baseline
is 38% success / 50% oracle (9 + 3 "reached but didn't stop" episodes); on
`subset_200.txt` 36.5% / 49% (21 + 4).

### 1. Offline test of the stop signals (~30 min, no Isaac Sim)
```bash
cd ~/go2-sim/NaVILA-Bench
B=https://raw.githubusercontent.com/Prachi817/go2-vla-navigation/main/task3_vla_sim/scripts
curl -fsSO $B/stop_check_offline.py && curl -fsS -o scripts/patch_vlm_server_stopcheck.py $B/patch_vlm_server_stopcheck.py
cd scripts && python3 patch_vlm_server_stopcheck.py && cd ..
pkill -f vlm_server; sleep 5
cd scripts && nohup env -u PYTHONPATH PYTHONNOUSERSITE=1 ~/miniconda3/envs/navila/bin/python -u vlm_server_stopcheck.py \
  --model_path ~/go2-sim/checkpoints/navila-llama3-8b-8f --port 54321 --precision W8A16 \
  > ~/go2-sim/vlm_server_stopcheck.log 2>&1 & cd ..
sleep 90; tail -2 ~/go2-sim/vlm_server_stopcheck.log     # -> VLM Server listening
nohup python3 stop_check_offline.py > ~/go2-sim/stop_check.log 2>&1 &
```

**Results (2026-11-17):** 725 decisions from episodes 10-29. Raw data in
[`results/stop_check/`](results/stop_check/).

| Decisions | n | Says "yes" | Mean stop probability | Stop prob >= 0.1 | >= 0.3 |
|---|---|---|---|---|---|
| First 3 of each episode (not done) | 60 | 16.7% | 0.000 | 0% | 0% |
| NaVILA's own stop | 13 | 23.1% | 0.651 | 100% | 100% |
| 5 before a successful stop (near goal) | 25 | 32.0% | 0.090 | 24% | 16% |
| All | 725 | 45.7% | 0.022 | 4.6% | 2.9% |

- **The yes/no question doesn't work.** 90 of 725 answers weren't yes or
  no (NaVILA answered with a move, e.g. "The next instruction is turn
  right 15 degree"); it says yes at 17% of starts and only 23% of its own
  stops. Dropped.
- **The stop probability works.** Exactly 0 at every start, rises in the
  last 1-4 decisions before a stop (e.g. episode 18: 0.18, 0.33, then
  NaVILA stopped outside the goal radius), and is >= 0.1 on only 4.6% of
  all decisions.
- **Risk:** in a successful episode (14) it reached 0.33 at decision 38,
  four decisions before NaVILA's own stop at 42, so a 0.3 threshold can
  stop early. Hence two controller versions: `prob` (stop at 0.3, 25 cm
  steps at 0.1) and `fine` (25 cm steps at 0.1 only).

### 2. Controller runs (~2.5 min per episode)
```bash
cd ~/go2-sim/NaVILA-Bench
for f in run_controller.sh compare_runs.py subset_100.txt subset_200.txt; do curl -fsSO $B/$f; done
curl -fsS -o scripts/patch_eval_stopaware.py $B/patch_eval_stopaware.py
cd scripts && python3 patch_eval_stopaware.py && cd .. && chmod +x run_controller.sh
# vlm_server_stopcheck.py must be running (see 1.)
nohup ./run_controller.sh prob subset_100.txt --stop_rule=prob --t_stop=0.3 --fine_steps > ~/go2-sim/ctrl_prob.log 2>&1 &
# when done:
python3 compare_runs.py eval_results/go2_matterport_vision_loco_2024-09-25_23-22-02_ctrl_prob
```
Thresholds are placeholders until the offline test is in. Re-running the
baseline on the same list (`./run_controller.sh none subset_100.txt
--stop_rule=none`) measures run-to-run noise and logs stop probability vs
true distance for plain NaVILA.

**Results.** Raw data and reports in
[`results/controller_prob/`](results/controller_prob/) (full benchmark),
[`results/controller_none/`](results/controller_none/) (same-setup plain
NaVILA) and [`results/controller_fine/`](results/controller_fine/).

**Fair comparison: same 100 episodes (`subset_100.txt`), same code and
setup** (`none` = plain NaVILA run through `navila_eval_stopaware.py` with
`--stop_rule none`, 2026-11-21/22):

| Same 100 episodes, same setup | Success | Oracle success | SPL | Distance to goal |
|---|---|---|---|---|
| Plain NaVILA (`none`) | 0.48 | 0.58 | 0.456 | 4.76 m |
| NaVILA + controller (`prob`: stop at >= 0.3, 25 cm steps at >= 0.1) | 0.49 | 0.59 | 0.472 | 4.94 m |

**The controller adds about 1 point of success, which is within
run-to-run noise on 100 episodes.** It changes how episodes fail ("never
reached, stopped in the wrong place" 19 -> 10) but fixes and breaks
roughly as many as it gains.

**Earlier numbers that should not be used as the controller's effect.**
Before the `none` run existed, `prob` (0.49) and `fine` (0.46) were
compared with plain NaVILA from the full run weeks earlier (0.38 on these
100 episodes), which looked like +11 points. Re-run under the same setup,
plain NaVILA itself scored 0.48, so almost all of that gap is drift
between runs, not the controller. Likewise, `prob` on the full benchmark
(1,075 of 1,077 episodes; 2 hung) scored 0.499 vs 0.344 for the full run,
but that comparison mixes the same drift with the controller.

**What does hold:**
- **The stop probability tracks the true distance to the goal** (from the
  `prob` run's decision logs; distance logged for analysis only):

  | True distance | Decisions | Mean stop prob | >= 0.1 | >= 0.3 |
  |---|---|---|---|---|
  | < 1 m | 81 | 0.245 | 64.2% | 37.0% |
  | 1-3 m | 362 | 0.051 | 15.7% | 5.2% |
  | 3-5 m | 463 | 0.017 | 5.4% | 1.3% |
  | > 5 m | 2007 | 0.013 | 3.2% | 1.2% |

- In `prob`, 35 of the 53 controller stops were inside the 3 m goal
  radius and ended as successes; the other 18 stopped too early.

**Run-to-run variation, measured along the way:**
- Plain NaVILA on the same 100 episodes: 0.38 (full run) vs 0.48 (`none`).
- In `fine`, 14 of the 44 episodes the controller never touched changed
  outcome versus the full run (9 better, 5 worse).
- `prob` vs `fine` in the 47 episodes where `prob` never forced a stop
  (identical settings in effect): different decision sequences in 35,
  different outcome in 4.
- Episodes 10-29 run twice weeks apart: 5/20 both times, 4 flips.

So comparisons are only meaningful within one setup and run period, and
small effects need many more than 100 episodes. The cause of the drift
between the full run and later runs (eval script version, server version
or the machine) was not isolated.

**Possible next steps:** a smarter stop rule (e.g. require the stop
probability to stay high for 2 decisions, or combine it with how far the
robot has walked), and a same-setup comparison on `subset_200.txt` or
the full benchmark.

## Custom instructions

Does NaVILA handle instructions written the way we'll talk to the real
robot (Task 4)? We keep 5 benchmark routes (same house, start, goal and
scoring) and replace only the wording, in
[`custom_instructions.json`](scripts/custom_instructions.json). The
landmarks come from the Task 3 episode videos.

| Route | Benchmark episodes (full-run result) | Our wording |
|---|---|---|
| A | 0, 1 (both success) | "Leave the bedroom and turn left. Go into the living room and stop on the rug past the gray couch." |
| B | 3 (stopped in wrong place) | "Walk along the pool to the bar and stop at the corner of the bar." |
| C | 7, 8 (both success) | "Cross the big hall and stop in the archway on the far side." |
| D | 9 (reached, never stopped), 10 (stopped in wrong place), 11 (success) | "Go past the dining table, turn right into the kitchen, and stop in the pantry between the shelves." and "Go to the pantry." |
| E | 13 (stopped in wrong place) | "Walk past the couch into the kitchen. Turn left at the doors to the outside, go down the hallway, and stop where four hallways meet." |

Route D already shows wording matters: three benchmark instructions for
the same route give three outcomes. In the videos, the success (11, "turn
right to go between the kitchen counters") turns into the kitchen; episode
9 ("continue towards the kitchen") goes straight past it, past the
living-room sofa and into a hallway.

The run re-runs the originals alongside our wording (same code, same
conditions), each twice. Plain NaVILA, no controller.
```bash
cd ~/go2-sim/NaVILA-Bench
for f in custom_instructions.json make_custom_episodes.py compare_custom.py; do curl -fsSO $B/$f; done
python3 make_custom_episodes.py custom_instructions.json --repeats 2   # -> 30 episodes, check for WARNING lines
# vlm_server_stopcheck.py running, navila_eval_stopaware.py patched (see Stop-aware controller)
nohup ./run_controller.sh custom eval_results/custom/custom_list.txt --stop_rule=none \
  --episodes_file=eval_results/custom/custom_episodes.json.gz > ~/go2-sim/ctrl_custom.log 2>&1 &   # ~75 min
python3 compare_custom.py eval_results/go2_matterport_vision_loco_2024-09-25_23-22-02_ctrl_custom
```

**Results (2026-11-17):** raw data and report in
[`results/custom/`](results/custom/).

| Route | Benchmark wording (2 runs each) | Our wording (2 runs each) |
|---|---|---|
| A | ep 0: 2/2, ep 1: 2/2 | 1/2 (other run: reached, never stopped) |
| B | ep 3: 0/2 (stopped in wrong place) | 0/2 (never stopped, 8.4 m away) |
| C | ep 7: 2/2, ep 8: 2/2 | 2/2 |
| D | ep 9: 0/2 (reached, never stopped), ep 10: 2/2, ep 11: 2/2 | long: 0/2, "Go to the pantry.": 0/2 (all reached, never stopped) |
| E | ep 13: 0/2 (stopped in wrong place) | 0/2 (stopped / ended 14-15 m away) |
| **Total** | **12/18 (67%)** | **3/12 (25%)** |

- **Our shorter, everyday wording did worse**, mostly by never stopping:
  "Go to the pantry." ended 2.6 m from the goal (inside the 3 m radius)
  in both runs without NaVILA saying stop. The benchmark instructions
  describe the stopping point in detail ("halfway between the two shelves
  on the right"); NaVILA seems to need that to decide it is done. For
  Task 4, instructions need a clear, specific stopping point.
- **Runs within one session are very repeatable**: all 9 benchmark
  episodes gave the same outcome both times, mostly at the same distance.
  Across sessions they can differ: episode 10 failed in the full run and
  succeeded twice here.
- Caveat: 6 instructions, written from the episode videos; some stopping
  points may be described imperfectly.

**What the stop probability would have done here.** The decision logs
record the true distance to the goal at every decision, so stopping at
the first decision (from the 5th) with stop probability >= t can be
simulated exactly: the robot would end where it was at that decision.

| Threshold | Benchmark wording | Our wording | Failures fixed | Successes lost |
|---|---|---|---|---|
| none (plain NaVILA) | 12/18 | 3/12 | - | - |
| 0.1 | 14/18 | 5/12 | 4 | 0 |
| 0.3 | 14/18 | 4/12 | 3 | 0 |
| 0.5 | 12/18 | 3/12 | 0 | 0 |

In the "reached, never stopped" runs the stop probability did rise inside
the goal area (episode 9: up to 0.37; route A, our wording: 0.48). This
is in-sample and small. The real test, the controller on 100 benchmark
episodes against plain NaVILA under the same setup, showed only +1 point
(see [Stop-aware controller](#stop-aware-controller)).

### Trying your own instruction

[`try_instruction.py`](scripts/try_instruction.py) runs one episode with an
instruction you type, on a benchmark route (same house, start, goal and
scoring). It prints NaVILA's decisions as they happen, then the result and
the video path (~2-3 min per try). NaVILA reads the instruction once at the
start of an episode, so it can't be changed mid-run.
```bash
cd ~/go2-sim/NaVILA-Bench
curl -fsSO https://raw.githubusercontent.com/Prachi817/go2-vla-navigation/main/task3_vla_sim/scripts/try_instruction.py
python3 try_instruction.py --list                     # routes A-E and their original instructions
python3 try_instruction.py --route D "Go to the pantry and stop between the two shelves on the right."
python3 try_instruction.py --base 7 "Cross the hall and stop in the archway."   # any episode 0-1076
python3 try_instruction.py --route D "Go to the pantry." --stop_rule prob --fine_steps   # with the controller
```
Needs the VLM server running. Each try is saved in `eval_results/try/`
(episode file, settings, log); results and videos go to
`eval_results/go2_matterport_vision_loco_2024-09-25_23-22-02_try/`.

**Tries on route D (2026-12-08)**, raw data in
[`results/tries/`](results/tries/). Benchmark original: "Walk straight
past the table and turn right to go between the kitchen counters and walk
straight past the refrigerator into the pantry and stop halfway between
the two shelves on the right."

| Try | Instruction | Controller | Result | Final / closest distance | Walked |
|---|---|---|---|---|---|
| 1 | "Go to the pantry and stop between the two shelves on the right." | no | never reached the goal area, never stopped | 3.58 / 3.55 m | 11.8 m |
| 2 | "Go past the dining table and turn right between the kitchen counters. Walk into the pantry and stop between the two shelves on the right." | no | reached the goal area, never stopped | 2.56 / 2.45 m | 16.4 m |
| 3 | same as 2 | `prob` + 25 cm steps | same as 2 (identical decisions) | 2.56 / 2.45 m | 16.4 m |

- **Naming the destination and stopping point is not enough:** try 1
  turned on the spot for about 10 decisions (searching) and never found
  the route. Adding the route ("past the dining table, turn right between
  the kitchen counters") got NaVILA to the goal area in try 2.
- **It still didn't stop:** in tries 2 and 3 NaVILA's stop probability
  never exceeded 0.0003, even inside the goal area, so the controller's
  0.3 threshold correctly never triggered. The controller can only help
  when NaVILA is at least partly confident it has arrived.

## Known caveats

- **8-bit, not fp16.** The NaVILA paper's numbers use full precision.
  Running whole episodes in fp16 would need Isaac Sim and NaVILA on
  separate GPUs, or a 24 GB+ card; the
  [8-bit vs fp16 test](#8-bit-vs-fp16-test) compares their decisions
  instead and found 96.8% agreement.
- **`PYTHONPATH` from new terminals.** After a reboot, new terminals set
  `PYTHONPATH` to ROS and system folders (`/usr/lib/python3/dist-packages`
  etc.), so the `navila` Python picks up the system's numpy 1.21.5 and the
  server crashes with `ImportError: this version of pandas is incompatible
  with numpy < 1.22.4`. All server commands here start with
  `env -u PYTHONPATH` for that reason; `run_many.sh` and
  `run_controller.sh` already unset it.
- **Patched installed library.** The 8-bit fix edits the installed
  Transformers file in the `navila` env. Reinstalling Transformers or
  re-running NaVILA's `cp -rv transformers_replace` step undoes it - re-run
  `fix_transformers_8bit.sh`.
- **`pillow==10.2.0` pinned in `vlnce-isaac`.** Pip may warn that some
  package wants `pillow>=11`; it hasn't caused problems. Upgrading Pillow in
  that env will bring the torchvision crash back.
- **Disk.** ~26 GB free after the checkpoint; **13 GB (99% full) after the
  full run and backups** (2026-11-03). `~/.local` (93 GB) and
  `~/.local.bak` (40 GB) look like leftovers of Task 2's `~/.local` pip
  problem, but this is a shared account - check before deleting anything.

## Next steps

- [x] Add Run 3 (indexes 10-209) results and outcome breakdown above.
- [x] Remaining episodes (indexes 210-1076) for a full-split comparison
      with the paper (Run 4).
- [x] Run the [8-bit vs fp16 test](#8-bit-vs-fp16-test) and fill in its results.
- [x] Count "stuck at the start" episodes on the full split: 38 moved
      less than 1 m (see Run 4).
- [x] Custom instructions: written for 5 routes, with an episode builder
      and per-route comparison (see [Custom instructions](#custom-instructions)).
- [x] Bridge toward Task 4: Go2 camera -> NaVILA server -> Task 1
      commands, in [`task4_real_go2/`](../task4_real_go2/); matches
      `get_vel_command()` on 35,594 of 35,597 Task 3 answers.
- [x] Run the offline stop-check test and set the controller thresholds:
      stop probability works, yes/no question dropped.
- [x] Run the custom-instruction episodes: 12/18 benchmark wording vs
      3/12 ours.
- [x] Run the stop-aware controller on `subset_100.txt` (`prob`, `fine`)
      and on the full benchmark (`prob`).
- [x] Re-run plain NaVILA on `subset_100.txt` with the same code: 0.48 vs
      0.49 with the controller (see [Stop-aware controller](#stop-aware-controller)).
- [x] Add the full-benchmark `prob` run and the `none` run to `results/`.
- [ ] Try a smarter stop rule; same-setup comparison on more episodes.
