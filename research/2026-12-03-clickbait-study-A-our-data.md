# Clickbait study A: what our own data says a good hook is (2026-12-03)

Jacob, 2026-12-03, on the tease reel titles: "dumb and boring", "your clickbait sucks", "STUDY GOOD CLICK BAIT". This file is the study, from data already in the repo. No new pulls, no web.

Rejected titles this is written against:

- "CAN'T SHOW YOU THIS YET / BLURRED ON PURPOSE"
- "I MIGHT GET IN TROUBLE / FOR EVEN SHOWING YOU THIS"
- "THIS 1959 FORD / DOESN'T MOVE YET" (called boring the day before)

## 0. What is measured and what is my reading

**Measured (numbers come from files in this repo):**

- The 100: `research/2026-11-23-top100/top100.tsv`. Ten accounts, ten biggest posts each, TikTok views and shares (Instagram hides both for other accounts). 98 of 100 watched. I counted wording features across the 66 rows that have an on-screen or caption line with a script (regex counts, so treat them as rough, plus or minus a couple of rows).
- Viral diesel all-time: `research/reel-references/2026-11-21-diesel-viral-alltime/VIRAL-DIESEL.md` (69 rows, TikTok and YouTube).
- Hook atlas: `research/reel-references/2026-11-21-hook-atlas/HOOK-ATLAS.md` (first 3 seconds of 73 reels).
- Outlier matrix: `research/2026-11-21-OUTLIER-MATRIX.md`.
- His own account: `data/instagram/posts.tsv` (71 reels with skip rate, June 25 to Nov 21) and `analysis/2026-12-02-account-audit.md` (the 142 trial reels since Nov 23, by batch only).
- Outside studies already checked in `research/2026-11-22-masterclass/10-kier-six-things-verified.md` (Content Labs 14,424 videos, Upworthy 105,000 headlines).

**Limits you should know before trusting any of it:**

1. The 100 is winners only. It shows what winners have in common, not what beats a loser. His own posts.tsv is the only place with winners and losers side by side.
2. For his own reels the API gives the caption, not the burned-in title. I only know the on-screen text for five of his reels (noted in the table). So "his worst hooks" below is judged on caption line 1 plus skip rate, and skip rate is the only hook measure Instagram gives us.
3. There is no per-reel data in the repo after Nov 21. The Dec 2 audit has batch totals only.
4. Other accounts' numbers are TikTok. A TikTok 2 percent share rate is roughly an Instagram 3 percent.
5. **Nothing in our data is a winning "secret product" tease from a small account.** The closest rows are noted in section 2. So section 5 (the 12 titles) is inference from the patterns, not a measured result. The only way to measure it is to post the top three as trials on the same take.

Everything in sections 3 (the "why it reads dumb" part), 4 and 5 is my reading unless a number is attached.

## 1. The hooks: 52 real ones, exact words

"Sent" is shares divided by views (TikTok) or shares divided by reach (his own, Instagram). T = text on screen, S = first spoken line, C = caption (no text on screen).

### 1a. From the studied accounts

