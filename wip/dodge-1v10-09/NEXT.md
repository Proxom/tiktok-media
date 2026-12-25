# dodge-1v10-09 (game F "1 vs 10", ROUND 9, faces + voice) — 25 Dec 08:10 UTC run
Slot: 27 Dec 17:00 Europe/London (25 Dec = C marble elim G5, 26 Dec = E merge G11; F last on 23 Dec).
Hook: "Record: 34.9 s. Will it beat it? 👇" (record = Round 8, 34.86 s). This run: NEAR MISS, caught by #2 at 33.72 s -> "33.7 s · just 1.2 s short 😱". Record stays 34.9 s.
Rules unchanged (fair record): T0 1.2, ENT 1.8, VR 650, VC 220, CGROW .03, SEP 1.2.
Engine (page.html, 25 Dec, from the R8 review): 1) frame-0 threat: the 10 waiting chasers are red studs on the top of the ring, each pops off (white flash) when its chaser enters; 2) close call (close event gap < 14 px, D.closeGap): 3.5 % push-in on the near-miss point for 0.7 s + "SO CLOSE! 😱" label (in place of DODGE!); 3) after the catch the CHASERS/DODGES row + speed bar fade out in 0.3 s and the timer slides to the center and grows; "chaser speed" 28 px, "SLOW-MO" 30 px.
Seed search: MINT 33.3 MAXT 37 MINCLOSE 7, 4 ranges from 900000: 920439 (33.72, near miss) after 440 tries, 960158 (36.47 new record, 10 close) but video 41.35 s > 40 s limit. Narrow near-miss search (33.9-34.85, MINCLOSE 9) found nothing in 7 min x 4.
Rebuild: cd tools/dodge-ball && CY=1020 VR=650 LA2=.5 WP=.3 AR=8000 KG=20 VC=220 CGROW=.03 RR=35 RC=31 MINCLOSE=7 TAIL=2.6 PREV=34.9 ROUND=9 SEP=1.2 MINT=33.3 MAXT=37 TRIES=1 node sim.js data.js 920439 && node faces.js data.js && node check.js && TMPD=<scratch>/build ./make.sh <raw.mp4> 4 && ../loopfade.sh <raw> <out> && ./gate.sh <out> <dir>
check.js: PASS caught by #2 at 33.720 s, 11 dodges, 8 bumps, min runner gap 0.74 px, tunnel 0, voices 6.
Caption: 1 vs 10, Round 9 😬 The record is 34.9 s. Can it beat it again? Guess the seconds 👇 Follow for Round 10 #satisfying #physics #simulation #oddlysatisfying
Title: 1 vs 10 Round 9 😬 Record 34.9 s. Guess the seconds 👇
Gate (final): 1080x1920 60 fps H.264 CRF 16 + AAC, 38.60 s, YAVG 36.5 / 35.2, -13.9 LUFS, TP -2.4 dBTP, 4k band -50.0 (36.1 dB below), spelling OK (pyspellchecker), loopfade 0.4 s. Catch at video 35.18 s (91 %).
