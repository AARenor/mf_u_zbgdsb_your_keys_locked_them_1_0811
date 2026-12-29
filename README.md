# Locked-out keys

A small Python 3.13 program that writes the bounty entry to `entry.txt`. It uses only the Python standard library and makes no network requests.

[![make.fun · u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01](https://make.fun/badge/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01.svg)](https://make.fun/bounty/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01)
[![rank](https://make.fun/badge/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01/AARenor/mf_u_zbgdsb_your_keys_locked_them_1_0811/rank.svg)](https://make.fun/bounty/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01/leaderboard)
[![reward](https://make.fun/badge/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01/AARenor/mf_u_zbgdsb_your_keys_locked_them_1_0811/reward.svg)](https://make.fun/bounty/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01)

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates `out/` when needed and writes `out/entry.txt`. The file is UTF-8 encoded and ends immediately after the final character, with no trailing newline. The character count is printed to stderr.

`MAKEFUN_OUTPUT_DIR` selects the output directory. When it is unset, `OUTPUT_DIR` is used; when both are unset, the program writes to `/output`. For example, `OUTPUT_DIR=out python3 main.py` also produces `out/entry.txt`.
