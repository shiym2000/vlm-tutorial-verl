# VLM-Tutorial-VeRL

A step-by-step tutorial for training vision–language models (VLMs) with [VeRL](https://github.com/verl-project/verl).

## :package: Installation

``` bash
# 1. clone and navigate
git clone https://github.com/shiym2000/vlm-tutorial-verl.git
cd vlm-tutorial-verl

# 2. create a conda environment, activate it and install packages
conda create -n verl python=3.10
conda activate verl
git clone https://github.com/volcengine/verl.git
cd verl
bash scripts/install_vllm_sglang_mcore.sh
pip install --no-deps -e .
```

## :rocket: Getting Started

### 1. Supervised Fine-Tuning (SFT)

### 2. Group Relative Policy Optimization (GRPO)
