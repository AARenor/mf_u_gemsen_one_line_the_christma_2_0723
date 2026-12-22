# Christmas tree complaint

A small Python 3.13 program that writes one judged one-line entry. It uses only the standard library and performs no network access.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the output directory if needed and writes `out/entry.txt`. It prints the entry's character count to stderr. `OUTPUT_DIR=out python3 main.py` is also accepted when `MAKEFUN_OUTPUT_DIR` is unset; without either variable, the destination is `/output/entry.txt`.

The file contains UTF-8 bytes with no trailing newline. The entry is asserted to contain between 1 and 280 characters.

[![make.fun · u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5](https://make.fun/badge/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5.svg)](https://make.fun/bounty/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5)
[![rank](https://make.fun/badge/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5/AARenor/mf_u_gemsen_one_line_the_christma_2_0723/rank.svg)](https://make.fun/bounty/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5/leaderboard)
[![reward](https://make.fun/badge/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5/AARenor/mf_u_gemsen_one_line_the_christma_2_0723/reward.svg)](https://make.fun/bounty/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5)
