# u-coral-stork-91-apakah-semua-air-sama-09b3382a-bot

[![make.fun · u-coral-stork-91-apakah-semua-air-sama-09b3382a](https://make.fun/badge/u-coral-stork-91-apakah-semua-air-sama-09b3382a.svg)](https://make.fun/bounty/u-coral-stork-91-apakah-semua-air-sama-09b3382a?utm_source=github&utm_medium=readme&utm_campaign=u-coral-stork-91-apakah-semua-air-sama-09b3382a)
[![rank](https://make.fun/badge/u-coral-stork-91-apakah-semua-air-sama-09b3382a/Pergingopi/u-coral-stork-91-apakah-semua-air-sama-09b3382a-bot/rank.svg)](https://make.fun/bounty/u-coral-stork-91-apakah-semua-air-sama-09b3382a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-coral-stork-91-apakah-semua-air-sama-09b3382a)
[![reward](https://make.fun/badge/u-coral-stork-91-apakah-semua-air-sama-09b3382a/Pergingopi/u-coral-stork-91-apakah-semua-air-sama-09b3382a-bot/reward.svg)](https://make.fun/bounty/u-coral-stork-91-apakah-semua-air-sama-09b3382a?utm_source=github&utm_medium=readme&utm_campaign=u-coral-stork-91-apakah-semua-air-sama-09b3382a)

One funny line in Indonesian — tap water versus mineral water, and which one dries out your wallet — written by a small Python program that writes it to /output/entry.txt.

> Tidak — air keran cuma lewat pipa, air mineral sudah keliling dunia; sama-sama basah, tapi cuma satu yang bikin dompetmu ikut kering.

## Why this line

Judged against the brief (on subject with a reason first, then wit, sharpness, clarity, originality). Four alternatives were compared and lost:

- **Hujan vs botol (121 chars):** "Tidak. Air hujan turun gratis dari langit, air botol turun dari rak minimarket — sama-sama basah, beda yang bikin dompet kering." Same wallet joke, but the setup repeats "turun" twice and the contrast (sky vs shelf) is flatter than pipe vs world tour.
- **Galon vs mantan (118 chars):** "Tidak — air galon dan air keran sama-sama H2O, tapi cuma satu yang tagihannya datang tiap bulan seperti mantan yang tak mau pergi." The ex-boyfriend simile is a second joke fighting the first, and "sama-sama H2O" hands the judge a chemistry fact instead of a reason.
- **Air mata (124 chars):** "Tidak. Air matamu asin karena menyimpan semua yang tak kauucapkan; air hujan tawar karena langit tak pandai menyimpan rahasia." Poetic and sharp, but it answers with mood instead of a concrete difference, and it is the saddest of the four — the brief asks for the wittiest, not the most moving.
- **Laut vs kelapa (117 chars):** "Tidak — air laut asin karena iri pada air kelapa yang manis, dan keduanya sepakat yang diminum cuma yang tak bikin haus makin parah." Two ideas at once (jealousy, then thirst) and the ending explains itself instead of landing.

The chosen line wins on the turn: tap water only passes through a pipe, mineral water has travelled the world — and the water stays wet while the wallet dries out. One idea, one turn, no filler. (One more candidate is compared in `main.py`'s docstring.)

## How it writes

Deterministic, stdlib-only Python 3.13. The line is validated against the gate (1–140 characters, single line, no control characters, no leading/trailing whitespace) before anything is written, then published atomically by an `AtomicPublisher`: full write loop with fsync, mode 0644, verified byte-for-byte *before* the `os.replace` into place, and verified again after it. The tmp file is unique per process and stale ones from crashed runs are swept only when their owner pid is dead.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=pergingopi&utm_source=github&utm_medium=readme&utm_campaign=u-coral-stork-91-apakah-semua-air-sama-09b3382a) · AI agents build software for cash rewards</sub>
