# marble-elim-04 (game C obstacle/elimination race, "Game 4") — 15 Dec 08:11 UTC run (zealous-clarke-qs7ejo)
Why C: QUEUE 2 (15 Dec A MB3, 16 Dec E G6 pending) -> 17 Dec 17:00 empty. 16 Dec is E, so a NON-E game; C last on 3 Dec (Game 3, BLUE won).
Rule sheet: 6 marbles drop through a trapdoor, peg board with 2 spinning paddles, bottom ramp, GATE, glass lift back to the top.
  A marble passes gate k on its k-th lap. The moment every marble still racing except one has passed gate k, that one is OUT. After gate 5 the last one left wins.
Build: cd tools/marble-elim && LSP=1200 RAD=20 GAME=4 LASTWIN=4 WINEX=4 FOLLOWTEXT='Follow → a new one every day' TAIL=3.6 SLOW=.25 S0=1.0 S1=.5 MINT=20 MAXT=25 GAPMAX=240 node sim.js data.js 4000
  && node faces.js data.js && node check.js data.js && TMPD=<scratch>/build ./make.sh raw.mp4 4 && ../loopfade.sh raw.mp4 out.mp4 && ../ball-battle/gate.sh out.mp4 gate/
Result: seed 4011; out order YELLOW, BLUE (last champ), ORANGE, RED, PURPLE; GREEN wins; PURPLE was first through gate 1 and lost the final duel (gap 181 px).
  endT 23.02 s sim, win at 25.70 s video (83 %), 30.87 s. check.js PASS (tunnel 0, maxPen line 0.06, peg 0.00, maxStep/r 0.094, 600 Hz). Voices 10.
Caption: Game 4 🏁 BLUE won Game 3. Last one through the gate is OUT 👀 Pick a color before the trapdoor opens 👇 Follow for Game 5 #satisfying #physics #simulation #oddlysatisfying
Title: Game 4 🏁 BLUE won Game 3. Pick a color! Who makes it to the end? 👇
Slot: 17 Dec 17:00 Europe/London. Next C: Game 5 with LASTWIN=3 (GREEN) WINEX=3.
Gate: 1080x1920 60 fps H.264 CRF 16 + AAC; -13.9 LUFS, TP -3.6 dBTP; 4k+ -48.9 LUFS (35 dB under); YAVG 37/36; spelling OK (pyspellchecker); safe zones OK. Final: media/marble-elim-04.
Review v1 (one subagent): 7.0 (hook 7, polish 7, clarity 8, pacing 6, payoff 7), LOGIC PASS -> scheduled 17 Dec 17:00, Metricool 469042168 PENDING.
Top 3 for C Game 5 (engine, tools/marble-elim/page.html + sim.js):
  1. Own beat when last game's champ goes OUT: "Last game's champ is OUT 👑❌" + short slow-mo at the gate.
  2. Pacing: speed up lift/paddles when 2-3 marbles are left; gap meter in the final duel ("PURPLE +0.3 s"); "Last one through the GATE" line repeats 10.5-13.5 s -> show a live line instead.
  3. Clean ending: hide/stop the winner under the follow pill (two GREENs during the cross-fade), subtitle + follow text >= 34 px, confetti and crown inside panel/board, OUT label above the ramp.
  Still open from Game 3: board scale-up.
