# best-card-game-dec18

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Ainzold88/best-card-game-dec18/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Ainzold88/best-card-game-dec18/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**AETHERFALL — Duel of the Five Sigils.** An original turn-based card duel against Seraphine, Warden of Embers. Summon creatures of Ember, Tide, Grove, Storm and Void, bend the sigil wheel for +2 damage (Ember burns Grove, Grove drinks Storm, Storm splits Tide, Tide quenches Ember, Void strikes all), cast spells, grow your energy each round, and bring her 32 life to zero before she does the same to you. Guard creatures must be answered first, Rush creatures strike at once, and the Warden plans her plays, trades and lethal like a real opponent.

## Play it

Open `game/index.html` in a desktop browser — static files, no build step, no network. Or serve it:

```sh
python3 -m http.server --directory game 8080
# then open http://localhost:8080
```

Controls: click a glowing hand card to play it (or keys 1–7), click a ready creature then Seraphine or an enemy creature to attack, Space / END TURN ends your turn, Tab cycles ready creatures, A strikes the Warden, Esc cancels, M mutes the synthesized WebAudio sound, R restarts.

## Hand it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with the vendored make.fun library in `vendor/`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=0wy36rh6&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
