# melody-ball-03 (family A "ball in a circle", melody ball episode 3, seasonal) — 13 Dec 08:11 UTC run, for 15 Dec 17:00 Europe/London
Why: QUEUE 2 (13 Dec F R6, 14 Dec E G5 PENDING); 15 Dec 17:00 empty. 14 Dec is E, so 15 Dec must be a NON-E game (never the same game two days running; every 2nd new video E is kept: last new = E G5). A was last on 6 Dec (melody-ball-02, 279 views, 1.13x); melody ball is A's best variant (01: 1.74x).
outlier (idea only, logged in melody-ball-01): "Reminds me of something" one ball in a circle, every bounce = next note, by satisfying.ba11s, https://www.youtube.com/watch?v=rgjeRfHFjms (38.6M views, checked 10 Nov).
Ours (100% own): one ball, one circle, no gravity; every wall bounce = the next note of "Jingle Bells" (James Lord Pierpont, 1857, public domain; own marimba arrangement of the chorus in G major, G3..D4, 49 notes) and +2% speed; chord step 135.25 deg -> the chords draw an 8-POINT STAR (only the newest 3 chords visible while it plays). Seasonal (10 days before Christmas). No faces (one 38 px ball, under the 40 px rule; voices would clash with the melody).
Engine change (tools/melody-ball): SNOW env -> faint snowfall layer (each flake falls a whole number of screen heights per video = seamless loop; fades with the text before the loop).
Rule sheet:
1) one ball bounces inside one closed circle, no gravity, elastic reflection;
2) every wall bounce plays the NEXT note of the melody and makes the ball 2% faster (counter NOTE n/49 and SPEED +x% = 1.02^n - 1);
3) only the newest chords are visible while it draws; after note 49 every chord lights up = the drawing (reveal).
Rebuild: cd tools/melody-ball && MEL="B3 B3 B3 B3 B3 B3 B3 D4 G3 A3 B3 C4 C4 C4 C4 C4 B3 B3 B3 B3 A3 A3 B3 A3 D4 B3 B3 B3 B3 B3 B3 B3 D4 G3 A3 B3 C4 C4 C4 C4 C4 B3 B3 B3 D4 D4 C4 A3 G3" STEP=135.25 KEY=G V0=950 SPD=1.02 TAIL=4.2 SNOW=90 ANSWER='IT DREW A CHRISTMAS STAR! ⭐' HOOK2='Name the song before it ends 👇' node sim.js data.js && node check.js && TMPD=<tmp> ./make.sh <raw.mp4> 4 && ../loopfade.sh <raw.mp4> <out.mp4> && ../dodge-ball/gate.sh <out.mp4> <dir>
Result: 49 notes, first 0.36 s, last 22.27 s, final speed 2507 px/s (+164 %), tunnel 0, check.js PASS (chord step 135.250 deg every bounce). Video 26.48 s, reveal at 84.1 %.
Caption: Every bounce plays the next note 🎵 Name the song before it ends 👇 Then guess what it draws 🎄 Follow for a new one every day #satisfying #physics #simulation #oddlysatisfying
Title: Every bounce = the next note 🎵 Name the song before it ends 👇
