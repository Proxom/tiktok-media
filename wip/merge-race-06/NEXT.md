# merge-race-06 (family E "merge game", Game 6) — 14 Dec 08:11 UTC run, for 16 Dec 17:00 Europe/London
Why: QUEUE 2 (14 Dec E G5, 15 Dec A MB3 PENDING); 16 Dec 17:00 empty. Merge override (20 Nov): every 2nd new video is E (last new: A MB3).
Engine changes (tools/merge-arena/race): R0=38 RF=1.24 (bigger 2/4 balls, readable on a phone; overflow rate fine: seed found after 8 tries);
camera push-in ZOOM=0.035 ZS=1.7 ZY=1080 (v1 had 0.06 @1030: dropper slid under the panel -> reviewer fix) (page.html: jar layer scales 1.0 -> 1.06 during the slow-down before the king, held, eased back by er 2.2 s, panel untouched);
audio.py MEL env: 'deck' = "Deck the Halls" first line (traditional Welsh, public domain), own arrangement, G4 max.
Rule sheet:
1) 4 colors drop in turn (shuffled bag, equal drops) from a sliding dropper; each drop is a 2 or a 4.
2) two touching balls with the same number merge into the next number; the new ball takes the color of the NEWER parent.
3) the first color to make 64 + 64 = 👑 wins; drops and merges stop then. The clock shows video seconds.
4) eyes: scared/angry/^ ^ by situation; winner happy, others sad.
Rebuild: cd tools/merge-arena/race && GAME=6 WINEX=0 CLOCK=1 PRE=1.4 S0=1.7 FF=1.5 FF0=5 FF1=20 TAIL=3.8 FOLLOWTEXT='Follow → Game 7 is next' R0=38 RF=1.24 PASSES=6 TOP=6 I0=.26 I1=.20 NS=1 MINT=22 MAXT=28 LEADMIN=3 CLOSE=1 ZOOM=0.035 ZS=1.7 ZY=1080 node sim.js data.js 6007 && node faces.js data.js && node check.js data.js && MEL=deck TMPD=<tmp> ./make.sh <out.mp4> 4
Result: seed 6007 (WINEX=0: RED won G5), BLUE wins, king = 64 BLUE + 64 RED (stolen from RED), 3 lead changes, 102 drops (25/26/26/25), 85 merges, king at sim 22.30 s = video 18.83 s / 23.35 s (80.7 %).
check.js PASS: maxOverlap 0.71 px, maxStep/r 0.062, tunnel 0, 600 Hz, passes 6. Voices 11 (5 oof, 4 eep, giggle, ooo).
Gate: 1080x1920 h264 60 fps yuv420p, AAC 48 kHz, 23.35 s; -13.8 LUFS, TP -7.6 dBTP; 4 kHz band -49.8 LUFS (36 dB under); qc_scan: no spikes/silence/black (step 1130 = king flash, 1284-87 = follow-pill dim, by design); pyspellchecker clean; safe zones clear.
Caption: Game 6 ⏱ RED won Game 5. Same numbers merge, the newest color takes it. Pick a face, then guess the second the 👑 appears 👇 Follow for Game 7 #satisfying #physics #simulation #oddlysatisfying
Title: Game 6 ⏱ Pick a face! Who takes the 👑? Guess the second 👇
Review v1: 7.4 (hook 6, polish 8, clarity 8, pacing 7, payoff 8), LOGIC PASS -> schedule. Fixed once (my own zoom regression): ZOOM 0.06@1030 -> 0.035@1080, the jar top stays below the panel (dropper visible), floor at the 1440 line. Re-gate: check PASS, -13.8 LUFS, TP -7.6, 4 kHz band -49.8, qc_scan clean. Final file: media/merge-race-06/merge-race-06-v2.mp4.
Reviewer ideas for E Game 7: hook subline 34 -> 44 px and a first merge before 0.5 s (PRE 1.6-1.8); middle sag (one color holds 64 for 8 s) -> call-out "<COLOR> 32 -> one more!" around 14 s or FF 1.3x from 10-16 s; follow pill text 50 -> 56 px with the jar dim 62 % -> ~45 %; finish the pill fade before the loop crossfade (faint ghost at 23.0 s).
