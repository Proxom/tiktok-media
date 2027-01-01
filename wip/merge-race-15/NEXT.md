# merge-race-15 (family E "merge game", Game 15) — 1 Jan 2027 08:10 UTC run, for 3 Jan 2027 17:00 Europe/London
Why: QUEUE 2 (1 Jan E G14, 2 Jan D G6 PENDING); 3 Jan 17:00 empty. Merge override (20 Nov): never two non-E in a row (2 Jan is D) -> E.
Engine changes (tools/merge-arena/race, opt-in via env, older games rebuild unchanged) = the G14 reviewer fixes:
- CALLSYNC=1: every merge event is moved to the first sim frame its merged ball is drawn (BIRTH map), so steal/64 callouts, merge rings and the panel numbers change on the same frame; a newer 64 merge beats an older steal line (found in preview: at 8.75 s 'YELLOW steals BLUE's 16 -> 32' was hiding 'YELLOW hits 64!').
- DROPSYNC=1: the dropper's held ball stays until its physics ball is drawn (no empty frame at a drop).
- DIPSEAM=1: at the loop seam the end jar dips to dark (DUR-.42..-.22 s), then the frame-0 balls + dropper fade in (DUR-.20..-.04 s); hook plate alpha .78/.58.
- Always on: 'THREE 64s! Who makes the 👑?' when three 64s are on screen (was 'TWO').
Rule sheet:
1) 4 colors drop in turn (shuffled bag, equal drops) from a sliding dropper; each drop is a 2 or a 4.
2) two touching balls with the same number merge into the next number; the new ball takes the color of the NEWER parent.
3) the first 64 + 64 = 👑 wins; drops and merges stop then. The clock shows video seconds.
4) eyes: scared/angry/^ ^ by situation; winner happy, others sad.
Rebuild: cd tools/merge-arena/race && GAME=15 WINEX=3 FOLLOWTEXT='Follow → Game 16 is next' <all G14 env> CALLSYNC=1 DROPSYNC=1 DIPSEAM=1 NS=1 node sim.js data.js 25113 && node faces.js data.js && node check.js data.js && MEL=ode TMPD=<tmp> ./make.sh <out.mp4> 4
(G14 env = GAME/WINEX/FOLLOWTEXT aside, exactly the list in wip/merge-race-14/NEXT.md.)
Seed choice: 4 parallel scans 25001-26000 (NS=250 each, ~4 min); 25113 and 25734 passed; 25113 chosen (comeback story, 3 lead changes).
Story: champ GREEN peaks at 16. YELLOW steals BLUE's 16 -> 32 (8.6 s) and makes the FIRST 64 at 8.70 s; BLUE makes the second 64 at 11.32 s ('TWO 64s!'); RED (only a 16 at 9.7 s) steals GREEN's 16 -> 32 (14.1 s), makes the third 64 at 14.85 s ('THREE 64s!'); RED's newer 64 takes YELLOW's: RED TAKES THE 👑 stolen from YELLOW at 15.57 s / 18.78 s = 82.9 %.
Result: 111 drops (28/28/27/28), 91 merges, 74 takeovers, 3 lead changes. check.js PASS: maxOverlap 0.91 px, maxStep/r 0.057, tunnel 0, 600 Hz, passes 6. Voices 12 (5 oof, 5 eep, giggle, ooo).
Gate: 1080x1920 h264 High yuv420p 60 fps, AAC 48 kHz, 18.78 s; -13.8 LUFS, TP -4.7 dBTP; 4 kHz band -48.6 LUFS (34.8 dB under); first/last frame match (luma 29.4/29.3, diff 0.45); pyspellchecker clean; safe zones clear (panel 92-908, top 334).
Caption: Game 15 ⏱ GREEN won Game 14. Same numbers merge, the newest color takes it. Three 64s, one 👑. Pick a face, then guess the second 👇 Follow for Game 16 #satisfying #physics #simulation #oddlysatisfying
Title: Game 15 ⏱ Three 64s, one 👑. Pick a face, guess the second 👇
Review (one round): 7.8 (hook 7, polish 8, clarity 7, pacing 8, payoff 9), LOGIC PASS (callouts = panel = jar at 8.8 / 11.3 / 14.9 / 15.6 s; no drop or merge after the 👑; last frame = frame 0).
Scheduled: 3 Jan 2027 17:00 Europe/London, Metricool 497407560 PENDING (media from commit-pinned raw URL a3dec58).
Reviewer fixes left for E Game 16:
(1) balls and the dropper partly hidden under the panel at busy moments (11.3, 14.9 s) and at 0-1.2 s: give the panel its own band (jar top lower or panel higher/slimmer) so nothing in play is ever covered.
(2) hook 'Who steals the 👑?' sits over live balls at 0-1.2 s: keep the first drops out of the hook area for 1.5 s (or stronger plate); the yellow subline is small on a phone: shorten it / bigger font.
(3) loop: the dip to dark is visible as a brightness jump back to frame 0: shorten the dip (e.g. .12 s) or dip less (to ~55 %).