| # | Exact words | Account | Views | Sent % | Mechanism |
|---|---|---|---|---|---|
| 1 | T: "Putting BOOM TUBES On My Diesel Truck" / S: "I'm putting boom tubes on my diesel truck." | zac.lucarz | 9.8M | 0.08 | Odd object in hand, named |
| 2 | T: "When a trade worker runs into a trucker" | joegotti96 | 9.0M | 0.78 | Two tribes, picks a fight |
| 3 | T: "Carhartt gatekeepers be like" | topherolive | 5.9M | 0.60 | Named brand, named person type |
| 4 | T: "Welders for no reason" / S: "I made about 85,000." | topherolive | 5.6M | 0.83 | Roasts one trade, a number |
| 5 | T: "When you complain about the weather around a blue collar guy" | topherolive | 5.6M | 0.95 | Scenario everyone has lived |
| 6 | T: "Customers when you charge for sauce" | joegotti96 | 5.1M | 0.04 | Petty fight, named person type |
| 7 | T: "Buying a truck in 2025 be like" | topherolive | 5.0M | 0.15 | Money pain, year named |
| 8 | (no words) hand flips three toggles, key turn, then "Better?" | tomsrefurb | 5.0M | 0.28 | Ritual, sound payoff promised |
| 9 | T: "DMV employees be like" | topherolive | 4.6M | 1.52 | Universal villain, three words plus |
| 10 | T: "When the customer lies about their order" (hand flat on a closed box) | joegotti96 | 4.5M | 0.07 | Closed box, reveal owed |
| 11 | T: "When you mention the weather around a blue collar guy" | topherolive | 4.1M | 2.63 | Remake of a proven line |
| 12 | S: "This beautiful truck and that beautiful truck have the exact same problem, and that one cost 10 times more to fix than that one, and I'm gonna tell you why." | davesautocenter | 3.9M | 0.63 | Same problem, 10x bill |
| 13 | S: "Never heard this problem. This is gonna be a new one for me. Cummins that just free spins." | davesautocenter | 3.0M | 0.09 | Expert stumped, named engine |
| 14 | S: "Isn't this the most beautiful thing you've ever seen?" (macro of unknown white crystals) | davesautocenter | 2.9M | 1.88 | Unknown object, superlative, reveal |
| 15 | S: "I want to show you something, especially because it's summertime and it's getting hot." | davesautocenter | 2.8M | 2.39 | Show promise, tied to today |
| 16 | T: "POV: leaving for work in the dark while everyone else is snug as a bug in a rug" | bluecollar.memes | 2.5M | 3.51 | Shared feeling, said plain |
| 17 | T: "Whistlindiesel Has Been Arrested For Tax Evasion" | zac.lucarz | 2.4M | 0.34 | Famous name, bad news |
| 18 | T: "Protecting My License Plate From Flock Cameras" / S: "...using this." | zac.lucarz | 2.3M | 1.59 | Cheap can versus hated thing |
| 19 | S: "What's up? My name is Tom and I own Speedy's Equipment, the only provider of these super sexy NASCAR style boom tube exhaust tips." | tomsrefurb | 2.3M | 0.50 | Shiny object held up, "only" |
| 20 | T: "Diesel Truck vs Zipties" / S: "How many zip ties does it take to stop my truck?" | zac.lucarz | 1.4M | 0.02 | Versus, a count to wait for |
| 21 | T: "Making PVC Traction Bars" | zac.lucarz | 1.4M | 0.41 | Dumb cheap copy, played straight |
| 22 | S: "There's five things I do in my shop to make my team's life more exciting..." | davesautocenter | 1.4M | 2.32 | Numbered list, boss envy |
| 23 | T: "POV: that one coworker at 6:30am" | bluecollar.memes | 1.2M | 4.73 | Names who to send it to |
| 24 | S: "This motor has cost GM over $1 billion." | davesautocenter | 1.2M | 0.44 | Brand plus huge dollar figure |
| 25 | T: "ITS LEGAL TO DELETE DIESELS AGAIN (With Proof)" / S: "Breaking news." | zac.lucarz | 1.2M | 2.48 | What owners want, proof promised |
| 26 | T: "Traction Bar Install DIDN'T End Well" / S: "I found a way to mess up a bolt-on installation." | zac.lucarz | 965k | 0.03 | Admits the failure first |
| 27 | T: "Randy is quite the dump truck operator" | jeff.salv | 907k | 0.22 | Named guy, dry understatement |
| 28 | T: "King Ranch Taurus is Straight Aura" / S: "I've seen a King Ranch F250, but have you seen a King Ranch Ford Taurus?" | zac.lucarz | 891k | 2.81 | Known thing, wrong body |
| 29 | T: "2027 Is The End of a Era For Modern Diesels" | zac.lucarz | 887k | 1.94 | Deadline, all three brands |
| 30 | T: "TF is my detailer doing?" | tomsrefurb | 886k | 6.36 | Caught on camera, coworker |
| 31 | T: "Anyone want to buy it?" (clean 1977 highboy) | jeff.salv | 846k | 1.23 | Dream truck, viewer is buyer |
| 32 | T: "California Trucks When The Tire Ban Kicks In" | bensdiesels | 812k | 0.90 | News peg, wrong looking truck |
| 33 | C: "Your boyfriends dream truck" | dom_obs7.3 | 728k | 1.13 | Tells who to tag |
| 34 | T: "Take your pick" (row of dentsides) | jeff.salv | 534k | 1.85 | Forced choice, three words |
| 35 | T: "Boss: who wants to come in on Saturday?" | bluecollar.memes | 467k | 4.33 | Labels, readable on mute |
| 36 | T: "What do you think think about this '72 powerstroke?" | jeff.salv | 410k | 0.41 | Wrong engine, wrong year |
| 37 | T: "Why do you run ambers & 16" alcoas?" then "Old school" | dom_obs7.3 | 388k | 0.28 | Their question, two word answer |
| 38 | T: "POV: coming into work on Monday and remembering all of Fridays "Monday problems"" | bluecollar.memes | 361k | 3.35 | A phrase shops really say |
| 39 | T: "Bro why would you get swampers they ride like sht" | gas_guzzlin_obs | 231k | 2.58 | Critic quoted, truck answers |
| 40 | T: "How much can a 7.3L tow?" then "All of it." | bensdiesels | 211k | 3.06 | Question, three word answer |
| 41 | T: "F7.3 Not Fast, Very Furious" | bensdiesels | 145k | 3.64 | Pun, roasts his own truck |
| 42 | T: "When 7.3 owners add a KC Turbo and Hydra" | bensdiesels | 133k | 8.18 | Two named parts, flatters buyers |

