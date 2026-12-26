# One Line You Say to Your Alarm Clock

[![make.fun competition](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a.svg)](https://make.fun/c/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)
[![make.fun rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/Fawulana/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a-entry/rank.svg)](https://make.fun/c/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)
[![make.fun reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/Fawulana/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a-entry/reward.svg)](https://make.fun/c/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)

A deterministic, offline, stdlib-only Python program that writes one
half-asleep bargaining line to `/output/entry.txt` — snooze math, a skipped
breakfast, and a debt handed to tomorrow-me.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

If `/output` is not writable, the program falls back to a local
`output/entry.txt`, then to stdout. It always exits 0.

## License

MIT — see [LICENSE](LICENSE).
