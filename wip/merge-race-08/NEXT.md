# merge-race-08 (family E "merge game", Game 8) — 18 Dec 08:11 UTC run, for 20 Dec 17:00 Europe/London
Why: QUEUE 2 (18 Dec E G7, 19 Dec F R7 PENDING); 20 Dec 17:00 empty. Merge override (20 Nov): never two non-E in a row (19 Dec is F) -> E.
Engine changes (tools/merge-arena/race, all opt-in via env, older games rebuild unchanged):
- KFIX=1: win banner, panel 👑 and the king sound start on the first frame the merged king is drawn (was one frame early with both 64s still apart).
- STAKES=1: clock from 0.0 s and three hook sublines 1.5 s each: "Same numbers merge!", "Newest color takes it!", "First 64 + 64 wins 👑" (each "· ⏱ x s").
- NUMBIG=1: numbers on 2 and 4 balls 0.62r -> 0.74r (about 28 px instead of 24).
- KHAPPY=1 (faces.js): the king is happy within 0.08 s (no late ramp).
- ZY=1060 (zoom anchor); PRE 1.7 -> 2.2 (busier first frame); audio.py MEL=wish "We Wish You a Merry Christmas" (traditional, public domain), own arrangement in D, G4 max.
Rule sheet:
1) 4 colors drop in turn (shuffled bag, equal drops) from a sliding dropper; each drop is a 2 or a 4.
2) two touching balls with the same number merge into the next number; the new ball takes the color of the NEWER parent.
3) the first color to make 64 + 64 = 👑 wins; drops and merges stop then. The clock shows video seconds.
4) eyes: scared/angry/^ ^ by situation; winner happy, others sad.
Rebuild: cd tools/merge-arena/race && GAME=8 WINEX=2 CLOCK=1 PRE=2.2 S0=1.7 FF=1.5 FF0=5 FF1=20 TAIL=3.4 FOLLOWTEXT='Follow → Game 9 is next' R0=38 RF=1.24 PASSES=6 TOP=6 I0=.26 I1=.20 NS=1 MINT=22 MAXT=28 LEADMIN=3 CLOSE=1 ZOOM=0.035 ZS=1.7 ZY=1060 SUB=44 CALLOUT=1 PILLFIX=1 KFIX=1 STAKES=1 NUMBIG=1 KHAPPY=1 node sim.js data.js 8316 && node faces.js data.js && node check.js data.js && MEL=wish TMPD=<tmp> ./make.sh <out.mp4> 4
Seed choice: scanned 8001-8539 (WINEX=2: YELLOW won G7); 8032/8104/8222/8445/8490/8525 rejected (two 64s idle 9-12 s in the jar); 8316 = GREEN 64 alone from 7.0 s (call-out), RED steals a 64 from BLUE at 17.3 s, RED takes the 👑 from GREEN at 18.0 s / 22.15 s (81.4 %).
Result: 102 drops (26/25/25/26), 77 merges, 61 takeovers, 3 lead changes. check.js PASS: maxOverlap 3.66 px, maxStep/r 0.062, tunnel 0, 600 Hz, passes 6. Voices 12 (5 oof, 5 eep, giggle, ooo).
Gate: 1080x1920 h264 60 fps yuv420p, AAC 48 kHz, 22.15 s; -13.7 LUFS, TP -7.1 dBTP; 4 kHz band -49.7 LUFS (36 dB under); qc_scan: no spikes/silence/black (step 1083 = king flash, by design); pyspellchecker clean; safe zones clear (panel 322-622, jar floor 1430, x 70-930).
Caption: Game 8 ⏱ YELLOW won Game 7. Same numbers merge, the newest color takes it. Pick a face, then guess the second the 👑 appears 👇 Follow for Game 9 #satisfying #physics #simulation #oddlysatisfying
Title: Game 8 ⏱ Pick a face! Who steals the 👑? Guess the second 👇
Review v1: 7.0 (hook 6, polish 8, clarity 7, pacing 6, payoff 8), LOGIC PASS (banner + king now on the same frame, KFIX confirmed) -> schedule 20 Dec 17:00.
Reviewer ideas for E Game 9: (1) pacing: 9-17 s the panel barely changes (32/32/32/64) -> faster FF while no new 32/64 (FF 1.5 -> 1.9 or FF1 later) and slow-mo + zoom on the 64+64; (2) hook: frame 0 does not show the stakes -> first subline "Who steals the 👑?"; bigger jar / bigger balls (300 px empty above, faces small on a phone): try R0 42 or narrower jar; (3) ending: king eyes heavy-lidded for ~0.15 s (flash/hit channel over KHAPPY) -> also clear K at KT and skip the 'oof' near KT; keep confetti off the king face; follow pill at y≈800 (empty upper jar) instead of over the dimmed pile.
