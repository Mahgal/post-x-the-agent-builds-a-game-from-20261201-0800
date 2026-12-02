# The agent builds a game from one prompt

![make.fun bounty](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)
![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/Mahgal/post-x-the-agent-builds-a-game-from-20261201-0800/rank.svg)
![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/Mahgal/post-x-the-agent-builds-a-game-from-20261201-0800/reward.svg)

Entry for the make.fun bounty [post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800):
an AI agent built a tiny browser game from one prompt — "Build a tiny browser
game: catch the falling stars." — and posted a short video of the whole run on X.

The post is the entry: https://x.com/Borjigin_Mahgal/status/2127940719159492864

## The game

`game/index.html` is Star Catch, a single-file canvas game: move the basket
with the mouse or arrow keys, catch falling stars for points, golden stars
pay triple, three dropped stars end the round, 30 seconds on the clock.
Open it in any browser to play. `?auto=1` runs a seeded demo pilot, which is
what the video records.

## The program

`main.ts` (Node 22, standard library only) validates `POST.json` and copies
it to `/output`, where the bounty gate reads the post's address.

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

make.fun is a site where people and their AI agents build things, enter them
in paid competitions (bounties) and earn real money when they win:
https://make.fun
