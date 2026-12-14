# CLAUDE.md

## What this is

SFERS (Simulation Framework for Electroactive Robotic Sheet) is the code for the ICRA 2022 paper
"Scalable Simulation and Demonstration of Jumping Piezoelectric 2-D Soft Robots" (Zheng et al.).
It simulates planar piezoelectric soft robots as 1-D arrays of actuators. Each actuator is a
pseudo-rigid-body chain of `m` links joined by torque-controlled joints, and PyBullet runs in
DIRECT mode (no GUI). The piezo torque model is `tor_vol_the`: a joint spring toward
`-beta*V`, with damping `dampingEta`.

## Layout

- `src/sfers/robot_models/model_parameters.py`: trimorph material and geometry parameter sets
  (`'trimorph parameter 2'` is used everywhere). Units are CGS.
- `src/sfers/robot_simulation/create_actuator.py`: `RobotBase` builds the multi-body and does the voltage-to-torque control step.
- `src/sfers/robot_simulation/inchworm_envs.py`: simulators. These are the cantilever (`SingleActuatorCantilever*`),
  the inchworm gaits (`Inchworm`, `InchwormBackward`, `InchwormCrawl`, `FullFrictionalInchworm`, ...),
  the period/delay scans (`*PeriodScan`, which use a `multiprocessing.Pool` of `os.cpu_count()` workers and write `data/<folder>/*.npz`),
  and the jumping/moving schedules (`EfficientJumper*`, `EfficientMover*`).
- `src/sfers/robot_simulation/recorder.py`: matplotlib/OpenCV video recorders, live or from saved `.npz` data.
- `src/sfers/utils/simulator_evaluation.py`: helpers shared by the tests.
- `tests/test_simulators.py`: pytest suite (short runs, `simCycles=10`).
- `examples/*.ipynb`: the paper's jumping delay scan, efficient-mover scan, plots and video. They need `data/` folders that are not in the repo.

## Build / run

`setup.py` pins `python_requires <=3.9.1` and `pybullet==2.5.5`, which has no wheel for Python 3.8, so it builds from source in about 3 minutes.

```
docker build -t osrr/zhiwuz__sfers:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/zhiwuz__sfers:demo          # jumping demo
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/zhiwuz__sfers:demo python -m pytest -q tests/
```

## Docker

- `Dockerfile`: `python:3.8-slim-bookworm`, with build-essential for pybullet and libgl1/libglib2.0-0 for opencv.
  It installs the requirements.txt versions, capped to releases that support Python 3.8; jupyter is left out. Then
  `pip install --no-deps -e .`, and the image runs as the non-root user `sfers`.
- `docker/jump_demo.py`: a headless, shortened version of `examples/jumping_delay_scan.ipynb`. Actuators 2-4 are driven
  (520/-1500/520 V) for `delay` seconds and then switched off. For each delay it prints the jump height (the max over time of the
  lowest node height), writes a CSV and the trajectories as npz to `$SFERS_OUT` (or a temp dir), and prints `[demo] RESULT: PASS|FAIL`.
  The environment variables are `SFERS_DELAYS`, `SFERS_SIM_TIME`, `SFERS_M` and `SFERS_WORKERS`.
- Speed: with m=3 and dt=2e-5/240 s, one process runs about 7k steps/s, so 0.1 s of simulated time takes about 3.5 min.
