# dodge-1v10-10 (game F "1 vs 10", ROUND 10, faces + voice) — 29 Dec 08:10 UTC run
Slot: 31 Dec 17:00 Europe/London (29 Dec = G black hole G7, 30 Dec = E merge G13; F last on 27 Dec).
Hook: "Record: 34.9 s. Will it beat it? 👇" (record = Round 8, 34.86 s; R9 fell 1.2 s short). This run: NEW RECORD, caught by #1 (the very first chaser) at 35.47 s -> "35.5 s · NEW RECORD 🏆 (was 34.9 s)". New record for Round 11 = 35.5 s.
Rules unchanged (fair record): T0 1.2, ENT 1.8, VR 650, VC 220, CGROW .03, SEP 1.2, R 400.
Rule sheet: 1) one gold runner in a closed ring, 10 red chasers wait as studs and enter one by one (#1 at 1.2 s, +1 every 1.8 s, all in by 17.4 s); 2) chasers steer at the runner, bounce off each other and the wall, top speed +3 %/s; the runner steers away and dashes when one gets close; 3) the first chaser to touch the runner catches it, timer = sim time to the catch; 4) slow motion from 0.7 s before to 0.4 s after the catch.
Engine (29 Dec, from the R9 review, all opt-in env in sim.js -> data.js -> page.html/faces.js):
 1) COMING=1: frame 0 caption "10 chasers are coming 😬" under the waiting studs until #1 drops in; the runner looks up at the studs (a little scared) before T0;
 2) RECARC=1: gold progress arc just outside the ring, fills clockwise from the top toward the record (full circle = record), white tip; when the record falls the whole ring flashes gold for 1 s;
 3) PF2=1: after the catch the stats row fades in 0.15 s BEFORE the timer slides/grows (starts 0.15 s later); the timer row fades out at DUR-1.6 s, before the follow pill comes in at DUR-1.4 s;
 4) PANELH=276 ROWY=538 + CY=1030: panel bottom 598, ring top 621 (23 px gap), ring bottom 1439.
Seed search: TAIL 2.0 S0 .7 (keeps a 35-36 s run under 40 s), MINT 34.95 MAXT 36.0 MINCLOSE 7, 4 parallel ranges from 1000000/1100000/1200000/1300000: 1300635 after 636 tries (catch 35.46 by #1, 16 close calls, 15 dodges, 13 bumps).
Rebuild: cd tools/dodge-ball && CY=1030 VR=650 LA2=.5 WP=.3 AR=8000 KG=20 VC=220 CGROW=.03 RR=35 RC=31 MINCLOSE=7 TAIL=2.0 S0=.7 PREV=34.9 ROUND=10 SEP=1.2 MINT=34.95 MAXT=36.0 TRIES=1 RECARC=1 COMING=1 PF2=1 PANELH=276 ROWY=538 node sim.js data.js 1300635 && node faces.js data.js && node check.js && TMPD=<scratch>/build ./make.sh <raw.mp4> 4 && ../loopfade.sh <raw> <out> && ./gate.sh <out> <dir>
check.js: PASS caught by #1 at 35.465 s, chasers in at 1.2..17.4, 15 dodges, 13 bumps, min runner gap 4.17 px, max chaser overlap 0.05 px, tunnel 0, 600 Hz, voices 6.
Caption: 1 vs 10, Round 10 😬 The record is 34.9 s. Does it finally fall? Guess the seconds 👇 Follow for Round 11 #satisfying #physics #simulation #oddlysatisfying
Title: 1 vs 10 Round 10 😬 Record 34.9 s. Does it fall? Guess the seconds 👇
Gate (final): 1080x1920 60 fps H.264 CRF 16 + AAC, 39.37 s, YAVG 37.2 / 36.3, -13.8 LUFS, TP -2.3 dBTP, 4k band -49.5 (35.7 dB below), spelling OK (pyspellchecker), loopfade 0.4 s. Record falls at video ~35.0 s (89 %), catch at video 36.58 s (93 %).
