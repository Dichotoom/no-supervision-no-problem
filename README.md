# Group Relative Policy Optimization for Mathematical Reasoning

This repository contains the code developed for my bachelor's thesis:

**No Supervision, No Problem: Pure Reinforcement Learning Improves Mathematical Reasoning in Small Language Models**

The code uses **Group Relative Policy Optimization (GRPO)** to study mathematical reasoning in small Qwen models on GSM8K. The resulting paper was accepted at the SLLM workshop at ECAI 2025.

- [Bachelor's thesis](https://fse.studenttheses.ub.rug.nl/36470/)
- [Workshop paper listing - University of Groningen](https://ml.ai.rug.nl/en/research)

## Usage

Use Python 3.11 in a virtual environment. For GPU training, first install [PyTorch 2.4.1 with a compatible CUDA build](https://docs.pytorch.org/get-started/previous-versions/#v241). The original training runs used one NVIDIA A100 (40 GB).

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Edit your experiment settings in [`config/experiment_config.yaml`](config/experiment_config.yaml). See the thesis for the full experimental setup and reported results.

### GRPO training and evaluation

```bash
python run_experiment.py --mode train --config config/experiment_config.yaml
```

### Baseline evaluation

```bash
python run_experiment.py --mode baseline --config config/experiment_config.yaml
```

### Both training and baseline evaluation

```bash
python run_experiment.py --mode both --config config/experiment_config.yaml
```
