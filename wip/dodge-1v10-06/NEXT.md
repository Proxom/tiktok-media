# dodge-1v10-06 (game F "1 vs 10", ROUND 6, faces + voice) — 11 Dec 08:11 UTC run
Slot: 13 Dec 17:00 Europe/London (12 Dec = E merge G4, 11 Dec = G G5; F last on 4 Dec).
Hook: "Record: 30.8 s. Will it beat it? 👇" (record = Round 4, 30.78 s; Round 5 stayed at 28.4 s). This run BEATS it: 32.8 s -> "NEW RECORD! Past 30.8 s 🏆" at 30.8 s, caught by #5 at 32.81 s.
Engine (sim.js): NEW chaser SEPARATION (SEP/SEPR/SEPNEAR, default off): each chaser also steers away from chasers within SEPR=160 px (fading within ~120-320 px of the runner) -> no more single blob (3 reviews in a row flagged it). Bumps 15 vs 98 in R5.
Rebuild: cd tools/dodge-ball && CY=1020 VR=650 LA2=.5 WP=.3 AR=8000 KG=20 VC=220 CGROW=.03 RR=35 RC=31 MINCLOSE=8 TAIL=3.2 PREV=30.8 ROUND=6 SEP=1.2 MINT=31.2 MAXT=34 TRIES=1 node sim.js data.js 62877 && node faces.js data.js && node check.js && TMPD=/tmp/claude-0/db/build ./make.sh <raw.mp4> 4 && ../loopfade.sh && ./gate.sh
Seed search: SEP=1.2 makes long survivals rarer (p50 catch 10.1 s vs 11.6 s); seed 62877 found after 1878 tries (~2 min).
check.js: PASS caught by #5 at 32.811 s, 10 dodges, 15 bumps, 11 close calls, min gap 3.06 px, tunnel 0, voices 7.
Caption: 1 vs 10, Round 6 😬 The record is 30.8 s. Does it finally fall? Guess the seconds 👇 Follow for a new one every day #satisfying #physics #simulation #oddlysatisfying
Title: 1 vs 10 Round 6 😬 Record 30.8 s. Guess the seconds 👇
NEXT F (Round 7): record is now 32.8 s. Keep SEP=1.2. Bigger faces and an earlier first chaser (T0) still open from the R5 review.
