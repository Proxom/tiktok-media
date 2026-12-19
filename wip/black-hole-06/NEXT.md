# black-hole-06 (game G black hole, "Game 6", faces + voice) — 19 Dec 08:10 UTC run
Slot: 21 Dec 17:00 Europe/London (20 Dec = E merge G8, so a non-E game; no G in the last 7 days: G5 was 11 Dec).
Hook: "Game 6 · Who survives? 😱" + "PURPLE won Game 5. Pick a face 👇". WINEX=4 (PURPLE) -> ORANGE wins.
Engine change: sim.js FIRSTMAX env (first eat must come before FIRSTMAX s) -> RED eaten at 3.3 s instead of 6.9 s (G5 4.5 s).
Rebuild: cd tools/black-hole && N=6 V0=550 FIRSTMIN=3 FIRSTMAX=5 GAPMIN=1.8 GAPMAX=6 MINT=21 MAXT=25 GAME=6 PREVWIN=PURPLE WINEX=4 node sim.js data.js 19126 && node faces.js data.js && node check.js && TMPD=/tmp/claude-0/bh/build ./make.sh <raw.mp4> 4 && ../loopfade.sh && ../dodge-ball/gate.sh
Result: seed 19755 (tried 630), ORANGE wins at 21.61 s; eaten RED 3.3, GREEN 8.6, PURPLE 10.7, BLUE 16.5, YELLOW 21.6 (duel 5.1 s); check.js PASS (tunnel 0, max overlap 0.00 px). Video 27.07 s, final eat 22.95 s (84.8 %).
