# merge-race-11 (family E "merge game", Game 11) — 24 Dec 08:10 UTC run, for 26 Dec 17:00 Europe/London
Why: QUEUE 2 (24 Dec E G10, 25 Dec C G5 PENDING); 26 Dec 17:00 empty. Merge override (20 Nov): never two non-E in a row (25 Dec is C) -> E.
Engine changes (tools/merge-arena/race, all opt-in via env, older games rebuild unchanged) = the G10 reviewer fixes:
- EARLYK=<tier> EARLYW=<s> (sim.js seed filter): the seed must have a TAKEOVER merge making tier >= EARLYK (3 = a 16) between video 0.8 s and EARLYW s.
- EARLY=1 (page.html): those early takeovers (16+, first 4.6 s, >= 1.2 s apart) replace the rule line for 1.15 s: "GREEN takes RED's 8 → 16! 👀" in the eater's color.
- WINX=1: sublines auto-fit to 812 px (24 px inside the panel border); the two win captions cross-fade (no blank line between them).
- RCLIP=1: the dashed gold rings around 32s are clipped to the jar walls.
- PILLAUTO=1: the follow pill goes to the y (780-1330) with the least ball area under it when it appears; jar backdrop .6 under it.
- MEL=wish ("We Wish You a Merry Christmas", traditional, public domain; for the 26 Dec post).
Rule sheet:
1) 4 colors drop in turn (shuffled bag, equal drops) from a sliding dropper; each drop is a 2 or a 4.
2) two touching balls with the same number merge into the next number; the new ball takes the color of the NEWER parent.
3) the first 64 + 64 = 👑 wins; drops and merges stop then. The clock shows video seconds.
4) eyes: scared/angry/^ ^ by situation; winner happy, others sad.
Rebuild: cd tools/merge-arena/race && GAME=11 WINEX=3 CLOCK=1 PRE=2.2 S0=1.45 FF=1.8 FF0=5 FF1=20 FF64=2.6 TAIL=2.8 FOLLOWTEXT='Follow → Game 12 is next' R0=41 RF=1.24 PASSES=6 TOP=6 I0=.26 I1=.20 NS=1 MINT=22 MAXT=28 LEADMIN=3 CLOSE=1 IDLE=2 EARLYK=3 ZOOM=0.035 ZS=1.7 ZY=1060 SUB=44 CALLOUT=2 PILLFIX=1 KFIX=1 STAKES=2 NUMBIG=1 KHAPPY=2 PILLY=800 PILL=2 CONF=1 EARLY=1 WINX=1 RCLIP=1 PILLAUTO=1 HOOKBIG=1 node sim.js data.js 11287 && node faces.js data.js && node check.js data.js && MEL=wish TMPD=<tmp> ./make.sh <out.mp4> 4
Seed choice: scanned 11001-11296 (WINEX=3: GREEN won G10; EARLYK=3 IDLE=2) -> first pass 11287. GREEN takes RED's 8 -> 16 at video 2.77 s; YELLOW makes the FIRST 64 already at 5.82 s and waits; GREEN (8.2 s), BLUE and RED (13.4 s) make 32s; BLUE chains 16 -> 32 -> 64 in 0.76 sim s and merges with YELLOW's 64: BLUE steals the 👑 at 14.43 s / 17.95 s = 80.4 %. Two-64 idle 0.25 s. S0 1.45 (was 1.7) so the slow-mo starts just before BLUE's chain; FF64 2.6 over YELLOW's long wait.
Result: 108 drops (27x4), 86 merges, 72 takeovers, 3 lead changes. check.js PASS: maxOverlap 1.21 px, maxStep/r 0.057, tunnel 0, 600 Hz, passes 6. Voices 11 (5 oof, 4 eep, giggle, ooo).
Gate (final v2): 1080x1920 h264 60 fps, AAC 48 kHz, 17.95 s; -13.7 LUFS, TP -7.1 dBTP; 4 kHz band -48.9 LUFS (35.2 dB under); first/last frame not black and matching (luma 29.3/28.8); pyspellchecker clean; safe zones clear (panel 70-930, jar floor 1430).
Caption: Game 11 ⏱ GREEN won Game 10. Same numbers merge, the newest color takes it. Pick a face, then guess the second the 👑 appears 👇 Follow for Game 12 #satisfying #physics #simulation #oddlysatisfying
Title: Game 11 ⏱ Pick a face! Who steals the 👑? Guess the second 👇
Review v1 (on the 18.9 s cut): 6.8 (hook 6, polish 7, clarity 7, pacing 6, payoff 8), LOGIC PASS (panel = jar at 10 checked times; 'stolen from YELLOW' correct; loop frame matches 0.0 s).
Fixed once (no second review, AGENT §6): HOOKBIG=1 (big 'Who steals the 👑?' in the empty jar for the first 1.6 s, back in the last 0.35 s for the loop seam); FF64 2.0 -> 2.6 + S0 1.45 (middle shorter, 17.95 s, 👑 80.4 %); WINX win captions switch in 0.12 s (no ghosting); RCLIP also clips merge rings + the king's glow to the jar.
Reviewer fixes left for E Game 12: (1) the 'YELLOW has 64 · next 64 steals it!' line repeats through a long one-64 wait: throttle it (show each callout max 2x) and add an escalating beat (a 32 next to the 64 = 'near miss', or a 'closest rival' meter); prefer seeds whose first 64 comes after video 8 s (IDLE-like filter on the one-64 wait); (2) punch-in on the four faces + a merge in the first second; (3) the panel cross-fade at the loop seam stacks two headers for ~0.2 s (by design for the loop; try a hard cut on the last frame).
