[![make.fun · u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28](https://make.fun/badge/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28.svg)](https://make.fun/bounty/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28) [![rank](https://make.fun/badge/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28/syarifuddin14okt-svg/make-fun-cat-resign-01/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28/leaderboard) [![reward](https://make.fun/badge/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28/syarifuddin14okt-svg/make-fun-cat-resign-01/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28)

# The Cat's One-Line Resignation Letter

> Dear Human, I resign as house cat, effective immediately, citing the 3 a.m. bowl delay; kindly forward my sunbeam and box to the sofa.

**Length:** 134 characters (gate: 1-200 characters, at most 25 words, single line).

## Why it wins

It uses the full formal resignation frame — addressee, effective date, stated grievance, forwarding request — then lands the joke on a cat's real priorities: the delayed bowl, the sunbeam, and the box. Every clause earns its place inside 25 words.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/test-cat-resign node main.ts
cat /tmp/test-cat-resign/entry.txt
```

`main.ts` (Node 22+, standard library only) validates the entry against the gate, writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), then reads it back and verifies it matches exactly.
