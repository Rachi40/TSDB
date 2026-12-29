Title: fix(physionet_2012): treat the code -1 as missing
Repository: WenjieDu/TSDB, into dev
Branch: fix/physionet2012-missing-code

---

# What does this PR do?

In PhysioNet 2012, "a value of -1 indicates missing or unknown data", and all valid values are non-negative ([description of the data](https://www.physionet.org/content/challenge-2012/1.0.0/phase1/)). This concerns the values recorded on admission, such as `Height`, `Gender` and `Weight`. `Weight` is also a time series.

Before: `load_physionet2012` kept -1 as a measurement. The loader then averages all values of an hour, so an unknown weight on admission and a real one later in the same hour gave a number that nobody measured. For -1 and 80 kg it returned 39.5. After that, the code can no longer be recognized.

After: -1 becomes NaN before the values are averaged, so the example gives 80. A record whose height is unknown gets NaN for `Height`.

I know that TSDB keeps raw values where it can, such as -200 in the Italy air quality data. Here the values are already averaged, so the code cannot be handled later.

This changes the loaded data. An existing parsed cache still holds the old values until it is rebuilt, for example with `tsdb.load("physionet_2012", use_cache=False)`.

The new test loads small records with these cases. It fails without the fix. All offline tests pass on Linux with Python 3.10 and 3.14 (`pytest -m "not network"`: 171 passed), and so do `ruff check` and `ruff format --check`. I could not download the real dataset on my test machine, so I have not counted how many records change.

## Before submitting

- [ ] Was this discussed/approved via a GitHub issue? No, there is no issue for it.
- [x] I have commented my code, particularly in hard-to-understand areas.
- [x] I have written necessary tests and already run them locally.

Assisted by Claude Code
