# merge-race-04 (family E "merge game", Game 4) — 10 Dec 08:08 UTC run, for 12 Dec 17:00 Europe/London
Why: QUEUE 2 (10 Dec H G4, 11 Dec G G5 PENDING); 12 Dec 17:00 empty. Merge override (20 Nov): at least every 2nd new video is E; E last posted 22 Nov (Game 3).
Engine: tools/merge-arena/race (faces + voice). NEW: optional game clock (CLOCK=1): after 4.2 s the rule line shows
"64 + 64 = 👑 · game clock ⏱ <sim s> s"; at the end "👑 at <t> s · did you guess it? 💬". Longer slow-down before the king (S0=1.3, was 0.8).
Test (market-2026-12-07 plan #2): hook/caption "guess the second the 👑 appears 👇"; measure 72 h views + comments vs E median and account median.
Rule sheet:
1) 4 colors drop in turn (shuffled bag, equal drops) from a sliding dropper; each drop is a 2 or a 4.
2) two touching balls with the same number merge into the next number; the new ball takes the color of the NEWER parent.
3) the first color to make 64 + 64 = 👑 wins; drops and merges stop then. The clock shows game (sim) time.
4) eyes: scared = a newer same-number ball of another color is closing in; angry = it is the one closing in; ^ ^ after a takeover; winner happy, others sad.
Rebuild: cd tools/merge-arena/race && GAME=4 WINEX=2 CLOCK=1 S0=1.3 FF=1.5 FF0=7 FF1=20 TAIL=3.8 FOLLOWTEXT='Follow → Game 5 is next' R0=34 RF=1.25 PASSES=6 TOP=6 I0=.26 I1=.20 NS=200 MINT=22 MAXT=28 LEADMIN=3 CLOSE=1 node sim.js data.js 4000 && node faces.js data.js && node check.js data.js && TMPD=<tmp> ./make.sh <out.mp4> 4
Result: seed 4029, GREEN wins (king = 64 GREEN + 64 BLUE, stolen from BLUE), 3 lead changes, 107 drops (27/27/26/27), 89 merges, king at game clock 23.24 s = video 21.10 s / 25.62 s (82.4 %).
check.js PASS: maxOverlap 3.44 px, maxStep/r 0.069, tunnel 0, 600 Hz, passes 6. Voices 14 (6 oof, 6 eep, giggle, ooo).
Next E (Game 5): WINEX=3 (GREEN) GAME=5; keep CLOCK=1 if the test is not below median.
