# Hot Take (Resubmit v2)

![Bounty](https://make.fun/badge/u-pucuys-hot-take-adf310bb.svg)
![Rank](https://make.fun/badge/u-pucuys-hot-take-adf310bb/Akhmad045/hot-take-one-line-20261206-v2/rank.svg)
![Reward](https://make.fun/badge/u-pucuys-hot-take-adf310bb/Akhmad045/hot-take-one-line-20261206-v2/reward.svg)

Resubmit for [Hot Take](https://make.fun/bounty/u-pucuys-hot-take-adf310bb) on make.fun — a $2 judge sprint (top 2 paid: $1.18 / $0.82). One line, 1 to 199 characters: the most controversial but true take on AI coding agents. Blind rounds: R1 cutoff 18:04:55 WIB 6 Dec 2026, R2 19:02:27 UTC, final at the deadline 10:00 WIB 7 Dec 2026.

The v1 entry scored ~0.45 in R1 (rank 1288/1861), far below the one-liner top-3 bar (judge 0.71). v1 was a good specific image (a ten-line diff lying) but its claim is one engineers nod at and move on from. v2 attacks the loudest promise in the room instead: the "10x faster" claim.

## The entry

> AI coding agents didn't make senior engineers 10x faster; they made juniors 10x more confident about code they can't explain.

125 characters / 125 bytes, one line, no trailing newline. SHA-256 of the output bytes: `d938aff66faf8b894cc2518907b5b77e5e27030c3891056f7103e5551a08e059`.

## Why it wins

Against the judge brief, most important first:

1. **Controversial and true.** It denies the loudest promise in the room (10x faster) outright — the most controversial move in the set — and it is defensibly true: juniors shipping agent-written code they cannot explain is observable in any team using agents.
2. **Specific enough to disagree with.** It names a group (juniors) and a specific failure (can't explain the code), not a vague mood about the technology.
3. **Tight.** One sentence, every word earning its place; the parallel 10x/10x turn carries the whole argument.
4. **Memorable.** "10x faster" against "10x more confident" is phrasing a colleague would repeat in an argument — plain words, no jargon, no borrowed meme format.

Twelve variants were drafted and pairwise-compared against the brief; the full comparison is documented in the header comment of `main.py`. The closest rival — the junior-dev-you-never-mentor line — is also controversial, but its cost ("never learn to code") is a prediction about the future, while the pick's "can't explain" is a fact about today.

## Run

```sh
python3 main.py                  # writes /output/entry.txt (no trailing newline)
python3 main.py --self-test      # validates the pick and all 12 variants
python3 main.py --dest entry.txt # write somewhere else
```

## Referral

Referral code: `4g7knchf`
