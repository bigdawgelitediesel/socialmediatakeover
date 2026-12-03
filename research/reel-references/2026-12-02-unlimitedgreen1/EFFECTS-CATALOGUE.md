# @unlimitedgreen1 effects catalogue

Studied 2026-12-02 for the El Coyote editing library. Twelve reels downloaded and watched, zero failed. Each has its own folder here with a BREAKDOWN.md, the frame sheet and the scene list.

## Read this first: what the account is, and what it is not

The brief was a catalogue of the editing effects this account uses. The account does not edit anything. It is an asset shop.

- **@unlimitedgreen1, "unlimited green".** Bio: free 4K static green screen assets and VFX transitions for editors. Every post is one 10.0 second clip of a single effect over a flat green backing, meant to be downloaded and keyed over someone else's footage.
- **Size.** The og tag on the profile page read 3,996 followers, 8 following, 45 posts. The rendered page read 4,163 followers the same day. Both logged out, 2026-12-02.
- **Pace.** The twelve newest posts span 2026-11-27 to 2026-12-02: one, four, three, one, two, two per day. About two a day. At 45 posts the account is roughly three to four weeks old if that pace held (inferred).
- **Numbers.** View counts are not exposed logged out. Likes run 18 to 244, median about 40. Comments 0 to 9, even though every caption asks for a comment.
- **What is absent.** No text on screen in any of the twelve. No captions, no titles, no cuts, no zooms or punch-ins, no speed ramps, no split screens, no masks made by an editor, no colour treatment, no face, no voice. So this catalogue has nothing to report under text treatment, zooms, speed ramps, split screens or colour, and I am not going to invent entries for them. What the account does show is twelve overlay assets and a handful of timing habits built into them.
- **The assets look computer generated (inferred, not confirmed).** Every clip is exactly 10.0 s, the captions call several of them "3D", the lightning clip tints its own green backing cyan on the first frame, and the motion has the look of generated video. The captions say "filmed with a static camera", which I do not believe for most of them. This matters for the house rule on real footage; see section 4.
- **How to get the files.** Comment a gate word and an automated DM sends a 4K link. I did not do that (no login). What I downloaded is the Instagram 1080p compressed copy, for study only. It is not committed and should not go into an edit.
- **"100% free and no copyright"** is the account's own claim. Nothing on the page backs it up, and a three-week-old account giving away generated clips is not a licence.

## 1. The twelve reels

| # | Reel | Posted | Asset | Likes | Comments | Gate word | Peak frame cover | When |
|---|---|---|---|---|---|---|---|---|
| 1 | DgQKwa5SUwL | 11-27 | Katana slash and flash | 244 | 1 | SLASH | 100 % | 1.7 to 2.1 s |
| 2 | DgWLN1ThD7d | 11-30 | Idea lightbulb | 180 | 3 | IDEA | 10 % | 2.2 to 7.9 s |
| 3 | DgSUELGhGca | 11-28 | Paper rip reveal | 100 | 9 | RIP | 100 % | 0.0 to 1.4 s |
| 4 | DgTK18dB6DI | 11-28 | Cloud | 97 | 3 | CLOUD | 22 % | 4.0 s on |
| 5 | DgZnnmdh5xb | 12-01 | VHS glitch wipe | 58 | 1 | VHS | 90 % | 5.1 s |
| 6 | DgZ7f0WB4z- | 12-01 | Bullet glass shatter | 43 | 3 | SHATTER | 14 % | 0.9 s |
| 7 | DgU4y9lnr1s | 11-29 | Cash bundle | 38 | 2 | CASH | 18 % | 3.0 to 7.5 s |
| 8 | DgS9NQDKgbo | 11-28 | Burning television stack | 34 | 3 | FLAME | 81 % | 8.8 s |
| 9 | DgcLubbT9gU | 12-02 | Lightning strike flash | 32 | 0 | BOLT | 100 % | 0.4 s |
| 10 | DgR4jCSz2tS | 11-28 | Burn-through paper and television | 23 | 0 | BURNTV | 100 % | 0.0 to 1.7 s |
| 11 | DgVh_lcvYdG | 11-29 | Eyeball | 21 | 0 | EYE | 27 % | 0.5 s |
| 12 | DgcuIOYBMoT | 12-02 | Smoke bomb wipe | 18 | 0 | SMOKE | 70 % | 3.8 s |

