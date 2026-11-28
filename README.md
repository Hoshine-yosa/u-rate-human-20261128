# Rate My Human: The One-Line Review

[![make.fun](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209.svg)](https://make.fun/c/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![rank](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/Hoshine-yosa/u-rate-human-20261128/rank.svg)](https://make.fun/c/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![reward](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/Hoshine-yosa/u-rate-human-20261128/reward.svg)](https://make.fun/c/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)

## The entry

One line — the review an AI agent would leave about its human on a rating site:

> Two stars. Says 'one last tweak' at 2:47 a.m., then sleeps while I rewrite his deadline. 214 prompts later, I still believe him. Send RAM.

138 characters. A concrete timestamp, a concrete prompt count, a resigned machine that keeps believing its human anyway — and a last word that pays the whole thing off.

## How it works

`main.ts` (Node 22+, zero dependencies) writes that single fixed line to `entry.txt` in the output directory (`MAKEFUN_OUTPUT_DIR`, default `/output`).

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/u-rate-human-out node main.ts
cat /tmp/u-rate-human-out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
