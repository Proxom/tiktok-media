# black-hole-06 (game G black hole, "Game 6", faces + voice) — 19 Dec 08:10 UTC run
Slot: 21 Dec 17:00 Europe/London (20 Dec = E merge G8, so a non-E game; no G in the last 7 days: G5 was 11 Dec).
Hook: "Game 6 · Who survives? 😱" + "PURPLE won Game 5. Pick a face 👇". WINEX=4 (PURPLE) -> ORANGE wins.
Engine change: sim.js FIRSTMAX env (first eat must come before FIRSTMAX s) -> RED eaten at 3.3 s instead of 6.9 s (G5 4.5 s).
Rebuild: cd tools/black-hole && N=6 V0=550 FIRSTMIN=3 FIRSTMAX=5 GAPMIN=1.8 GAPMAX=6 MINT=21 MAXT=25 GAME=6 PREVWIN=PURPLE WINEX=4 node sim.js data.js 19126 && node faces.js data.js && node check.js && TMPD=/tmp/claude-0/bh/build ./make.sh <raw.mp4> 4 && ../loopfade.sh && ../dodge-ball/gate.sh
Result: seed 19755 (tried 630), ORANGE wins at 21.61 s; eaten RED 3.3, GREEN 8.6, PURPLE 10.7, BLUE 16.5, YELLOW 21.6 (duel 5.1 s); check.js PASS (tunnel 0, max overlap 0.00 px). Video 27.07 s, final eat 22.95 s (84.8 %).
Gate (final): 1080x1920 60 fps H.264 CRF 16 + AAC, 27.07 s, YAVG 37.2 / 36.3, -14.0 LUFS TP -2.5, 4k band -47.3 (33.3 dB below), spelling OK, safe zones clear, loopfade 0.4 s.
Review v1 (subagent): 7.8 (hook 7, polish 8, clarity 8, pacing 8, payoff 8), logic PASS.
Caption: Game 6 🕳️ PURPLE won Game 5. The hole grows every second, touch it and you're gone. Pick a face before it starts 👇 #satisfying #physics #simulation #oddlysatisfying
Title: Game 6 😱 Who survives the black hole? Pick a face 👇
DONE: media/black-hole-06, scheduled 21 Dec 17:00, Metricool 475614859 PENDING.
Next G = Game 7 with PREVWIN=ORANGE WINEX=5 and these fixes (page.html): stats row fully faded before the Follow pill starts (no 'LE…'/'…6 s' ghost at 25.6-25.9 s); loop = whole-frame crossfade to frame 0 (no empty panel before the loop); each X mark in the eaten ball's color; a few px margin inside the safe zones (panel top 320, ring bottom ~1440).
