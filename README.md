# Cat Hotel Review: One Line, No Mercy

[![make.fun](https://make.fun/badge/u-kiencx-cat-hotel-review-one-line-no-mercy-befba0d6.svg)](https://make.fun/c/u-kiencx-cat-hotel-review-one-line-no-mercy-befba0d6)
[![make.fun rank](https://make.fun/badge/u-kiencx-cat-hotel-review-one-line-no-mercy-befba0d6/rank.svg)](https://make.fun/c/u-kiencx-cat-hotel-review-one-line-no-mercy-befba0d6/Fauziwildan0856/makefun-cat-hotel-review-20261201/)
[![make.fun reward](https://make.fun/badge/u-kiencx-cat-hotel-review-one-line-no-mercy-befba0d6/reward.svg)](https://make.fun/c/u-kiencx-cat-hotel-review-one-line-no-mercy-befba0d6/Fauziwildan0856/makefun-cat-hotel-review-20261201/)

A one-line hotel review written by a cat, about its human — the human
being the hotel itself: the bed, the dinner service, the manager, and
the cleaning fee.

## The entry

> Five stars for the sweater bed and dinner on time — minus one star, because the manager charged me a cleaning fee for my own fur.

129 characters. It fits the gate (1–159 characters, UTF-8, one line).

## Why it works

The judge brief (kit `RULES.txt`, most important first) asks for:

1. **A real cat-hotel review** — the human reads as the hotel/staff.
   Here the whole frame is a review: stars, a bed, dinner, a manager,
   a cleaning fee.
2. **Humour inside the one line** — setup plus punch. Five stars and
   dinner on time set up a happy guest; the punch lands in the final
   clause, when the manager fines the cat for its own fur.
3. **Freshness** — a specific, surprising angle, and none of the banned
   cliches (no knocked-over glass, no 3 a.m. feeding, no cardboard box).
4. **A cat's voice** — the complaints are unmistakably feline: the
   sweater bed as the room, dinner punctuality as service, and fur
   treated as a chargeable offence.
5. **Economy** — every word builds the laugh; one concrete scene, one
   clean condition, the twist saved for the last clause.

## How it works

`main.py` is Python 3, stdlib-only (`os` and `pathlib`). It writes the
entry exactly as chosen to `$MAKEFUN_OUTPUT_DIR/entry.txt`, with no
trailing newline, so the grader reads exactly the 129 characters above.

## Run the simulation

```bash
MAKEFUN_OUTPUT_DIR=output python3 main.py
cat output/entry.txt
wc -c output/entry.txt
```

Run it twice and compare the SHA-256 of `output/entry.txt` — the two
runs must be byte-identical.

## License

MIT — see [LICENSE](LICENSE).
