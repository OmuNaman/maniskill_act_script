<div align="center">

<img src="https://vizuara.ai/logo.png" alt="Vizuara AI Labs" width="240px">

# ManiSkill ACT Training Scripts

<p align="center">
  <strong>Community-maintained by <a href="https://vizuara.ai">Vizuara AI Labs</a></strong>
</p>

<p align="center">
  <em>One-command training pipeline for ManiSkill robotics tasks with ACT policy</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ManiSkill-v3.0+-blue?style=for-the-badge&logo=python" alt="ManiSkill">
  <img src="https://img.shields.io/badge/ACT-Policy-green?style=for-the-badge" alt="ACT">
  <img src="https://img.shields.io/badge/RunPod-Ready-orange?style=for-the-badge&logo=docker" alt="RunPod">
  <img src="https://img.shields.io/badge/RTX_4090-Optimized-red?style=for-the-badge&logo=nvidia" alt="RTX 4090">
</p>

<p align="center">
  <a href="https://github.com/VizuaraAILabs/ACT-Maniskill">GitHub</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#notebooks">Notebooks</a> •
  <a href="#configuration-options">Configuration</a>
</p>

---

</div>

## What is This?

A **production-ready** training setup for **Action Chunking with Transformers (ACT)** on **ManiSkill** robotics tasks. Designed for researchers, hobbyists, and teams who want to train imitation learning policies **fast** without setup headaches.

---

## Quick Start

