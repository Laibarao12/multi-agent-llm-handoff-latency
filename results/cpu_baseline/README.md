# CPU baseline on MMLU-Redux

5,632 questions, run on a laptop with an Intel Core i7-8665U CPU and 16 GB of memory.
All three methods used greedy decoding and at most 64 new tokens. In T2T the message from the first model was also limited to 64 tokens.

| Method | Files | Accuracy | Mean latency (ms) | Median latency (ms) |
|---|---|---:|---:|---:|
| Single | `Qwen3-0.6B_*` | 35.21% | 8,943.22 | 7,493.69 |
| T2T | `two_stage_*` | 40.34% | 25,304.18 | 20,424.11 |
| C2C | `Rosetta_*` | 43.24% | 28,709.07 | 24,304.17 |

Three T2T questions have unusually long times (about 55, 12 and 9 minutes). They are kept in the file and in the table.
Without them the T2T mean is 24,502.74 ms and the median is 20,421.18 ms.

The software versions of this run were not recorded. CPU and GPU times should not be mixed.
The `.yaml` files are the settings used for each method with the C2C evaluation code.