### 1b. From the wider diesel and truck sets (viral all-time, hook atlas, outlier matrix)

| # | Exact words | Account | Views | Sent % | Mechanism |
|---|---|---|---|---|---|
| 43 | T: "GUESSING THE TRUCK BY THE SOUND OF THE HOOD" | Lifted Rippers (YT) | 21.4M | n/a | Brand test, viewer plays along |
| 44 | T: "1500hp Cop Car!" plus pinned comment "are you really going to do it" | westengw | 19.5M | 0.05 | Number plus named thing, a dare |
| 45 | T: "My seat couldn't handle the boost" | cleetusmcfarland | 12.4M | 1.50 | Something broke, says what |
| 46 | T: "4 months to build 4 mins to blow up" | westengw | 11.2M | 0.13 | Two numbers, the loss |
| 47 | "Rare 7.3 Won't Start" | DriveHub (YT) | 5.76M | n/a | Named engine, a problem |
| 48 | "I painted my car with $59 of turbo spray cans" | DriveHub (YT) | 3.86M | n/a | Price in the title |
| 49 | T: "Quick and easy way to get rid of your check engine light" (drill going into the dash) | dieselpowerproducts | 3.7M | 0.80 | Picture contradicts the words |
| 50 | T: "Get this spray before they stop selling it completely" | zac.lucarz | 2.3M | 1.59 | Scarcity, true or not |
| 51 | T: "BREAKING: The 8.3 liter MONGOOSE Duramax is coming!" | fassfuelsystems | 855k | 1.09 | News word, number, nickname |
| 52 | T: "Is Ford dropping a 8.0 Powerstroke in 2027?" | fassfuelsystems | 697k | 3.17 | Rumor as a question |
| 53 | T: "Did you know about this?" (ratchet strap opens a locked truck) | dieselpowerproducts | 644k | 2.13 | You missed something, shown |
| 54 | T: "2,078hp Iron Block 6.0 Powerstroke!" / S: "In case you guys missed the news, Kevin Young just smashed 2,000 wheel horsepower" | fassfuelsystems | 134k | 2.95 | The number is the story |
| 55 | T: "Your short friends owe you a FASS Fuel System" | fassfuelsystems | 295k | 3.53 | Brand joke that tags a friend |
| 56 | T: "Anywhere but in your truck! The CP4 is a problematic fuel injection pump" | dirtydieselcustoms | 164k | 3.22 | Names the feared part |
| 57 | S: "The auto mechanic is a mysterious creature seen daily in shops across the country" | dirtydieselcustoms | 182k | 6.89 | Nature doc voice on mechanics |
| 58 | "How much does it cost to have a booth at SEMA?" | bddieselperformance | 123k | 1.79 | Money question nobody answers |