### Prerequisites
- **Python 3.8+**
- **CUDA-capable GPU** (RTX 3060+ recommended)
- **Git**
- **16GB+ RAM** (32GB recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/VizuaraAILabs/ACT-Maniskill.git
cd ACT-Maniskill
```

### Step 2: Setup Environment (RunPod or Linux)

```bash
bash setup_maniskill.sh
```

This installs ManiSkill, sets up Vulkan for rendering, and verifies your environment.

**After setup**, you can explore demo trajectories using `maniskill_official_replay.ipynb`.

### Step 3: Train ACT Policy

```bash
bash train_act.sh
```

The script will guide you through:
- W&B setup (optional)
- Number of demos to use (recommended: 100)
- Training iterations (recommended: 30,000 for PickCube)
- **Evaluation settings** (see important notes below)

**After training**, visualize results using `visualize_results.ipynb`.

### Important Training Notes

**Parallel Evaluation Environments:**
- When prompted for "Parallel eval environments", **keep it at 1**
- Setting >1 currently has known issues (will be fixed soon)

**Evaluation Episodes:**
- Evaluation runs on CPU and can be slow
- **Recommended: 10-20 episodes** for faster feedback during training
- Use 100 episodes if you're comfortable with longer evaluation times (~15 min per eval)
- Training itself is fast - evaluation is the slow part

---

## Notebooks

### 1. `maniskill_official_replay.ipynb`
**Explore and visualize demo trajectories**
- Download demo datasets
- Replay trajectories with official ManiSkill tools
- Generate videos of demonstrations
- Understand observation modes (state, RGBD, etc.)

### 2. `visualize_results.ipynb`
**View training results**
- Display inference videos
- Compare policy performance
- Quick results browser

---

## Project Structure

```
ACT-Maniskill/
├── train_act.sh                    # Main training pipeline
├── setup_maniskill.sh              # RunPod setup script
├── maniskill_official_replay.ipynb # Demo exploration
├── visualize_results.ipynb         # Results viewer
└── README.md                       # You are here
```

After training, you'll have:
```
results/
├── replay_videos/        # Videos of expert demonstrations
├── inference_videos/     # Videos of trained policy
└── tensorboard/          # Training logs
```

---

## Configuration Options

The script uses **interactive prompts** with sensible defaults, but you can also set environment variables:

```bash
export TOTAL_ITERS=50000        # Training iterations
export EVAL_FREQ=5000           # Evaluate every N iterations
export NUM_DEMOS=100            # Number of demonstrations
export MAX_EPISODE_STEPS=125    # Episode length
export NUM_EVAL_ENVS=10         # Parallel eval environments
export SEED=42                  # Random seed

bash train_act.sh
```

### Recommended Settings by Task

| Task | Demos | Iterations | Time (RTX 4090) | Success Rate |
|------|-------|-----------|-----------------|--------------|
| PickCube-v1 | 100 | 30,000 | ~15 min | 95%+ |
| StackCube-v1 | 200 | 100,000 | ~45 min | 85%+ |
| PushT | 300 | 100,000 | ~60 min | 90%+ |
| Custom (Hard) | 500+ | 400,000 | ~3 hours | Varies |

---

## Bug Fixes Included

This repository automatically patches several known issues:

### 1. Device Mismatch in Evaluation
**Problem:** Model outputs actions on GPU, but normalization stats remain on CPU  
**Fix:** Auto-patches `act/evaluate.py` to move tensors to correct device

### 2. Vulkan Configuration
**Problem:** ManiSkill rendering fails on cloud instances  
**Fix:** `setup_maniskill.sh` creates proper Vulkan ICD configs

### 3. Interactive Mode Compatibility
**Problem:** Scripts fail in headless environments  
**Fix:** Proper terminal handling and user input validation

---

## Training Pipeline Details

### Step-by-Step Workflow

```mermaid
graph TD
    A[Start] --> B[Clone ManiSkill]
    B --> C[Setup W&B Optional]
    C --> D[Download Demos]
    D --> E[Select Parameters]
    E --> F[Replay to RGBD]
    F --> G[Train ACT Policy]
    G --> H[Run Inference]
    H --> I[Save Videos & Metrics]
    I --> J[Done!]
```

### Training Details
- **Architecture:** Action Chunking Transformer (ACT)
- **Observations:** RGBD (RGB + Depth images)
- **Backend:** GPU-accelerated (PhysX CUDA)
- **Optimizer:** AdamW
- **Scheduler:** Cosine annealing
- **Mixed Precision:** FP16 (automatic)

---

## Monitoring Training

### Option 1: Weights & Biases (Recommended)
Enable during setup:
```
Enable W&B tracking? (y/n): y
Enter your W&B API key: <paste-key>
```
View real-time:
- Loss curves
- Success rate over time
- Evaluation videos
- System metrics

### Option 2: TensorBoard
```bash
tensorboard --logdir results/tensorboard --port 6006
```

---

## Video Outputs

After training completes, check:

```bash
results/
├── replay_videos/           # Expert demonstrations
│   ├── trajectory_0.mp4
│   ├── trajectory_1.mp4
│   └── ...
└── inference_videos/        # Trained policy
    ├── episode_0.mp4
    ├── episode_1.mp4
    └── ...
```

Use `visualize_results.ipynb` to view them in Jupyter!

---

## Contributing

Found a bug? Have an improvement? We welcome contributions!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## Resources

### Official Documentation
- [ManiSkill Docs](https://maniskill.readthedocs.io/)
- [ACT Paper](https://arxiv.org/abs/2304.13705)
- [ManiSkill GitHub](https://github.com/haosulab/ManiSkill)

### Tutorials & Guides
- [ManiSkill ACT Baseline](https://github.com/haosulab/ManiSkill/tree/main/examples/baselines/act)
- [Imitation Learning Basics](https://huggingface.co/learn/deep-rl-course/unit7/introduction)
- [RunPod Setup Guide](https://docs.runpod.io/)

---

## Troubleshooting

### "Vulkan not working"
Run `bash setup_maniskill.sh` to install dependencies. If still failing, you can still train with state-based observations.

### "CUDA out of memory"
Reduce batch size or number of parallel eval environments:
```bash
export NUM_EVAL_ENVS=1
bash train_act.sh
```

### "W&B login failed"
Skip W&B or get API key from [wandb.ai/authorize](https://wandb.ai/authorize)

### "Demo download stuck"
Check internet connection. Manually download:
```bash
python -m mani_skill.utils.download_demo "PickCube-v1"
```

---

## License

This project inherits the license from the original [ManiSkill](https://github.com/haosulab/ManiSkill) repository (MIT License).

Scripts and notebooks in this repository are provided as-is for educational and research purposes.

---

## Acknowledgments

This repository is built on top of the excellent work from:

- **[ManiSkill Team](https://github.com/haosulab/ManiSkill)** - For the incredible robotics simulation platform
- **[ACT Authors](https://tonyzhaozh.github.io/aloha/)** - For the Action Chunking Transformer architecture
- **RunPod Community** - For cloud GPU infrastructure

Special thanks to all contributors and the robotics community!

---

<div align="center">

### If this helped you, consider starring the repo!

**Maintained by [Vizuara AI Labs](https://vizuara.ai)**

[![GitHub stars](https://img.shields.io/github/stars/VizuaraAILabs/ACT-Maniskill?style=social)](https://github.com/VizuaraAILabs/ACT-Maniskill)
[![GitHub forks](https://img.shields.io/github/forks/VizuaraAILabs/ACT-Maniskill?style=social)](https://github.com/VizuaraAILabs/ACT-Maniskill/fork)

</div>
