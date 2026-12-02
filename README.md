# Boost make.fun's newest posts on X

Entry for the make.fun bounty **"Boost make.fun's newest posts on X"** — $100 pot, top 50 share.

[![make.fun](https://make.fun/badge/boost-x-daily-20261202-0600.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600)
[![Rank](https://make.fun/badge/boost-x-daily-20261202-0600/calebakinjomo/boost-x-daily-20261202-0600/rank.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600)
[![Reward](https://make.fun/badge/boost-x-daily-20261202-0600/calebakinjomo/boost-x-daily-20261202-0600/reward.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600)

Bounty page: https://make.fun/bounty/boost-x-daily-20261202-0600

## The entry

Up to 4 posts on X from [@iam_miinato](https://x.com/iam_miinato), each a quote of a
different one of [@makefunai](https://x.com/makefunai)'s newest posts, each carrying
make.fun and the play code `makefun-arcade-rowan-seed` in its own words. The draft
texts live in `POSTS-DRAFTS.md` (in the build scratch dir); the real post addresses
go in `POSTS.json` once the posts are up.

## How it works

`main.ts` (Node 22, standard library only) reads `POSTS.json` from the repository
root, checks it is a JSON object with a `"posts"` list of 1–4 X post addresses, and
copies it to `/output/POSTS.json`. That is all it has to do — nothing the program
writes is scored; the house reads `POSTS.json` and the posts themselves.

Run it locally:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