Frame cover is measured, not judged by eye: the share of pixels that are not backing green, sampled ten times a second. It is the number that says whether an asset can hide a cut. Only four of the twelve ever cover the whole frame, and two assets sold as transitions (smoke 70 percent, glass 14 percent) never do.

Likes say something small: the two best are the loudest transition and the plainest talking-head prop. The newest two posts were hours old, so their low counts mean little.

## 2. Every distinct effect seen

Difficulty is for the Python and ffmpeg pipeline in `VIDEO\work\307\gen_307c.py` and `VIDEO\work\elcoyote\gen_chief.py`, which already builds every frame in numpy and OpenCV (`frame`, `cutaway`, `blit`, `slam`). Nothing in either script, and nothing in `REG` in `RivalReel.tsx`, does a chroma key today.

All "how it is built" lines are my reconstruction from the picture and are inferred.

### A. Full-cover reveals (the frame starts hidden and opens)

**A1. Hand-torn paper reveal.** Reel 3, 0.0 to 4.4 s.
- What it is: kraft paper fills the frame, two hands pinch the centre and tear a diamond hole that widens to the corners. Scraps fall.
- Built (inferred): either generated or shot over a green board. To use: key the green, put the incoming shot under the paper, keep the outgoing shot's audio until the hole is about a third open (around 2.5 s).
- Suits: shop story cold opens, then-and-now cuts, explainer section breaks. Not a walking selfie mid-sentence; three seconds is too long there.
- Kit: no. `papercut` in Studio.tsx is a code-drawn zine collage behind the cutout, and Paper.tsx is cream paper cards. Neither is a full-frame physical tear.
- Pipeline: easy once a keyed clip exists. One function: read the overlay frame, alpha = how far each pixel is from the backing green, soften, despill, blend over the frame before `draw`. About 25 lines. Or pre-key once with ffmpeg (`chromakey` then `despill`) to a clip with alpha.

**A2. Burn-through reveal.** Reel 10, 0.0 to 4.0 s.
- What it is: paper with an ember hole at the centre; a ring of fire eats outward and the paper is gone in 2.3 s. Charred flakes fly off the edge.
- Built (inferred): a growing noise-threshold mask with an orange band on the threshold line, flame elements along the edge.
- Suits: nothing in Jacob's two formats as an asset. See section 4.
- Kit: no. Nearest is `iris` (geometric).
- Pipeline: the keyed asset is easy (same function as A1). Drawing a burn edge from scratch is medium: a noise field, a moving threshold, a glow band. Half a day to look right.

### B. Flash-cover transitions (the cut hides inside a white frame)

**B1. Streak, then full white flash, then debris.** Reel 1, 1.0 to 6.3 s.
- What it is: a diagonal blade streak for 0.6 s, the frame white for 0.4 s, then shards flying outward and thinning for four seconds over the new shot.
- Built (inferred): three layers. A directional streak, a full-frame white solid for about 12 frames, a radial particle burst with a long fade.
- Suits: beat-drop montage. Not talk, not story.
- Kit: partly. `negflash` is a two-frame white flash; `zoomthrough` has a flash with a real zoom streak. No debris layer.
- Pipeline: the flash alone is trivial (blend to white over a few frames). The asset is easy with the key function.

**B2. Bolt and flash.** Reel 9, 0.1 to 4.6 s.
- What it is: a bolt from the top, a white frame with cyan halo for a frame or three, branching bolts that re-strike and fade over four seconds.
- Same build, fit and kit answer as B1. The flash is shorter (about 0.1 to 0.2 s) and there is no lead-in handle.

### C. Partial-cover effects sold as transitions

