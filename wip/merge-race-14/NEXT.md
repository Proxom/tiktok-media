# merge-race-14 (family E "merge game", Game 14) — 30 Dec 08:10 UTC run, for 1 Jan 2027 17:00 Europe/London
Why: QUEUE 2 (30 Dec E G13, 31 Dec F R10 PENDING); 1 Jan 17:00 empty. Merge override (20 Nov): never two non-E in a row (31 Dec is F) -> E.
Engine changes (tools/merge-arena/race, all opt-in via env, older games rebuild unchanged) = the G13 reviewer fixes + this run's review fix:
- HIDEHELD=1 (page.html): the dropper's held ball is hidden while the punch-in camera puts it under the panel (frame 0 and the loop seam).
- SEAM=1: at the loop seam the panel text fades out (DUR-.36..-.20 s), then the frame-0 panel text fades in (DUR-.19..-.04 s): no hard LOOPCUT snap, no ghosting; the follow pill is fully out by DUR-.30 s and the big hook fades in from DUR-.25 s.
- HOOKPLATE=1: the big "Who steals the 👑?" is drawn in front 0-1.75 s and at the seam, over a soft dark elliptical plate (falling balls pass behind it, dimmed).
- SADFAST=3 (faces.js): on the 👑 frame every loser (also the stolen-from ball that gets the "ooo") clears scared/hit/angry/happy within 0.04 s and turns sad; winner-colour balls clear scared/hit/angry.
- PANELOP=1 (review fix of this run): the panel is opaque (.98) while the opening push-in is active, so freshly dropped jar balls no longer show through it on frame 0 (a red 2 sat under BLUE's "2").
Rule sheet:
1) 4 colors drop in turn (shuffled bag, equal drops) from a sliding dropper; each drop is a 2 or a 4.
2) two touching balls with the same number merge into the next number; the new ball takes the color of the NEWER parent.
3) the first 64 + 64 = 👑 wins; drops and merges stop then. The clock shows video seconds.
4) eyes: scared/angry/^ ^ by situation; winner happy, others sad.
Rebuild: cd tools/merge-arena/race && GAME=14 WINEX=2 CLOCK=1 PRE=2.2 S0=1.45 FF=1.8 FF0=5 FF1=20 FF64=2.6 TAIL=2.5 FOLLOWTEXT='Follow → Game 15 is next' R0=41 RF=1.24 PASSES=6 TOP=6 I0=.26 I1=.20 MINT=19.5 MAXT=28 LEADMIN=3 CLOSE=1 IDLE=2 EARLYK=3 ZOOM=0.035 ZS=1.7 ZY=1060 SUB=44 CALLOUT=2 PILLFIX=1 KFIX=1 STAKES=2 NUMBIG=1 KHAPPY=2 PILLY=800 PILL=2 CONF=1 EARLY=1 WINX=1 RCLIP=1 PILLAUTO=1 HOOKBIG=1 CALLOUT3=1 PUNCH=14 PUNCHY=1400 LOOPCUT=1 F64MIN=12 ONE64MAX=7 XL=140 XR=860 AMP=300 STEALS=1 SAFEM=2 HOOKBEHIND=2 CALM0=1.2 SADFAST=3 KSTOP=1 LATE64=0.4 HIDEHELD=1 SEAM=1 HOOKPLATE=1 PANELOP=1 NS=1 node sim.js data.js 23023 && node faces.js data.js && node check.js data.js && MEL=ode TMPD=<tmp> ./make.sh <out.mp4> 4
Seed choice: 4 parallel scans 23001-24000 (NS=250 each, about 3 min); 23023 was the only seed that passed every filter (WINEX=2: YELLOW won G13).
Story: GREEN takes YELLOW's 8 -> 16 (2.9 s); RED steals GREEN's 16 -> 32 (4.8 s); YELLOW steals BLUE's 16 -> 32 (7.25 s) and GREEN's 16 -> second 32 (10.3 s); champ YELLOW steals RED's 32 -> FIRST 64 at 10.42 s; GREEN (only a 16 at 12.2 s) makes 32 at 12.9 s and steals YELLOW's 32 -> second 64 at 13.65 s ("TWO 64s!"); GREEN's newer 64 takes the champ's: GREEN steals the 👑 from YELLOW at 14.37 s / 17.58 s = 81.7 %.
Result: 94 drops (24/23/23/24), 71 merges, 58 takeovers, 4 lead changes. check.js PASS: maxOverlap 0.68 px, maxStep/r 0.057, tunnel 0, 600 Hz, passes 6. Voices 12 (4 oof, 6 eep, giggle, ooo).
Gate: 1080x1920 h264 High yuv420p 60 fps, AAC 48 kHz, 17.58 s; -13.7 LUFS, TP -7.4 dBTP; 4 kHz band -48.6 LUFS (34.9 dB under); first/last frame match (luma 29.2/29.1, diff 0.44); pyspellchecker clean; safe zones clear (walls 81-918, floor <= 1437, panel 92-908, top 334).
Caption: Game 14 ⏱ YELLOW won Game 13. Same numbers merge, the newest color takes it. Can the champ keep the 👑? Pick a face, then guess the second 👇 Follow for Game 15 #satisfying #physics #simulation #oddlysatisfying
Title: Game 14 ⏱ Can the champ keep the 👑? Pick a face, guess the second 👇
Review (one round): 7.4 (hook 7, polish 6, clarity 8, pacing 8, payoff 8), LOGIC PASS (panel = jar at 4.8 / 7.25 / 10.42 / 13.65 / 14.37 s; '👑 at 14.4 s' correct; no merge or drop after the 👑). Its frame-0 finding (a jar ball showing through the panel during the push-in) fixed with PANELOP=1 (frames 0-80 and 1015-1055 re-rendered, gate re-run).
Scheduled: 1 Jan 2027 17:00 Europe/London, Metricool 493680293 PENDING (media from the commit-pinned raw URL 3a4e261: the main raw URL was still CDN-cached with the pre-PANELOP file).
Reviewer fixes left for E Game 15:
(1) callout vs panel lag: the steal line changes ~7 frames before the panel numbers (frames 435, 819): drive both from the same merge-complete snapshot (or delay the callout to the merge's grow end).
(2) drop glitch: at the last drops (frames 857-859) the held ball vanishes a frame before the falling ball appears: spawn the physics ball drawn at the held position on the same frame.
(3) loop seam: frames 1040-1046 cross-fade the full end jar with the frame-0 jar (two scenes ghost): dip the end jar to dark first, then fade the frame-0 balls in; the hook plate is barely visible (raise its alpha a little).