### 1c. His own (Instagram, reach based)

| # | Exact words | Views | Sent % of reach | Skip % | Mechanism |
|---|---|---|---|---|---|
| 59 | T: "When the 4 cans of brake cleaner hits you" (C: "Yo! Where the 10 mil @?!") | 506,827 | 4.91 | 38.6 | Shop feeling, a number, a joke |
| 60 | C: "Well it seemed like a good idea..." (gooseneck load going wrong; on-screen text not recorded) | 396,640 | 0.01 | 20.0 | Fail already under way |
| 61 | T: "The hardest part about being self taught is realizing your teacher is a fckn idiot." (C: "Yep") | 11,351 | 0.60 | 44.8 | Self roast, one sentence |
| 62 | C: "You know when the build just isn't going as quickly as you'd like..." | 5,294 | 2.46 | 35.6 | Every builder's feeling |
| 63 | C: "Just remember!" (text not recorded) | 5,337 | 0.32 | 32.8 | (cannot judge the title) |
| 64 | C: "You know it's true" (meme) | 4,810 | 1.92 | 46.0 | Agreement bait |
| 65 | C: "What a shop dog actually looks like...." | 3,222 | 0.64 | 27.0 | "Actually" promises a reveal |
| 66 | T: "Don't lift with your back. Do this instead..." (C: "Safety Reminder") | 1,367 | 2.22 | 37.9 | Straight setup, dumb payoff |
| 67 | C: "Why companies hate your truck....." | 1,659 | 0.00 | 29.8 | Enemy plus "your", held 21.7 s |
| 68 | C: "The first Gift from my 2011 F350" | 1,687 | 0.00 | 23.6 | Sarcasm, a problem shown |

## 2. What repeats among the winners, ranked by how often

Counts are over the 66 of the 100 that carry a written line (the other 34 open on speech only or on no words at all). "Sent" medians are TikTok shares per view.

**1. Short. 39 of 66 are 7 words or fewer; the median is 7.**
"Take your pick" (3 words, 534k). "DMV employees be like" (4, 4.6M). "TF is my detailer doing?" (5, 886k, 6.36 percent sent). One split to know: the 5 to 7 word lines pull views (median 1.4M, 0.39 sent), the 8 to 12 word lines pull sends (median 711k, 2.53 sent), because the long ones are POV memes that describe a whole scene. A title over a talking head is the first kind: 3 to 7 words.

**2. It names a person or a tribe. 29 of 66.**
"Welders for no reason". "POV: that one coworker at 6:30am". "When 7.3 owners add a KC Turbo and Hydra" (8.18, the best send rate in the 100). The viewer either is that person or knows him. Median views for these 2.5M against 448k for the rest.

**3. It is a scene, not a topic ("When", "POV", "be like"). 19 of 66, median sent 3.35 against 0.79 for the rest.**
"When the customer lies about their order". "POV: coming into work on Monday and remembering all of Fridays Monday problems". "Customers when you charge for sauce". This is the biggest measured gap in the set. It is a meme pattern, so it matters most for his meme reels, less for a tease.

