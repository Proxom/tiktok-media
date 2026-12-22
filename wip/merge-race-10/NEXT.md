# merge-race-10 (family E "merge game", Game 10) — 22 Dec 08:10 UTC run, for 24 Dec 17:00 Europe/London
Why: QUEUE 2 (22 Dec E G9, 23 Dec F R8 PENDING); 24 Dec 17:00 empty. Merge override (20 Nov): never two non-E in a row (23 Dec is F) -> E.
Engine changes (tools/merge-arena/race, all opt-in via env, older games rebuild unchanged) = the G9 reviewer fixes:
- FF64=<x> (sim.js): playback speed x while exactly ONE 64 waits in the jar (the G9 lull), never inside the slow-motion window (ts < S0-0.6).
- CALLOUT=2 (page.html): while one 64 waits, the subline alternates every 1.6 s "<C> has 64 · next 64 steals it!" / "<rivals> has/have 32 👀"; dashed gold rings pulse around every 32 in the jar and the rivals' panel boxes pulse.
- CONF=1 (page.html): confetti drawn BEHIND the king and starting at its rim (G9: confetti covered the winner's eyes).
- PILL=2 (page.html): follow pill solid gold with dark text, fully opaque until DUR-0.3 s, then fades with the loop seam.
- MEL=joy ("Joy to the World", traditional, public domain; rotation deck -> joy -> wish -> deck).
Rule sheet:
1) 4 colors drop in turn (shuffled bag, equal drops) from a sliding dropper; each drop is a 2 or a 4.
2) two touching balls with the same number merge into the next number; the new ball takes the color of the NEWER parent.
3) the first 64 + 64 = 👑 wins; drops and merges stop then. The clock shows video seconds.
4) eyes: scared/angry/^ ^ by situation; winner happy, others sad.
Rebuild: cd tools/merge-arena/race && GAME=10 WINEX=2 CLOCK=1 PRE=2.2 S0=1.7 FF=1.8 FF0=5 FF1=20 FF64=2.4 TAIL=3.4 FOLLOWTEXT='Follow → Game 11 is next' R0=41 RF=1.24 PASSES=6 TOP=6 I0=.26 I1=.20 NS=1 MINT=22 MAXT=28 LEADMIN=3 CLOSE=1 IDLE=2 ZOOM=0.035 ZS=1.7 ZY=1060 SUB=44 CALLOUT=2 PILLFIX=1 KFIX=1 STAKES=2 NUMBIG=1 KHAPPY=2 PILLY=800 PILL=2 CONF=1 node sim.js data.js 10390 && node faces.js data.js && node check.js data.js && MEL=joy TMPD=<tmp> ./make.sh <out.mp4> 4
Seed choice: scanned 10001-10440 (WINEX=2: YELLOW won G9); passing seeds 10281 (BLUE, one-64 lull 8.8 s) and 10390 (GREEN, lull 6.7 s) -> 10390. BLUE makes the first 64 (video 9.13 s), GREEN 32s keep merging, GREEN makes its own 64 at 15.87 s and merges it with BLUE's 64: GREEN steals the 👑 at 16.60 s / 20.72 s = 80.1 %. Two-64 idle 0.25 s.
Result: 112 drops (28/28/28/28), 88 merges, 69 takeovers, 3 lead changes. check.js PASS: maxOverlap 1.38 px, maxStep/r 0.057, tunnel 0, 600 Hz, passes 6. Voices 12 (5 oof, 5 eep, giggle, ooo).
Gate: 1080x1920 h264 60 fps, AAC 48 kHz, 20.72 s; -13.8 LUFS, TP -7.5 dBTP; 4 kHz band -50.0 LUFS (36.2 dB under); qc_scan: no spikes/silence/black (step 996 = king flash, by design); pyspellchecker clean; safe zones clear (panel right edge x≈930, jar floor 1430).
Caption: Game 10 ⏱ YELLOW won Game 9. Same numbers merge, the newest color takes it. Pick a face, then guess the second the 👑 appears 👇 Follow for Game 11 #satisfying #physics #simulation #oddlysatisfying
Title: Game 10 ⏱ Pick a face! Who steals the 👑? Guess the second 👇
Review v1: 7.0 (hook 6, polish 8, clarity 7, pacing 6, payoff 8), LOGIC PASS (panel = jar in every checked frame; 'stolen from BLUE' correct) -> scheduled 24 Dec 17:00, Metricool 479994650 PENDING.
Reviewer fixes for E Game 11: (1) a stakes beat in the first 2-3 s (seed filter: an early 16/32 race or a takeover before 3 s video); the 11-15.5 s stretch still changes little on the panel -> FF64 2.8 or a near-miss call-out; (2) auto-fit long sublines (shrink, or drop the clock part) and keep 24 px from the panel border; never a blank subline between the two win captions (~18.2 s); (3) clip the dashed 32 rings to the jar walls; follow pill over empty space or with a dim backdrop (it covers a small ball at 20.3 s). Minor: panel right edge 5 px from the right safe zone.
