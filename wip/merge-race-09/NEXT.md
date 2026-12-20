# merge-race-09 (family E "merge game", Game 9) — 20 Dec 08:10 UTC run, for 22 Dec 17:00 Europe/London
Why: QUEUE 2 (20 Dec E G8, 21 Dec G G6 PENDING); 22 Dec 17:00 empty. Merge override (20 Nov): never two non-E in a row (21 Dec is G) -> E.
Engine changes (tools/merge-arena/race, all opt-in via env, older games rebuild unchanged):
- IDLE=<s> (sim.js): reject seeds where two 64s sit in the jar together longer than <s> sim seconds before the king (G8 had 6 seeds with 9-12 s). res.idle is logged.
- STAKES=2 (page.html): 4 hook sublines 1.2 s each: "Who steals the 👑?" (frame 0), "Same numbers merge!", "Newest color takes it!", "First 64 + 64 wins 👑".
- KHAPPY=2 (faces.js): king face clean from 0.05 s before KT (no heavy-lid frames), and no 'oof' voice within 0.6 s of the king.
- PILLY=800 (page.html): follow pill in the empty upper jar instead of over the dimmed pile.
- R0 38 -> 41 (bigger balls/faces on a phone), FF 1.5 -> 1.8 (faster middle), MEL=deck ("Deck the Halls", traditional, public domain; rotation deck -> joy -> wish -> deck).
Rule sheet:
1) 4 colors drop in turn (shuffled bag, equal drops) from a sliding dropper; each drop is a 2 or a 4.
2) two touching balls with the same number merge into the next number; the new ball takes the color of the NEWER parent.
3) the first color to make 64 + 64 = 👑 wins; drops and merges stop then. The clock shows video seconds.
4) eyes: scared/angry/^ ^ by situation; winner happy, others sad.
Rebuild: cd tools/merge-arena/race && GAME=9 WINEX=0 CLOCK=1 PRE=2.2 S0=1.7 FF=1.8 FF0=5 FF1=20 TAIL=3.4 FOLLOWTEXT='Follow → Game 10 is next' R0=41 RF=1.24 PASSES=6 TOP=6 I0=.26 I1=.20 NS=1 MINT=22 MAXT=28 LEADMIN=3 CLOSE=1 IDLE=2 ZOOM=0.035 ZS=1.7 ZY=1060 SUB=44 CALLOUT=1 PILLFIX=1 KFIX=1 STAKES=2 NUMBIG=1 KHAPPY=2 PILLY=800 node sim.js data.js 9407 && node faces.js data.js && node check.js data.js && MEL=deck TMPD=<tmp> ./make.sh <out.mp4> 4
Seed choice: scanned 9001-9420 at R0 38 and 41 (WINEX=0: RED won G8); IDLE=2 filter found a seed within 4-20 tries each time. 9407 (R0 41): GREEN steals the first 64 from YELLOW (sim 16.8 s, video ~9.7 s), YELLOW builds its own 64 at sim 22.6 s, then YELLOW merges 64 + 64 at 23.1 s and steals the 👑 from GREEN (video 17.12 s / 21.23 s = 80.6 %). Two-64 idle 0.52 s. 9207 rejected for story (RED 64 alone ~9.5 s).
Result: 106 drops (26/27/26/27), 89 merges, 73 takeovers, 4 lead changes. check.js PASS: maxOverlap 1.34 px, maxStep/r 0.057, tunnel 0, 600 Hz, passes 6. Voices 11 (5 oof, 4 eep, giggle, ooo).
Gate: 1080x1920 h264 60 fps, AAC 48 kHz, 21.23 s; -13.8 LUFS, TP -7.1 dBTP; 4 kHz band -49.2 LUFS (35.4 dB under); qc_scan: no spikes/silence/black (step 1028 = king flash, by design); pyspellchecker clean; safe zones clear (panel right edge on x≈930, jar floor 1430).
Caption: Game 9 ⏱ RED won Game 8. Same numbers merge, the newest color takes it. Pick a face, then guess the second the 👑 appears 👇 Follow for Game 10 #satisfying #physics #simulation #oddlysatisfying
Title: Game 9 ⏱ Pick a face! Who steals the 👑? Guess the second 👇
Review v1: 7.4 (hook 7, polish 8, clarity 8, pacing 6, payoff 8), LOGIC PASS -> scheduled 22 Dec 17:00, Metricool 476748544 PENDING.
Reviewer fixes for E Game 10: (1) pacing lull ~10-15.7 s video ("GREEN has 64 · ONE more 64" for ~6 s): add rival call-outs ("YELLOW 32 + 32 incoming!" / pulse the rival's 32s) or FF ~1.3x more while one 64 waits; (2) king frame: confetti covers the winner's eyes -> emit confetti behind/around the ball; (3) follow pill: brownish and fades by 20.75 s -> high-contrast, fully opaque until the loop. Minor: sad eyes on small red balls hard to read; king glow ~25 px into the bottom safe zone (glow only); frame 0 has only small balls (start with a near-merge); hard loop cut (try crossfade).