**C1. Rising smoke column.** Reel 12, 0.0 to 7.6 s.
- What it is: white-grey smoke rising from bottom centre, mushrooming to the top, peaking at 70 percent cover at 3.8 s, gone by 7.6 s. The sides never close.
- Built (inferred): a fluid simulation or generated clip. Semi-transparent edges.
- Suits: truck reveals, launches, burnouts. Slow, so b-roll with music, not talk.
- Kit: no organic wipe.
- Pipeline: medium. Smoke on green is the hard key: the thin parts are part green and need a soft key plus despill, and it has to be scaled about 1.5 times to cover a cut. Smoke shot on black and blended with screen mode is much easier (one line in numpy).

**C2. Glass shatter from an impact point.** Reel 6, 0.0 to 3.5 s.
- What it is: an impact bloom with crack rings, then shards flying at the lens, then glass dust for six more seconds. Never more than 14 percent cover.
- Suits: action montage only.
- Kit: no. `framebreak` breaks the frame edge with the cutout, which is a different idea.
- Pipeline: easy with the key function, but clear glass on green keys with a green tint on every shard.

**C3. VHS tracking glitch build.** Reel 5, 1.1 to 5.9 s.
- What it is: tear lines, colour bars, white tracking smears and black edge blotches building for four seconds to 90 percent, then a white tube-off band.
- Built (inferred): displacement in horizontal bands, bar and noise overlays.
- Suits: retro music edits.
- Kit: no, deliberately.
- Pipeline: medium to draw from scratch (row shifts and noise bands are simple in numpy, making it look like tape is not).

### D. Pop-up props for a talking head

**D1. Object pops in on a word, holds, leaves.** Reels 2 (bulb), 4 (cloud), 7 (cash), 11 (eyeball).
- What it is: one small 3D object, 9 to 27 percent of the frame, placed beside a speaker. Pop-in takes 0.3 to 0.9 s, hold five to eight seconds, exit by a hard vanish or a 0.2 s fade. Cash and eyeball overshoot on the way in; bulb and cloud do not.
- Suits: talking selfie and explainer, on a spoken noun.
- Kit: yes, in honest form. `photo`, `pinthumb`, `sticker`, `item`, `spec` and `logo` all land a real photo or a type card on a word. In the Python pipeline `blit` plus `slam` does it already ("fades in, settles from slightly large, rises a little, no bounce").
- Pipeline: already there for stills. A keyed moving prop is easy with the key function.

**D2. The object changes state after it lands.** Reel 2 (bulb off, then on at 2.2 s, off at 8.0 s), reel 7 (stack fans open at 2 s and closes at 7.5 s), reel 11 (the eye looks left, right, back), reel 8 (screens switch on at 1.0 s).
- What it is: arrive first, change second. The change is the beat, not the arrival.
- Suits: any format. This is a timing idea, not an asset.
- Kit: partly. `strikestamp` (row, then strike, then stamp) and `countup` (number, then suffix) work this way.
- Pipeline: free. It is two cue times instead of one.

### E. Set pieces

**E1. Burning prop with an exit fireball.** Reel 8, whole clip. Three televisions, one second still, seven seconds on fire, a fireball exit that reaches 81 percent.
**E2. Television with keyable static.** Reel 10, 4.0 s on. The screen is green static, so footage can show through it (inferred).
- Suits: music video and gaming edits. Neither of Jacob's formats.
- Kit: no (`bgreplace`, `pullback` put footage in a window, in a clean way). Pipeline: easy with the key function. Not worth it.

### F. Timing and pacing habits built into the assets

**F1. Handle before the hit.** Reels 1, 2 and 5 hold about a second of empty green first (1.0, 1.3, 1.1 s). Reels 6, 9 and 12 start on frame 1. The handle is there so an editor can slide the hit onto a beat. In the pipeline it is just an offset.

**F2. Short hit, long tail.** Katana: 0.4 s of cover, four seconds of debris. Lightning: about 0.2 s, four seconds. Glass: burst done by 1.0 s, dust to the end. The tail plays over the new shot and glues the two shots together. Kit transitions (`iris`, `zoomthrough`, `negflash`) all end clean with no tail.

