# Latency-Aware Adaptive Handoff for Multi-Agent LLM Systems

Experiments and results for my MS Data Science thesis (Thesis 1).
Laiba Rao, supervised by Dr. Muhammad Nouman Noor.

The thesis studies how to reduce latency when LLM agents pass work to each other.
Thesis 1 looked at an earlier step: how two small language models communicate, and what that costs in time.
There is no role-based multi-agent experiment in this repository yet. That is planned for Thesis 2.

## Setup

| Item | Value |
|---|---|
| Receiver model | Qwen3-0.6B |
| Source model | Qwen2.5-0.5B-Instruct |
| Baseline method | Cache-to-Cache (C2C), https://github.com/thu-nics/C2C |
| GPU pilots | Kaggle Tesla T4, Python 3.13.16, PyTorch 2.11.0+cu130, Transformers 4.52.4 |

The C2C method and its pretrained fuser belong to the original authors. Their code is not copied here.
The notebooks clone it from the link above.

## Folders

- `notebooks/` : adaptive routing, progressive reconstruction and sparse fusion
- `results/gpu_baseline/` : per-question results for Single, T2T and C2C on four datasets
- `results/exp1_adaptive/` to `results/exp4_answer_slot/` : results of the four pilots
- `results/cpu_baseline/` : CPU run on MMLU-Redux, with its own README

In the baseline files, `Qwen3-0.6B_*` is Single, `two_stage_*` is T2T and `Rosetta_*` is C2C.

## GPU baseline

Accuracy / mean generation latency per question.

| Dataset | Questions | Single | T2T | C2C |
|---|---:|---:|---:|---:|
| MMLU-Redux | 5,632 | 35.21% / 550 ms | 40.04% / 2,590 ms | 43.04% / 907 ms |
| OpenBookQA | 500 | 39.40% / 479 ms | 38.20% / 2,334 ms | 52.00% / 657 ms |
| ARC-Challenge | 1,150 | 40.17% / 546 ms | 45.91% / 2,466 ms | 54.35% / 819 ms |

GSM8K files are included, but accuracy should not be used. Answers were cut off at 64 tokens.

## Pilots

| Experiment | Questions | Outcome |
|---|---:|---|
| 1. Adaptive routing | 40 | 5.59% faster than C2C, same observed accuracy, slower than Single |
| 2. Progressive reconstruction | 40 | Slower than full reconstruction, because no work overlapped |
| 3. Sparse fusion | 40 validation, 60 test | No sparse setting met the accuracy and latency rule |
| 4. Answer-slot decoding | 120 | Faster than C2C, but a simple single-model version was almost as accurate and much faster |

These are small pilots and not final evaluations. The notebook for experiment 4 is not available. Its saved results and settings are included.

## Running the notebooks

Open a notebook on Kaggle, turn on a T4 GPU and internet access, and run all cells from top to bottom.
