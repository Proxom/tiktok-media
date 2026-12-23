# marble-elim-05 (game C obstacle/elimination race, "Game 5") — 23 Dec 08:10 UTC run (zealous-clarke-cp0t4a)
Why C: QUEUE 2 (23 Dec F R8, 24 Dec E G10 pending) -> 25 Dec 17:00 empty. 24 Dec is E, so a NON-E game; C last on 17 Dec (Game 4, GREEN won).
Rule sheet: 6 marbles drop through a trapdoor, peg board with 2 spinning paddles, bottom ramp, GATE, glass lift back to the top.
  A marble passes gate k on its k-th lap. The moment every marble still racing except one has passed gate k, that one is OUT. After gate 5 the last one left wins.
Build: cd tools/marble-elim && LSP=1200 RAD=20 GAME=5 LASTWIN=3 WINEX=3 CHAMPSLOW=.5 FOLLOWTEXT='Follow → a new one every day' TAIL=3.6 SLOW=.25 S0=1.0 S1=.5 MINT=20 MAXT=25 GAPMAX=240 node sim.js data.js 5701
  && node faces.js data.js && node check.js data.js && TMPD=<scratch>/build ./make.sh raw.mp4 4 && ../loopfade.sh raw.mp4 out.mp4 && ../ball-battle/gate.sh out.mp4 gate/
Result: seed 5701; out order GREEN (last champ, gate 1 at 4.58 s), PURPLE, RED, BLUE, YELLOW; ORANGE wins at 27.57 s video (84 %), 32.75 s.
  YELLOW was first through gate 1 and lost the final duel by 47 px. check.js PASS (tunnel 0, maxPen line 0.06, peg 0.00, maxStep/r 0.096, 600 Hz). Voices 9.
Engine changes (page.html/sim.js): champ-out beat "Last game's champ GREEN is OUT 👑❌" + crown on its OUT tag (CHAMPSLOW opt-in slow window, here not active
  because the out came in the normal-speed phase... window applied in tmap only when CHAMPSLOW set: .5 x for 0.85 s), rule line only after the 1st out (later outs: live
  "Gate k · x of y through"), follow dim .82 + wider pill (text 40 px), shorter end story line ("<C> led at gate 1… and lost 😱", >= 34 px),
  OUT tags clamped to x 190-720 and y <= 1330 (left safe zone + GATE label), winner crown small on the chip corner.
Caption: Game 5 🏁 GREEN won Game 4. Last one through the gate is OUT 👀 Pick a color before the trapdoor opens 👇 Follow for Game 6 #satisfying #physics #simulation #oddlysatisfying
Title: Game 5 🏁 GREEN won Game 4. Pick a color! Who makes it to the end? 👇
Slot: 25 Dec 17:00 Europe/London. Next C: Game 6 with LASTWIN=1 (ORANGE) WINEX=1.
Gate: 1080x1920 60 fps H.264 CRF 16 + AAC; -13.9 LUFS, TP -2.9 dBTP; 4k+ -47.9 LUFS (34 dB under); YAVG 37/36; spelling OK (pyspellchecker); safe zones OK. Final: media/marble-elim-05.
Review v1 (one subagent): 7.8 (hook 8, polish 7, clarity 8, pacing 8, payoff 8), LOGIC PASS. Its label defects (PURPLE OUT tag in the left safe zone, YELLOW OUT over GATE,
  crown touching the subline) fixed in the engine and re-rendered (logic unchanged, same data.js).
Top fixes for C Game 6:
  1. Follow-pill dim: fade it in and follow the board outline (or full frame) instead of a hard box.
  2. Pacing (from G4, still open): speed up lift/paddles when 2-3 marbles are left; live gap meter in the final duel.
  3. Board scale-up (still open from Game 3).
