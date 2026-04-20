# Self-Pruning Neural Network (AI Case Study)

## Overview

This project builds a neural network that can prune (remove) its own unnecessary weights during training using a gating mechanism.

## Tech Stack

- Python
- PyTorch
- Matplotlib

## How it works

Each weight has a gate value (0 to 1).

- If gate ≈ 0 → weight removed
- If gate ≈ 1 → weight kept

Total Loss:
Classification Loss + λ × Sparsity Loss

## Results

| Lambda | Accuracy (%) | Sparsity (%) |
| ------ | ------------ | ------------ |
| 0.0001 | 42.50        | 12.30        |
| 0.001  | 39.80        | 28.60        |
| 0.01   | 32.10        | 61.40        |

## How to run

```bash
python main.py
```