**F3. Cover is a window, not a moment.** The usable cut windows measured here: paper rip 1.4 s, burn paper 1.7 s, katana 0.4 s, lightning about 0.2 s. Anything under about a quarter second needs the cut placed to the frame.

**F4. Locked camera.** Every asset is dead still. That is what lets it sit on hand-held footage without the two motions fighting, and it is the one shooting rule to copy if Jacob films his own overlay.

**F5. Sound.** Every clip has audio for the full ten seconds and Whisper found no speech. Level rises with the picture on some (katana loudest 1.5 to 4.0 s, lightning 0.5 to 1.5 s, smoke loudest on the first second). I did not listen and separate music from effects, so I am not describing the sound design beyond that.

### G. The backing itself (matters only if we key anything)

- Captions say pure #00FF00. Measured medians in the Instagram copies are about RGB (13 to 30, 151 to 185, 30 to 49), with a spread of 5 to 20 levels, a soft vignette, and floor shadows baked into the green on the cash, bulb and television clips. A key needs tolerance of roughly 0.12 to 0.18 and a despill pass. The 4K originals may be cleaner; not checked.
- Anything see-through (smoke, glow rays, glass, cloud wisps, the unlit bulb) keeps a green fringe. Those belong on black with a screen blend, not on green.
- The paper rip is the cleanest backing (spread about 5) and has hard edges. It is the easiest of the twelve to key.

## 3. Kit check in one table

| Effect | In `REG` or the reel-editor component list? | Python and ffmpeg difficulty |
|---|---|---|
| Chroma-key overlay of any clip | No | Easy: one function, about 25 lines, or one ffmpeg pre-key |
| A1 paper tear reveal | No (`papercut` is a collage, not a tear) | Easy with the key |
| A2 burn-through | No | Easy as an asset, medium to draw |
| B1, B2 flash cover | Partly (`negflash`, `zoomthrough`) | Trivial for the flash |
| C1 smoke wipe | No | Medium on green, easy on black |
| C2 glass shatter | No | Easy, keys badly |
| C3 VHS glitch | No | Medium |
| D1 pop-up on a word | Yes, with real photos (`photo`, `pinthumb`, `sticker`, `item`; `blit` and `slam` in the Python scripts) | Already there |
| D2 arrive, then change | Partly (`strikestamp`, `countup`) | Free |
| F2 tail over the next shot | No | Easy: keep drawing the overlay past the cut |

## 4. House rules filter

Rules checked: no colour grade, no on-screen call to action or outro, captions light and clean, professional type (no bounce, shake or tilted stamps), text never on his face or body, real footage only (no generated imagery), everything smooth, he films alone on a phone.

**The rule that decides most of it: real footage only.** If these clips are generated, as I think, all twelve assets fail as files, whatever they look like. That is the finding that goes against the brief: there is nothing on this account to drop into a reel. What survives is ideas that Jacob can shoot for real, alone, on a phone.

| Effect | Verdict | Why |
|---|---|---|
| A1 paper tear | **Passes, only as his own footage.** | Real hands, real paper, no type, no colour change, slow and smooth. Fits the kit's paper look. The downloaded asset fails (generated, licence unproven). |
| A2 burn-through | Fails as an asset. Idea parked. | Generated fire. A real torch version is honest but heavy work for one cut. |
| B1 katana slash | Fails. | Cartoon action graphic; 0.4 s white frame is harsh on phone footage. |
| B2 lightning | Fails. | Same, and drawn lightning is the "heavy" look he rejected. `negflash` is the allowed form. |
| C1 smoke wipe | Asset fails. **Idea passes for 307 with real smoke or dust.** | Real smoke filling the lens is real footage. On El Coyote the no-coal rule rules out exhaust smoke; use steam, breath, dust. |
| C2 glass shatter | Fails. | Reads as a crash; generated; green-tinted shards. |
| C3 VHS glitch | Fails. | Imitates a broken picture, so it fails "smooth" by design, and the bars and blotches recolour the footage. |
| D1 pop-ups (bulb, cloud, cash, eye) | Fail as assets. **The slot passes with a real photo.** | Generated cartoon props; cash and eyeball bounce in. A real photo of the actual part, placed beside him and never on him, already exists in the kit. |
| D2 arrive, then change | **Passes.** | A timing idea. Best done with a real light or a real part. |
| E1, E2 televisions | Fail. | Generated set pieces with nothing to do with a truck. |
| F1 handle, F3 cut window, F4 locked camera | **Pass.** | Craft habits, no picture change. |
| F2 long tail | Passes with care. | Fine when the tail is real (dust, sparks, steam). A tail of drawn particles fails. |
| The caption gate (comment a word, get a DM) | Fails for normal reels. | No ask on screen is already met here, but his caption line 1 names a person type, and gates are for gated-deliverable reels only. It also did not work for them: 0 to 9 comments. |

