# Starlantern Duel — Lantern Market Card Duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/conquerli80/starlantern-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/conquerli80/starlantern-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

A lantern-market card duel under a festival sky. The House Lantern reveals a
celestial card — answer from your fanned hand of five before the candle timer
burns down. Every card face is drawn in code as layered SVG (no image files,
no network), and every sound is synthesized with WebAudio.

**The trump cycle:** Sun ☀ > Moon ☾ > Star ★ > Comet ☄ > Sun. Same suit,
higher rank (I–X) wins; trump suit wins at any rank; the same rank in any
suit is a **Mirror Pair** worth triple — and it raises a **🛡 Lantern Shield**
that absorbs your next lost duel instead of a lantern (or pays +250 if
already raised); from level 2 the **Eclipse** wild card beats everything.
Wins chain into a **combo multiplier up to ×8** with particle bursts and
floating scores; lose a duel — or let the candle die — and one of your three
lanterns goes dark. At seven wins the **⚔ Gatekeeper** takes the table with
**two House cards**: beat them one after the other on an extended candle
(+3s back after the first) for a big bonus to clear the level, relight a
lantern, and shift the sky: dusk indigo, midnight, aurora, festival dawn,
ember night, jade river festival, violet tempest — each with a faster candle
and a bolder House, then the seven skies cycle faster still.

Redraw your whole hand once per duel for −2 seconds. Mouse or keys 1–5,
←/→ + Enter, D redraw, P pause, M mute, H help, R restart. Holo sheen and
3D tilt on hover, swaying lantern strings, drifting embers, pentatonic win
chimes that climb with your combo, a low drum sting when the Gatekeeper
arrives, and a glassy shimmer when your shield takes the hit.

## Run it

```sh
node serve.ts        # or any static server over game/
# then open http://localhost:8080
```

Hand-in check: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

Screenshot staging: `game/index.html?demo=1` … `?demo=4`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
