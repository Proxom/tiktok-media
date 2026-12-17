# dodge-1v10-07 (game F "1 vs 10", ROUND 7, faces + voice) — 17 Dec 08:11 UTC run
Slot: 19 Dec 17:00 Europe/London (17 Dec = C G4, 18 Dec = E merge G7; F last on 13 Dec).
Hook: "Record: 32.8 s. Will it beat it? 👇" (record = Round 6, 32.81 s). This run is a NEAR MISS: caught by #6 at 32.67 s -> "32.7 s · just 0.1 s short 😱".
Engine (page.html, 17 Dec): NEW record countdown in the top bar during the last 6 s before the record ("2.8 s to the record 👀", pulses every second) = pacing fix from the R6 review; near-miss end line when it misses by < 2.5 s.
Engine (make.sh, 17 Dec): true-peak limiter pass built in (if TP > -2 dBTP: 192 kHz alimiter at -6 dBFS, re-gain to -14 LUFS, video copied).
Seed search: SEP=2 SEPR=220 (wanted by the R6 review) -> 0 hits in 24,000 tries for 30.6-32.7 s (p90 catch 13.3 s); VR 690/720 or SEP 1.6 also 0 in 20,000. Kept the R6 rules (SEP=1.2 SEPR=160, same speeds) so the record is fair; seed 136148 found after 149 tries.
Rebuild: cd tools/dodge-ball && CY=1020 VR=650 LA2=.5 WP=.3 AR=8000 KG=20 VC=220 CGROW=.03 RR=35 RC=31 MINCLOSE=7 TAIL=3.2 PREV=32.8 ROUND=7 SEP=1.2 MINT=30.3 MAXT=32.75 TRIES=1 node sim.js data.js 136148 && node faces.js data.js && node check.js && TMPD=/tmp/claude-0/db/build ./make.sh <raw.mp4> 4 && ../loopfade.sh <raw> <out> && ./gate.sh <out> <dir>
check.js: PASS caught by #6 at 32.667 s, 13 dodges, 5 bumps, 7 close calls, min gap 0.41 px, tunnel 0, voices 7.
Caption: 1 vs 10, Round 7 😬 The record is 32.8 s. Can it beat it again? Guess the seconds 👇 Follow for a new one every day #satisfying #physics #simulation #oddlysatisfying
Title: 1 vs 10 Round 7 😬 Record 32.8 s. Guess the seconds 👇