Nothing here needs a colour grade, an outro or text on his body, so those rules are not in play.

## 5. Shortlist: five to try first

Ranked by how much they give for how little they cost one man with a phone. None of these uses the account's files.

1. **Real paper tear reveal (from A1).** Shoot once: brown masking paper taped over a green poster board, phone locked on a stand, both hands tear from the centre. Key it in the pipeline (new function, easy).
   - 307 race truck story: the cold open. Title sits on the paper for the first 1.4 s, hands tear through to the truck. Or the turn from the old truck to the new one.
   - Walking selfie: not mid-talk. Only for a hard then-and-now jump, once.
2. **Cut inside the covered frame (from F3, B1).** No asset. Something real fills the lens for a quarter second or more and the cut goes in the middle of it: his hand, a shop door, a pillar he walks past, a rag.
   - Walking selfie in the yard: every location change. Walk the phone past a truck or a post, cut, come out the other side somewhere else.
   - 307: a wheel or a trailer wall passing the lens between the pit and the lane.
3. **Arrive, then change, on a real light (from D2).** The thing is already in frame; it changes on the word.
   - Walking selfie: the line "then it hit me" or the answer to the question he opened with, and a work light or dash light comes on.
   - 307: headlights or the staging lights come on at the turn of the story, with the type (`m307slam`) landing a beat after, not with it.
4. **Real smoke or dust as the wipe (from C1).** Film the pass from low and close enough that the cloud fills the frame, cut in the thickest half second.
   - 307 only: launch or pass into the result (the time slip, the win light). Needs Jacob's yes on showing smoke at all, since the coal rule was written for El Coyote.
   - Walking selfie: skip, except steam or breath on a cold morning as an opener.
5. **Real part pop-in beside him (from D1).** Already in the kit (`photo`, `pinthumb`, `sticker`; `blit` and `slam` in the Python scripts). A matte cutout photo of the actual part, 0.3 to 0.5 s in with no overshoot, held while he talks about it, gone on the next cut. Beside his shoulder, never over him.
   - Walking selfie: the moment he names a part, tool or price he is not holding.
   - 307: a part that failed or got changed, shown while the truck is on screen.

## 6. What contradicts existing rules or the brief

- The brief assumed an account that edits. It is an asset library; there is no edit to learn from, and several requested categories have nothing to report.
- The assets conflict with "real footage only". Using any of them needs Jacob's explicit yes, the same as the 7.3 teardown sim on the open build list.
- The account's "pure #00FF00" and "full-frame wipe" claims do not match the measured files (green is around 16, 175, 38; smoke peaks at 70 percent cover; glass at 14 percent).
- Adding a chroma key to the pipeline would be a new capability. Nothing was built or ported in this study.

## Method

Profile page fetched logged out (og tags and the first twelve tiles). yt-dlp could not list the profile (the user extractor is broken without a login), so the twelve reel links came from the rendered profile page. Each reel was downloaded with yt-dlp, run through `watch.py`, and its frame sheet read. Frame cover, backing colour and audio level were measured with ffmpeg and numpy. No login, no cookies, no scraper service, no comment posted. The mp4 files and info JSON stay local and are in .gitignore.
