# merge-race-13 (family E "merge game", Game 13) — 28 Dec 08:10 UTC run, for 30 Dec 17:00 Europe/London
Why: QUEUE 2 (28 Dec E G12, 29 Dec G G7 PENDING); 30 Dec 17:00 empty. Merge override (20 Nov): never two non-E in a row (29 Dec is G) -> E.
Engine changes (tools/merge-arena/race, all opt-in via env, older games rebuild unchanged) = the G12 reviewer fixes + round-1 review fixes:
- STEALS=1 (page.html): every takeover that makes a 32 or 64 gets a panel line "<C> steals <D>'s 32 → 64!" for 1.3 s (first 64 included); it gives way to a newer 16+ merge after 0.9 s.
- HOOKBEHIND=2: the big "Who steals the 👑?" is drawn behind the balls from 0.5 to 1.75 s (no longer covers falling balls) and in front on frame 0 / the loop seam (thumbnail stays readable); at the seam it fades in only in the last 0.2 s (not under the follow pill).
- PUNCH=14 PUNCHY=1400: opening push-in 14 % centered on the jar floor (was 8 % at y 1290); floor stays above y 1440.
- XL=140 XR=860 AMP=300 (sim.js): narrower jar (720 px): walls 81-919 even at the punch-in frame (inside x 60-930). Games run ~2 s faster -> MINT 19.5, F64MIN 12.
- SAFEM=2: panel 92-908 x, top y 334 (14 px inside the 320 line); chips 186 px wide.
- CALM0=1.2 (faces.js): no X / squeezed / scared eyes in the first 1.2 video s (frame 0 = loop frame).
- SADFAST=2 (faces.js): losing balls turn sad on the 👑 frame (no delay), happy channel cleared.
- KSTOP=1 + LATE64=0.4 (sim.js): no other merge in the 👑 sub-step, and seed filter: no 64 made in the last 0.4 sim s before the 👑 except its parents (round 1 seed 14385 had GREEN make a fresh 64 in the 👑 tick -> rejected).
- DIAG=1 (sim.js): logs every seed with early/late64 flags (filter diagnosis).
Rule sheet:
1) 4 colors drop in turn (shuffled bag, equal drops) from a sliding dropper; each drop is a 2 or a 4.
2) two touching balls with the same number merge into the next number; the new ball takes the color of the NEWER parent.
3) the first 64 + 64 = 👑 wins; drops and merges stop then. The clock shows video seconds.
4) eyes: scared/angry/^ ^ by situation; winner happy, others sad.
Rebuild: cd tools/merge-arena/race && GAME=13 WINEX=0 CLOCK=1 PRE=2.2 S0=1.45 FF=1.8 FF0=5 FF1=20 FF64=2.6 TAIL=2.5 FOLLOWTEXT='Follow → Game 14 is next' R0=41 RF=1.24 PASSES=6 TOP=6 I0=.26 I1=.20 MINT=19.5 MAXT=28 LEADMIN=3 CLOSE=1 IDLE=2 EARLYK=3 ZOOM=0.035 ZS=1.7 ZY=1060 SUB=44 CALLOUT=2 PILLFIX=1 KFIX=1 STAKES=2 NUMBIG=1 KHAPPY=2 PILLY=800 PILL=2 CONF=1 EARLY=1 WINX=1 RCLIP=1 PILLAUTO=1 HOOKBIG=1 CALLOUT3=1 PUNCH=14 PUNCHY=1400 LOOPCUT=1 F64MIN=12 ONE64MAX=7 XL=140 XR=860 AMP=300 STEALS=1 SAFEM=2 HOOKBEHIND=2 CALM0=1.2 SADFAST=2 KSTOP=1 LATE64=0.4 NS=1 node sim.js data.js 21420 && node faces.js data.js && node check.js data.js && MEL=ode TMPD=<tmp> ./make.sh <out.mp4> 4
Seed choice: round 1 seed 14385 (BLUE, review 7.0) rejected for the extra GREEN 64 in the 👑 tick. With LATE64 + the narrow jar the 22-28 s window passed nothing in 13001-18000; DIAG showed the narrow jar ends games ~2 s sooner -> MINT 19.5 / F64MIN 12 / ONE64MAX 7: 4 parallel scans 21001-22000 -> 21185 (BLUE) and 21420 (YELLOW; picked: BLUE won G11).
Story: RED steals BLUE's 32 -> FIRST 64 at video 7.35 s; YELLOW (only a 16 until 9.7 s) chains 32 and steals GREEN's 32 -> second 64 at 9.93 s ("TWO 64s!"); slow-mo standoff; YELLOW's newer 64 takes RED's: YELLOW steals the 👑 from RED at 13.67 s / 16.88 s = 80.9 %.
Result: 97 drops (24/25/24/24), 80 merges, 69 takeovers, 4 lead changes. check.js PASS: maxOverlap 1.35 px, maxStep/r 0.057, tunnel 0, 600 Hz, passes 6. Voices 11 (5 oof, 4 eep, giggle, ooo).
Gate: 1080x1920 h264 60 fps, AAC 48 kHz, 16.88 s; -13.7 LUFS, TP -7.0 dBTP; 4 kHz band -47.9 LUFS (34.2 dB under); first/last frame match (luma 29.7/29.7, diff 0.44); pyspellchecker clean; safe zones clear (walls 81-919 at the punch-in, 131-868 after; floor <= 1438; panel 92-908, top 334).
Caption: Game 13 ⏱ RED won Game 12. Same numbers merge, the newest color takes it. Pick a face, then guess the second the 👑 appears 👇 Follow for Game 14 #satisfying #physics #simulation #oddlysatisfying
Title: Game 13 ⏱ Pick a face! Who steals the 👑? Guess the second 👇
Review v1 (seed 14385, BLUE): 7.0 (hook 7, polish 7, clarity 6, pacing 8, payoff 7), borderline LOGIC FAIL: GREEN made a fresh 64 in the 👑 sub-step (loser still holds a 64 after "stolen from GREEN") -> KSTOP + LATE64 + new seed; also fixed: hook covered on frame 0, panel top on the 320 line, losers' sad eyes late, faint hook under the follow pill.
Review v2 (seed 21420, final): 7.6 (hook 7, polish 7, clarity 8, pacing 8, payoff 8), LOGIC PASS (panel = jar at 7.45 / 10 / 13.58-13.75 s; callouts match; YELLOW newer 64, 'stolen from RED' and '👑 at 13.7 s' correct; no merge after the 👑).
Scheduled: 30 Dec 2026 17:00 Europe/London, Metricool 489584012 PENDING.
Reviewer fixes left for E Game 14:
(1) the dropper's held ball shows through the see-through panel at the punch-in (frame 0 it sits on YELLOW's chip): hide the held ball while the dropper is under the panel, or make the panel opaque there.
(2) loop seam: fade the panel with the jar instead of the hard LOOPCUT snap, and fade the follow pill fully out before the hook fades in (hook and pill ghost over each other at 16.7-16.8 s).
(3) every loser sad on the 👑 frame (a red 8 near the top kept wide eyes at 13.75 s: probably the scared channel overriding; clear S/A too), and keep balls off the hook text 0.5-1.75 s (or a soft dark plate behind it).
