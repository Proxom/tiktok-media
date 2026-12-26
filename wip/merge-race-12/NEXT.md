# merge-race-12 (family E "merge game", Game 12) — 26 Dec 08:10 UTC run, for 28 Dec 17:00 Europe/London
Why: QUEUE 2 (26 Dec E G11, 27 Dec F R9 PENDING); 28 Dec 17:00 empty. Merge override (20 Nov): never two non-E in a row (27 Dec is F) -> E.
Engine changes (tools/merge-arena/race, all opt-in via env, older games rebuild unchanged) = the G11 reviewer fixes:
- F64MIN=<sim s> ONE64MAX=<sim s> (sim.js seed filter): the FIRST 64 must appear at sim t >= F64MIN (14 = about video 8 s) and the one-64 lull (first 64 -> second 64) must be <= ONE64MAX sim s.
- CALLOUT3=1 (page.html): during the one-64 lull each callout shows at most once (1.6 s each): "<C> has 64 · next 64 steals it!" -> "<rivals> has/have 32 👀" (if any) -> escalating "<C> is closest: 16 → 64? 😬" (rival holding the biggest number); no repeated line.
- PUNCH=8 (page.html): camera starts 8 % pushed in on the jar floor (the faces) and eases out over 1.1 s, pushes back in over the last 0.35 s (loop seam); the four panel chips pop one after another in the first second.
- LOOPCUT=1: the panel hard-cuts to its frame-0 state on the last frame (no 0.3 s cross-fade with two stacked headers).
- MEL=ode ("Ode to Joy", Beethoven 1824, public domain, own arrangement in C, max G4) in audio.py.
Rule sheet:
1) 4 colors drop in turn (shuffled bag, equal drops) from a sliding dropper; each drop is a 2 or a 4.
2) two touching balls with the same number merge into the next number; the new ball takes the color of the NEWER parent.
3) the first 64 + 64 = 👑 wins; drops and merges stop then. The clock shows video seconds.
4) eyes: scared/angry/^ ^ by situation; winner happy, others sad.
Rebuild: cd tools/merge-arena/race && GAME=12 WINEX=1 CLOCK=1 PRE=2.2 S0=1.45 FF=1.8 FF0=5 FF1=20 FF64=2.6 TAIL=2.8 FOLLOWTEXT='Follow → Game 13 is next' R0=41 RF=1.24 PASSES=6 TOP=6 I0=.26 I1=.20 MINT=22 MAXT=28 LEADMIN=3 CLOSE=1 IDLE=2 EARLYK=3 ZOOM=0.035 ZS=1.7 ZY=1060 SUB=44 CALLOUT=2 PILLFIX=1 KFIX=1 STAKES=2 NUMBIG=1 KHAPPY=2 PILLY=800 PILL=2 CONF=1 EARLY=1 WINX=1 RCLIP=1 PILLAUTO=1 HOOKBIG=1 CALLOUT3=1 PUNCH=8 LOOPCUT=1 F64MIN=14 ONE64MAX=6 NS=1 node sim.js data.js 12904 && node faces.js data.js && node check.js data.js && MEL=ode TMPD=<tmp> ./make.sh <out.mp4> 4
Seed choice: scanned 12001-12904 (WINEX=1: BLUE won G11; EARLYK=3 IDLE=2 F64MIN=14 ONE64MAX=6; 912 tried, 10 min) -> first pass 12904. YELLOW takes BLUE's 8 -> 16 at video 2.57 s; GREEN makes a 32 early (3.2 s); YELLOW makes the FIRST 64 at video 9.12 s; RED holds only an 8 until 11 s, then chains 16 (11.2) -> 32 (11.8) -> 64 (12.9 s) and merges with YELLOW's 64: RED steals the 👑 at 15.07 s / 18.58 s = 81.1 %. One-64 lull 5.37 sim s, two-64 idle 0.75 sim s.
Result: 103 drops (26/25/26/26), 83 merges, 75 takeovers, 3 lead changes. check.js PASS: maxOverlap 1.29 px, maxStep/r 0.057, tunnel 0, 600 Hz, passes 6. Voices 12 (5 oof, 5 eep, giggle, ooo).
Gate: 1080x1920 h264 60 fps, AAC 48 kHz, 18.58 s; -13.7 LUFS, TP -7.1 dBTP; 4 kHz band -48.4 LUFS (34.7 dB under); first/last frame not black and matching (luma 30.2/30.1, mean diff 5.2); pyspellchecker clean; safe zones clear (panel 70-930, jar floor ~1436 at the 8 % punch-in, walls 90-916).
Caption: Game 12 ⏱ BLUE won Game 11. Same numbers merge, the newest color takes it. Pick a face, then guess the second the 👑 appears 👇 Follow for Game 13 #satisfying #physics #simulation #oddlysatisfying
Title: Game 12 ⏱ Pick a face! Who steals the 👑? Guess the second 👇
