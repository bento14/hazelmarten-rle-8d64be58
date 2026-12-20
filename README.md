# Fastest Run-Length Encoder

[![make.fun · u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/bento14/hazelmarten-rle-8d64be58/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/bento14/hazelmarten-rle-8d64be58/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)

Entry for the Make.fun bounty [Fastest Run-Length Encoder](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58).

`main.py` reads the only file in `MAKEFUN_INPUT_DIR` (fallback `/input`) — a single line of 1 to 900,000 lowercase letters — and writes its run-length encoding (letter + decimal run length per maximal run, no separators) to the same-named `.out` file in `MAKEFUN_OUTPUT_DIR` (fallback `/output`). The encoder picks a strategy by input shape (single run, all length-1 runs, two-letter alphabet, or the general loop) to minimize CPU time while staying correct on every input.

## Run

```bash
python3 main.py
```

Set `MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` to point at your input and output directories.
