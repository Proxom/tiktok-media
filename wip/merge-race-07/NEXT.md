# merge-race-07 (family E "merge game", Game 7) — 16 Dec 08:11 UTC run, for 18 Dec 17:00 Europe/London
Why: QUEUE 2 (16 Dec E G6, 17 Dec C G4 PENDING); 18 Dec 17:00 empty. Merge override (20 Nov): every 2nd new video is E (last new: C G4).
Engine changes (tools/merge-arena/race, all opt-in via env, older games rebuild unchanged):
- SUB=44: the hook subline is split into two big lines ("Same numbers merge!" 0-2.1 s, "The newest color takes it!" 2.1-4.2 s) instead of one 34 px line squeezed to fit (reviewer fix 1).
- PRE=1.7: first merge at video 0.15 s (reviewer fix 2).
- CALLOUT=1: while exactly one color holds a 64, the subline says "<COLOR> has 64 · ONE more 64 = 👑 · ⏱ x s" (reviewer fix 3: the long middle).
- PILLFIX=1: follow pill text 50 -> 56 px, jar dim 62 % -> 45 %, pill fully gone before the loop cross-fade (reviewer fixes 4-5).
- audio.py: MEL=joy "Joy to the World" (Watts 1719 / Mason 1839, public domain), first three lines in F, own arrangement, F4 max; flats/sharps in note names.
Rule sheet:
1) 4 colors drop in turn (shuffled bag, equal drops) from a sliding dropper; each drop is a 2 or a 4.
2) two touching balls with the same number merge into the next number; the new ball takes the color of the NEWER parent.
3) the first color to make 64 + 64 = 👑 wins; drops and merges stop then. The clock shows video seconds.
4) eyes: scared/angry/^ ^ by situation; winner happy, others sad.
Rebuild: cd tools/merge-arena/race && GAME=7 WINEX=1 CLOCK=1 PRE=1.7 S0=1.7 FF=1.5 FF0=5 FF1=20 TAIL=3.8 FOLLOWTEXT='Follow → Game 8 is next' R0=38 RF=1.24 PASSES=6 TOP=6 I0=.26 I1=.20 NS=1 MINT=22 MAXT=28 LEADMIN=3 CLOSE=1 ZOOM=0.035 ZS=1.7 ZY=1080 SUB=44 CALLOUT=1 PILLFIX=1 node sim.js data.js 7090 && node faces.js data.js && node check.js data.js && MEL=joy TMPD=<tmp> ./make.sh <out.mp4> 4
Seed choice: scanned 7001-7110 (WINEX=1: BLUE won G6); 7036 had two 64s idle for 8 s -> rejected; 7090 = BLUE 64 at 9.4 s holds alone (call-out), YELLOW 64 at 17.2 s, YELLOW steals the 👑 from BLUE at 19.75 s / 24.27 s (81.4 %).
Result: 108 drops (27 each), 87 merges, 69 takeovers, 3 lead changes. check.js PASS: maxOverlap 0.55 px, maxStep/r 0.062, tunnel 0, 600 Hz, passes 6. Voices 14 (5 oof, 7 eep, giggle, ooo).
Gate: 1080x1920 h264 60 fps yuv420p, AAC 48 kHz, 24.27 s; -13.9 LUFS, TP -7.4 dBTP; 4 kHz band -50.3 LUFS (36 dB under); qc_scan: no spikes/silence/black (step 1185 = king flash, by design); pyspellchecker clean; safe zones clear (panel 322-622, x 70-930).
Caption: Game 7 ⏱ BLUE won Game 6. Same numbers merge, the newest color takes it. Pick a face, then guess the second the 👑 appears 👇 Follow for Game 8 #satisfying #physics #simulation #oddlysatisfying
Title: Game 7 ⏱ Pick a face! Who takes the 👑? Guess the second 👇
Review v1: 7.4 (hook 6, polish 8, clarity 7, pacing 8, payoff 8), LOGIC PASS -> scheduled 18 Dec 17:00, Metricool 470757853 PENDING (media/merge-race-07/merge-race-07.mp4).
Reviewer ideas for E Game 8: (1) stronger first second: clock from 0.0 s (CLK only after 4.2 s now), stakes line "First 64 + 64 wins 👑", a few more balls in the jar at frame 0 (PRE 2.2?); (2) the win banner + panel 👑 flip one frame early (king event frame, both 64s still drawn apart) -> show them from the frame the merged king is drawn; king face happy at once (faces.js: the giggle/happy ramp starts late, ~2 s); (3) numbers on 2/4 balls ~20 px -> bigger label factor for tiers 0-1, drop 'X X' eyes on small hits or add them to the rule sheet. Zoom shake puts the jar floor at y≈1442 for a moment (floor line only, no text) -> ZY 1060 or ZOOM 0.03.