**4. It names a real thing: a brand, an engine, a model, a part. About 18 of 66.**
"Putting BOOM TUBES On My Diesel Truck" (9.8M). "King Ranch Taurus is Straight Aura" (891k, 2.81). "Rare 7.3 Won't Start" (5.76M). None of the winners says "this" without the thing being in plain sight in the same frame. When the words are vague ("Isn't this the most beautiful thing you've ever seen?", "Did you know about this?", "I want to show you something") the object itself is on screen, sharp, at second zero.

**5. A number. 16 of 66, median sent 2.37 against 0.83.**
"1500hp Cop Car!" (19.5M). "This motor has cost GM over $1 billion" (1.2M). "4 months to build 4 mins to blow up" (11.2M). Caveat from the checked outside data: across 14,424 videos a number added about 5 percent. It only works when the number is the story (a price, a horsepower, a count). Do not bolt one on.

**6. Something is already happening or already wrong. Counted by eye, roughly a third of all 100.**
"Traction Bar Install DIDN'T End Well". "My seat couldn't handle the boost". "Never heard this problem. Cummins that just free spins." Stated as an event with a result owed, in past or present tense. His own two biggest reels are both this (the gooseneck, the brake cleaner).

**7. A contradiction between two things, or between the words and the picture.**
"Quick and easy way to get rid of your check engine light" over a drill going into the dash (3.7M). A Honda engine in a Mustang (755k, no words). "This beautiful truck and that beautiful truck have the exact same problem, and that one cost 10 times more" (3.9M). "I've seen a King Ranch F250, but have you seen a King Ranch Ford Taurus?"

**8. "You" or "your". 15 of 66 written lines.**
"Your boyfriends dream truck". "Your short friends owe you a FASS Fuel System". "Did you know about this?" In the 100 the send rate is no different (0.95 against 0.90), but the outside study in the repo says "you" hooks ran 9.6 times an account's usual views against 6.2 for "I, my, me". On his own captions "I, my, me" is the weaker group: median 415 views and 48.9 skip against 1,020 views and 43.3 skip without.

**9. A question. Only 7 of 66 written lines.** Less common than you would think. The ones that work are questions the audience already asks ("How much can a 7.3L tow?", "How many mpg does that thing get?") or a forced choice ("Take your pick"). "What do you think?" style questions pull comments and almost no sends (0.01 to 0.33).

**10. No words at all. 15 of the 100.** The object or the sound is the hook (toggle switches and a key, lightning behind a truck). This only works when the thing can be seen. A blurred thing cannot carry a reel by itself, so the tease needs the words.

**What the winners never do (0 of 100):** tell the viewer what they will not get, describe the edit, announce an update, thank a sponsor in the opener, or use "can't", "not yet", "soon", "stay tuned".

**The two closest things we have to a tease:**

- westengw "1500hp Cop Car!" with the pinned comment "are you really going to do it" (19.5M, 0.05 sent). The product is not finished and not shown working, but the title says exactly what it is, with a number. The secret is the outcome, not the object.
- davesautocenter "Isn't this the most beautiful thing you've ever seen?" (2.9M, 1.88 sent). You do not know what the object is, but you can see it, and he opens on a superlative. Jacob's own line "this is the coolest thing ever" is the same move.

Both got huge views. Teases as a class are watch and comment formats, not send formats (0.05 on the cop car). Grade the tease reel on skip rate and comments, not sends.

## 3. What his own worst posts have in common, and why the three rejected titles read dumb

### His worst, measured (71 reels, median skip 45.6 percent, median 554 views)

| Skip % | Views | Caption line |
|---|---|---|
| 85.4 | 1,768 | "Glasses from @twosvge and here we go! Project truck chief" |
| 76.0 | 344 | "@issproofficial showing up and showing out with a full pillar and gauge..." |
| 74.8 | 417 | "Project Rival is Poppin off!!!" |
| 74.1 | 352 | "Move bumpers giveaway (steel body Ford)" |
| 72.1 | 161 | "Small update. New fuel system on, gotten get that completely buttoned..." |
| 71.7 | 348 | "Huge shoutout to the BOIZ kory_ppei and vinnyhimes" |
| 70.9 | 173 | "Yeah we went all the way! ... Check it out with the link in my bio!" |
| 68.3 | 425 | "@deraleperformance coming in clutch with this transmission cooler..." |
| 66.3 | 195 | "Project Rival is moving and shortly I get to talk about who" |
| 66.2 | 324 | "S/O to Driven Diesel Performance aka @strictly_diesel" |

