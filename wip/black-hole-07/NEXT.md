# black-hole-07 (game G black hole, "Game 7", faces + voice) — 27 Dec 08:10 UTC run, for 29 Dec 17:00 Europe/London
Why: QUEUE 2 (27 Dec F R9, 28 Dec E G12 PENDING); 29 Dec 17:00 empty. 28 Dec is E, so a non-E game; 27 Dec is F, so not F. G = best non-E/F game (G6 353, 1.04x); no G since 21 Dec.
Hook: "Game 7 · Who survives? 😱" + "ORANGE won Game 6. Pick a face 👇". WINEX=5,4 (ORANGE won G6, PURPLE won G5) -> RED wins.
Engine changes (tools/black-hole, all opt-in via env; older games rebuild unchanged) = the G6 reviewer fixes:
- LOOPX=1: no early text fade; loopfade.sh cross-fades the whole frame into frame 0 (no empty panel before the loop).
- STATFADE=1: the LEFT / HOLE / clock row and the dots fade out 0.3-0.05 s before the follow pill starts (no ghost text under the pill).
- XCOL=1: each X mark in the panel is drawn in the eaten ball's color.
- PANELY=334: panel top 14 px inside the 320 px safe line; CY=1022 R=395 puts the ring bottom at 1426 (14 px above the 1440 line).
- CHAMP=1: the final-2 line names last game's champ when it is still in: "FINAL 2 ⚔️ Champ ORANGE vs RED".
- FOLLOWTEXT env -> D.followText ("Follow → Game 8 is next").
Rule sheet:
1) 6 colored balls fly inside a neon ring around a black hole; the hole pulls them in.
2) The hole grows every second (HOLE ×N = radius / start radius).
3) Balls bounce off the ring and each other; a ball that touches the hole is eaten; LEFT = 6 - eaten.
4) Last ball outside the hole wins; the hole stops growing then.
Rebuild: cd tools/black-hole && TAIL=3.9 N=6 V0=550 CY=1022 R=395 FIRSTMIN=3 FIRSTMAX=5.5 GAPMIN=1.8 GAPMAX=6.5 MINT=21 MAXT=25 GAME=7 PREVWIN=ORANGE WINEX=5,4 LOOPX=1 STATFADE=1 XCOL=1 PANELY=334 CHAMP=1 FOLLOWTEXT='Follow → Game 8 is next' node sim.js data.js 41511 && node faces.js data.js && node check.js data.js && TMPD=<tmp>/build ./make.sh <raw.mp4> 4 && ../loopfade.sh <raw.mp4> <out.mp4> 0.4 && ../dodge-ball/gate.sh <out.mp4> <dir>
Seed: 27001-31000 found nothing with GAPMAX 6 / FIRSTMAX 5 at R=395 (excluding PURPLE too); 41001+ with GAPMAX 6.5 / FIRSTMAX 5.5 -> 41511 (511 tried). Eaten YELLOW 3.1, GREEN 8.0, PURPLE 13.6, BLUE 19.5, champ ORANGE 24.2 -> RED wins (duel 4.6 s). check.js PASS (tunnel 0, max overlap 0.00 px, maxStep/r 0.048, eat overlap 0.69 px). Voices 8.
Gate: 1080x1920 h264 60 fps CRF 16 + AAC, 30.13 s, final eat at video 25.50 s (84.6 %); -14.0 LUFS, TP -2.6 dBTP; 4 kHz band -47.6 LUFS (33.6 dB under); YAVG 37.1 / 36.5; loop first/last mean diff 1.65; pyspellchecker clean; safe zones clear.
Caption: Game 7 🕳️ ORANGE won Game 6. The hole grows every second, touch it and you're gone. Pick a face before it starts 👇 Follow for Game 8 #satisfying #physics #simulation #oddlysatisfying
Title: Game 7 😱 Can the champ survive the black hole? Pick a face 👇
Review v1 (subagent): 7.4 (hook 7, polish 8, clarity 8, pacing 7, payoff 7), LOGIC PASS -> scheduled as is.
Next G = Game 8 with PREVWIN=RED WINEX=0 and these fixes:
(1) bigger win: scale the winner + crown about 1.8x (or a push-in) on the end screen; keep the crown inside the ring (at 28.6 s it overlapped the ring stroke).
(2) shorter end: follow pill about 1 s earlier or TAIL 3.0-3.4 (end hold now ~4.6 s; keep the payoff at 80-85 %).
(3) panel right edge 20 px inside x=930 (now exactly on it); soften the whole-frame grey flash on the final eat (25.5 s); bigger hole/balls on frame 0 for the hook (RH0 up or RB 30).
