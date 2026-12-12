# merge-race-05 (family E "merge game", Game 5) — 12 Dec 08:11 UTC run, for 14 Dec 17:00 Europe/London
Why: QUEUE 2 (12 Dec E G4, 13 Dec F R6 PENDING); 14 Dec 17:00 empty. Merge override (20 Nov): every 2nd new video is E (last new: F R6).
Engine changes (tools/merge-arena/race/page.html, audio.py) = reviewer fixes from merge-race-04:
- win text "<COLOR> TAKES THE 👑!"; seamless loop: in the last 0.35 s the follow pill fades out, the dropper glides back to its frame-0 spot, the frame-0 balls and the frame-0 panel numbers fade in (last frame = first frame, mean diff 0.27 after encode).
- busier first frame: PRE=1.4 (video starts at sim 1.4 s: 6 balls already in play). audio.py skips merges before PRE.
- call-out "<COLOR> makes 32 too! 👀" when a second/third color reaches 32.
- after review v1 (6.6): CLOCK now shows VIDEO time (matches the TikTok progress bar) and stays on screen during call-outs ("TWO 64s! Who makes the 👑? · ⏱ 16.0 s"); reveal "👑 at 19.5 s". FF0=5 (fast-forward earlier), S0=1.7 (longer slow-down before the king).
Rule sheet:
1) 4 colors drop in turn (shuffled bag, equal drops) from a sliding dropper; each drop is a 2 or a 4.
2) two touching balls with the same number merge into the next number; the new ball takes the color of the NEWER parent.
3) the first color to make 64 + 64 = 👑 wins; drops and merges stop then. The clock shows video seconds.
4) eyes: scared/angry/^ ^ by situation; winner happy, others sad.
Rebuild: cd tools/merge-arena/race && GAME=5 WINEX=2,3 CLOCK=1 PRE=1.4 S0=1.7 FF=1.5 FF0=5 FF1=20 TAIL=3.8 FOLLOWTEXT='Follow → Game 6 is next' R0=34 RF=1.25 PASSES=6 TOP=6 I0=.26 I1=.20 NS=1 MINT=22 MAXT=28 LEADMIN=3 CLOSE=1 node sim.js data.js 5041 && node faces.js data.js && node check.js data.js && TMPD=<tmp> ./make.sh <out.mp4> 4
Result: seed 5041 (WINEX=2,3: YELLOW won G3, GREEN G4), RED wins, king = 64 RED + 64 BLUE (stolen from BLUE), 4 lead changes, 106 drops (26/26/27/27), 84 merges, king at sim 22.96 s = video 19.52 s / 24.03 s (81.2 %).
check.js PASS: maxOverlap 2.90 px, maxStep/r 0.069, tunnel 0, 600 Hz, passes 6. Voices 13 (6 oof, 5 eep, giggle, ooo).
Gate: 1080x1920 h264 60 fps yuv420p, AAC 48 kHz, 24.03 s; first/last YAVG 23.4/23.3 (no black); -13.9 LUFS, TP -6.3 dBTP; 4 kHz band -48.1 LUFS (34.2 dB under); qc_scan: no spikes/silence/black (steps 1171 = king flash, 1326-28 = follow-pill dim, by design); pyspellchecker clean; safe zones clear (same layout as G4).
Review v1: 6.6 (hook 6, polish 7, clarity 6, pacing 6, payoff 8), LOGIC PASS. Fixed top 3 once (2 and 3 fully; 1 "bigger board" only partly: the jar already spans x 110-890 inside the 60/930 safe zones, so the start was made busier instead) -> scheduled 14 Dec 17:00 Europe/London, Metricool 464956301 (PENDING).
Next E (Game 6) ideas: small numbers (2/4) are hard to read on a phone -> try R0=38 RF=1.24 (check the overflow rate); a slow zoom (1.0 -> 1.08) on the two 64s before the king.
Caption: Game 5 ⏱ GREEN won Game 4. Same numbers merge, the newest color takes it. Pick a face, then guess the second the 👑 appears 👇 Follow for Game 6 #satisfying #physics #simulation #oddlysatisfying
Title: Game 5 ⏱ Pick a face! Who takes the 👑? Guess the second 👇