Grouped (measured, same 71 reels):

| Pattern in the opener | n | Median skip | Median views | Rest of the account |
|---|---|---|---|---|
| A brand handle, shoutout or giveaway | 10 | 67.2 | 388 | 43.1 skip, 598 views |
| "Project Rival", "Chief", "update", SEMA, F600, 7.3 | 8 | 61.0 | 451 | 43.0 skip, 989 views |
| "I", "my", "me" | 19 | 48.9 | 415 | 43.3 skip, 1,020 views |
| A question to the audience | 7 | 51.1 | 535 | 45.2 skip, 600 views |
| 5 words or fewer | 21 | 43.0 | 1,204 | 48.3 skip, 522 views |

Dec 2 audit, batch level: the intro batch "Hi, this is me" ran 70 percent skip and a 216 view median. Partner and shout-out reels still sit at 370 to 460 views with 55 to 59 percent skip.

Plain reading of his losers:

1. **They open on a company's name.** The viewer hears an ad and leaves. The previous ISSPRO reel is his second worst hook on record (76 percent skip, 344 views). That matters for this tease.
2. **They announce instead of show.** "Small update." "Project Rival is Poppin off!!!" "Here we go boiz!" Nothing has happened yet when the title lands.
3. **They assume the viewer already cares.** "Project Rival", "Chief", "the BOIZ". A stranger does not know these names. 99 percent of his reach is strangers.
4. **They promise a future reel.** "Shortly I get to talk about who" is the only pure tease in his data: 195 views, 66.3 percent skip. It teased with nothing in hand. This is the same shape as the rejected titles.
5. **They are about him wanting something.** "I'm in need of Rods and Pistons!" (59.5 skip), "I need your help!", "drop a follow". The ask batches in the Dec 2 audit faded 222, 119, 86, 17 follows a day.

His winners do the opposite: something is already going wrong (gooseneck, 20 percent skip), a shop feeling with a number in it (brake cleaner), a line with an enemy and "your" in it ("Why companies hate your truck", 29.8 skip, 21.7 s watched), "actually" plus a reveal ("What a shop dog actually looks like", 27.0).

### Why the three rejected titles lose. Blunt.

**"CAN'T SHOW YOU THIS YET / BLURRED ON PURPOSE"**

- The title's main verb is "can't". It tells the viewer in the first second that the reel will not pay off. Zero of the 100 winners open by saying what you will not get.
- "This" has no noun behind it and the picture is a blur, so there is nothing to picture. In every winner that says "this", the thing is sharp on screen.
- "Blurred on purpose" describes the edit. Nobody cares about the edit. It also explains the one interesting thing in the frame (why is that blurred?) before the viewer can wonder about it. It kills its own curiosity.
- No who, no what, no stake, no number, no person. Swap any creator on earth into this title and it still fits. That is the test for boring.
- It is the same shape as his own 66 percent skip tease ("shortly I get to talk about who").

**"I MIGHT GET IN TROUBLE / FOR EVEN SHOWING YOU THIS"**

- It is the stock YouTube thumbnail line. People have read it a thousand times and learned that nothing follows it. It reads as bait because it is the default bait.
- It is not true to the reel. He is not showing it. The title promises "showing you this" and the frame is a blur, so the viewer feels lied to inside two seconds. And what he actually said is softer and better: "I don't even know if I'm allowed to even mention it." The title inflated his words into a claim he did not make.
- "Trouble" has no source. Trouble with who? A stake only works when you can see what is at risk ("cost GM over $1 billion", "DIDN'T End Well").
- Ten words, none of them a noun you can picture. Opens on "I".

**"THIS 1959 FORD / DOESN'T MOVE YET"**

- It is a status report about nothing happening. The winners in pattern 6 report an event ("My seat couldn't handle the boost"). A truck sitting still is the absence of an event.
- "Yet" promises a later video, not this one.
- It does have a named thing (1959 Ford), which is why it is the least bad of the three. The same fact with tension in it is the premise already written in CLAUDE.md: "It runs. It just can't go anywhere." That version has a contradiction; "doesn't move yet" has none.

**The one sentence version:** all three titles are about what the viewer cannot have, written in words that could sit on anybody's video. The winners are about one concrete thing the viewer gets, in words that could only sit on that video.

## 4. Ten rules for a hook title on this account (each is a yes or no check)

1. **Seven words or fewer on the big line?** (39 of 66 winners; his own 5 word and under captions run 1,204 median views against 522.)
2. **Is there at least one noun a stranger can picture?** A truck, a part, a person, a price, a place. "This", "it" and "something" do not count unless the thing is sharp on screen. For a tease where the what is secret, the picture noun has to be the who, the where or the what happens next.
3. **Does it say what the viewer gets, not what he does not get?** No "can't show", "not yet", "soon", "stay tuned", "coming". If the main verb is a refusal, rewrite it.
4. **Is it an event or a claim someone could answer "no way" or "then what?" to?** A status ("doesn't move", "small update") fails. An event ("didn't end well", "sent me this early") passes.
5. **Is there tension in it?** One of: money, risk, a first, a rule being bent, or two things that should not go together. If you cannot put "but" or "and yet" inside it, there is none.
6. **Could only this reel carry this title?** Put it over a random creator's video. If it still fits, it is generic. Fail.
7. **No brand handle, shoutout, "Project Rival", "Chief" or "update" in the title or the first spoken sentence?** (Measured: 67.2 percent skip with a brand in the opener against 43.1 without.) A brand name can appear when it is the news itself, and then only once, never as a thank you.
8. **Does frame 1 back the title up or fight it?** Hand on the thing, the thing in his hands, the thing already going wrong. Cover the title: is there still something to look at in the first half second?
9. **Would he say it out loud at the counter, in those words?** No ad words, no stacked exclamation marks, no words he did not say. Best case the title is cut from his own sentence.
10. **Is every word true and provable from the footage, and is there no ask in it?** No inflated stakes, no "follow", "help", "support". (His ask openers skip at 51 to 60 percent.)

A title has to pass all ten. Rules 3, 4 and 6 are the three the rejected titles failed.

## 5. Twelve titles for the ISSPRO tease reel

**Read this first.** These are my inference from sections 2 to 4. We have no measured small-account tease that won, and his own tease attempt failed. Also:

- **Naming ISSPRO.** ISSPRO is a public partner, so the name is fair to use. But ISSPRO makes gauges, so the name alone lets people guess the category, and on camera he says he does not know if he is allowed to mention it. I have marked every title that names them. Those need his yes before they go out. The data also argues against a brand in the opener (rule 7), so none of them are in my top three.
- **Facts each title leans on** are listed so he can kill any that are not true. I assumed "not released" means nobody can buy it.
- **First spoken line.** I would not write one for him. Of the lines he already said, open the cut on "I have it right here in my hands. Obviously you can't see it." It is a contradiction with the object in frame (patterns 4 and 7). "I don't even know if I'm allowed to even mention it" goes second. "This is the coolest thing ever" is the superlative (the Dave's crystals move) and can close.

| Rank | Big line | Small second line | Words | Leans on | Names ISSPRO |
|---|---|---|---|---|---|
| 1 | YOU CAN'T BUY THIS YET | I'm holding it right now | 5 | Not released; in his hands | no |
| 2 | MY DAILY GETS IT BEFORE THE '59 | And before anybody can buy one | 7 | Beta test goes in the F-350 first, then the 1959 | no |
| 3 | THEY SENT IT TO A PARTS GUY | It isn't even out yet | 7 | He is the parts manager; it was sent to him; not released | no |
| 4 | RIGHT HERE IN MY HANDS | And you can't see it | 5 | His own words | no |
| 5 | TESTING IT BEFORE YOU CAN BUY IT | In the truck I drive every day | 7 | Beta test; daily truck | no |
| 6 | DON'T ASK ME WHAT THIS IS | I don't know if I can even say | 6 | His own words | no |
| 7 | COOLEST THING I'VE EVER BEEN SENT | And I had to blur it | 6 | "This is the coolest thing ever"; it was sent; it is blurred | no |
| 8 | NOT RELEASED. GOING IN MY TRUCK. | The 1959 gets it second | 6 | Not released; F-350 first | no |
| 9 | ISSPRO SENT ME THIS EARLY | That's all I can tell you | 5 | Sent before release | YES |
| 10 | AM I ALLOWED TO SAY THIS? | It showed up before it's out | 6 | His own words | no |
| 11 | ISSPRO HASN'T RELEASED THIS | It's going in my daily first | 4 | Not released; F-350 first | YES |
| 12 | BETA TESTER. THAT'S ALL I GOT. | It rides in my truck first | 6 | He is beta testing it | no |

### Why the top three win

**1. YOU CAN'T BUY THIS YET / I'm holding it right now.**
Passes all ten. It is the only one that starts with "you" and puts the viewer in it (pattern 8). It turns the blur from a refusal into a status symbol: the rejected title said "I can't show you", this one says "you can't have one and I do", which is the scarcity move behind "Get this spray before they stop selling it" (2.3M, 1.59 sent). The small line plus the picture (a blurred thing in his hands) is a contradiction the frame proves on its own. Five words, readable on mute, nothing inflated. Weak spot: it has no named thing, so it leans hardest on the picture.

**2. MY DAILY GETS IT BEFORE THE '59.**
The most concrete of the twelve: two real trucks and an order of events, so only this reel could carry it (rule 6). It has a built-in "wait, why" (the show truck is second in line behind the work truck), which is the wrong-way-round contradiction of the King Ranch Taurus and the VTEC Mustang. It tells a stranger there is a 1959 build without saying "Project Rival". Weak spot: a stranger has to work out what "the '59" is in one second; if that reads slow on the still, spell it "THE 1959".

**3. THEY SENT IT TO A PARTS GUY / It isn't even out yet.**
Names a person type, and the person is him, said the way he would say it (rule 9). It is a small self roast, which is the voice of his best line on record ("your teacher is a fckn idiot", 11k views) and of the bensdiesels self roasts (3.64 to 4.70 sent). "They" leaves the sender open, so nothing about the product leaks. Weak spot: "it" has no noun, so like number 1 it needs the hands in frame from the first frame.

### Why the rest rank lower

- 4 and 6 are his own words and honest, but 4 has no stake beyond the blur and 6 opens on a "don't", close to the refusal shape he just rejected.
- 7 is a superlative with nothing behind it that the viewer can check; it works better as the closing line than the title.
- 10 and 12 lean on secrecy alone, which is the mechanism of the two titles he threw out. They are better worded, not better built.
- 9 and 11 are the clearest and most "news" of the set, but they put a brand in the opener (his measured worst pattern, and the last ISSPRO reel skipped at 76 percent), they narrow the guess to a gauge company's catalog, and they need his and probably ISSPRO's yes.

### How to find out instead of guessing

Same take, same first spoken line, three Trial Reels with titles 1, 2 and 3 as the only change. Read skip rate and comments at 24 hours, trial against trial (`research/2026-11-23-TRIAL-REELS-PLAYBOOK.md`). Under 40 percent skip is a pass. That turns section 5 from my opinion into a number.
