# Review: “Hotaru goes open source”

Review of `src/content/writing/2026/hotaru-goes-open-source.mdx` (draft from commit f12c66f), checked against `BLOG-NOTES.md`, the writing-style skill, the recent posts (_The Golden Cage_, _From Bookmark to Brain_, _A Design Engineer’s Guide to Agentic Coding_, _Prometheus at Starbase_, and _The Return of the News Feed_ from 2022), and the public Hotaru docs on `origin/oss` (commit 51d4c9b). The draft itself is unchanged.

## Verdict

The facts are in good shape. Almost every feature claim matches the `oss` docs, and the history is sourced. The post is not ready to publish yet, for two reasons:

1. **It doesn’t sound like you.** The prose is clipped and aphoristic. Paragraphs are built from three- and four-word fragments, and nearly every one ends on a punchline. Your posts use medium-length sentences, unspaced em-dashes (29 in _The Golden Cage_; 4 here, spaced), contractions, and concrete numbers from your own life.
2. **The weight is in the wrong place.** About 1,200 words tell the story, and 3,350 words paraphrase the docs under 11 feature headings. The breaking point (“The flood”) is the heart of the post and gets 123 words. The architecture section alone gets 588.

“Must fix” below covers both: four factual or practical fixes (1–4), then voice, the flood, and the cut (5–7). Cut the feature tour to about 1,500 words and give the flood and the decision to build real scenes from your own reading. Then it’s a strong launch post at about 3,000–3,500 words.

**What I verified, and how:** I checked feature and technical claims directly against the `oss` docs (after a `git fetch` of `origin/oss` in the Hotaru repo). I checked the history claims (Google Reader, FeedBurner, Feedly, Reeder, Inoreader) against the sources listed in `BLOG-NOTES.md`, not against the source pages themselves. For Pi Durable, I fetched the Earendil post: it calls the harness experimental and mentions SQLite and JSONL storage, which matches the notes.

**Build:** `pnpm build` passes (exit 0, 127 pages). That build skips drafts (`getStaticPaths` filters `!data.draft`), so I also built a throwaway copy with `draft: false`. The page renders: all 8 images and the YouTube embed, no visible `IMAGE:` comments, and `[year?]` shows as literal text. The MDX also compiles on its own with `@mdx-js/mdx`.

---

## Must fix

### 1. Facts has two definitions, side by side

Line 107:

> **Facts:** the claims are the kind you can check, a primary source, a number, a name, release notes.

The image right below it (`hotaru-scores.webp`), its alt text, and the README all say **“Facts: true, but not urgent.”** `docs/scores.md` says “its claims are checkable.” A reader sees both within one screen. Pick one and align the text, the alt text, and (ideally) the README.

Replacement, if you keep the docs’ meaning:

> **Signal** is worth acting on. **Facts** means the claims can be checked—a primary source, a number, a name, release notes. **Hype** is marketing and the sludge around it.

Then change the alt text to match, or swap the slide for a cropped screenshot of the card bars.

### 2. The claim about checks being asked twice is wrong

Line 141:

> A scale that does not fit the item is asked twice.

Per `docs/checks.md`, **every** scale or choice check is asked twice: first whether the question fits, then the answer. Replacement:

> Every scale and every choice is asked twice: does the question fit this item at all, and if so, what’s the answer? A review of camera lenses is neither left nor right. When it’s less than 50 % likely that the question fits, the icon stays off—a fake neutral in the middle would be a lie with a colour on it.

### 3. The quick start stops before anyone can log in

Lines 265–271 copy the three commands from the README, but leave out the step after them: creating the first admin. Registration is off by default (`docs/accounts.md`: accounts come from the admin CLI), so a reader who follows the post gets a login page and no account. Add the README’s second block, or end with a pointer:

> Then create the first admin with the command in the [self-hosting guide](https://hotaru.rocks/docs/self-hosting/), and log in.

Also add the comment from the README to the `cp .env.example .env` line: `# set ORIGIN and BETTER_AUTH_SECRET`. The post mentions “two variables” in prose, but the code block is what people copy.

### 4. Release-morning link checks (not errors in the draft)

As of 3 December:

- `https://github.com/kogakure/hotaru` returns **404**. It is linked 3 times (lines 84, 266, 285).
- npm `@kogakure/hotaru` has only `0.0.0-bootstrap` and `0.0.0-stage`, both marked deprecated as placeholders. `npx @kogakure/hotaru` appears on lines 232 and 285.
- hotaru.rocks, the self-hosting docs page, the Chrome Web Store, Firefox Add-ons, the Pi Durable post and `disler/pi-durable-news-agent` all return 200.

Before you flip `draft`, open the repo URL logged out, and run `npx @kogakure/hotaru@0.1.0 --help` in a clean shell.

### 5. Voice: fragments and aphorisms instead of your cadence

This is the biggest edit, and it can’t be fixed line by line. The pattern:

- **Stacked fragments.** “RSS and Atom. YouTube channels. GitHub releases. A web page that has no feed. A JSON API. A single link, pasted.” and “Small lights in the dark.” Your posts use a fragment line once per section for emphasis (“Expensive. Durable. Increasingly boring.”), not in every paragraph.
- **A punchline after almost every paragraph.** “A rank I cannot explain to myself is a rank I don’t want.” “The fence stays.” “It can stay a few lines.” “A second replica would be a bug with a load balancer in front of it.” A few of these are good. Twenty of them read like a model performing a style.
- **Few em-dashes, stiff negations.** The draft has 4 em-dashes, all spaced (“ — ”); yours are unspaced and frequent. It also has 10 × “does not” and 12 × “is not” against 8 × “don’t”. You write “doesn’t”, “isn’t”, “I’ve”, and extend thoughts with dashes.
- **Too little of you in it.** The 2022 post has “817 sources”. _From Bookmark to Brain_ has “a budget €8 Hetzner VPS” and “26,000 reviews”. Here the personal numbers are hedged away (“about a thousand”) and the moments are generic.

Representative rewrites:

| Line | Draft | In your voice |
| --- | --- | --- |
| 12 | “I have used an RSS reader since at least 2005. The first one was Google Reader. The number of sources has only gone up. I follow about a thousand of them now.” | “I’ve read the web through an RSS reader since at least 2005—first in Google Reader, then in a long line of apps I paid for. In 2022 I followed 817 sources. Today it’s over a thousand.” |
| 14 | “No one can watch a thousand websites a day. I can’t. A reader can.” | Keep it. This is one of the fragment lines that works, and it works because it stands alone. |
| 18 | “The rest of this post is what happened when every reader I rented stopped being a reader, and what I built instead.” | “This is the story of how every reader I rented stopped being a reader—and why, after twenty years, I built my own.” |
| 71 | “It means firefly. Small lights in the dark. The mascot is an old man in a night-blue robe, with a paper lantern and a firefly in it. He drinks tea. He sits on a book. He is not in a hurry, which is the correct attitude toward a thousand feeds.” | “It means _firefly_—small lights in the dark, which is exactly what I want from a thousand feeds. The mascot is an old man in a night-blue robe who rides an open book through the night sky, holding a paper lantern in one hand and a cup of tea in the other. He’s never in a hurry. That’s the right attitude toward a feed reader.” |
| 88 | “RSS and Atom. YouTube channels. GitHub releases. A web page that has no feed. A JSON API. A single link, pasted. OPML in, OPML out. One stream.” | “Hotaru reads RSS and Atom, YouTube channels, GitHub releases, JSON APIs, and even web pages without a feed—and it puts them all into one stream. OPML goes in and out, so nobody is locked in, including me.” |
| 215 | “I have watched a loop spend money while the kettle boiled. The fence stays.” | “I’ve watched an agent loop burn through money while I was making tea. That’s why the budget stays, even for your own key.” |
| 251 | “A separate worker was the obvious picture, and it is the wrong one. … A second replica would be a bug with a load balancer in front of it.” | “[If true:] My first idea was a separate worker for the pipeline. That was wrong. SQLite wants one writer, Pi Durable wants one writer, and the live updates only work if one process counts them. So Hotaru is one SvelteKit process that serves the pages, the API, and the work—and it runs as exactly one replica.” |
| 283 | “I can read it, change it, and run it on the day the next landlord of my reading decides the format is bad for business.” | Keep the idea, and make it the decisive close the skill asks for: “Nobody can shut it down, raise its price, or turn it into a market-intelligence platform. If the next landlord decides RSS is bad for business, I don’t care anymore. I own the house.” |

### 6. The flood: the breaking point is too thin

“The flood” (lines 48–54) is the emotional reason the whole project exists, and it has 123 words of generic examples (“The same announcement, rewritten eight times”). Give it one real scene: a morning when you opened Inoreader, the unread count, how many items were generated filler, a specific kind of post you started to recognise. The style skill’s rant pattern applies here: a chronological buildup, then “I’ve reached a breaking point.” Target 300–400 words. Suggested opening:

> By [year] my unread count didn’t mean “new posts” anymore. It meant “new text.” [A real morning, a real number.] …

Also line 54, “as if it were 2009”: Google Reader was alive then, and nothing in the post links to 2009. Use a year that means something to you (2013, the year Reader died) or drop the clause.

### 7. Cut the feature tour from about 3,350 words to about 1,500

The 11 feature sections read like the docs in short sentences. The docs are linked, so the post only needs what made _you_ build it, each with one or two specifics. Suggested structure (16 H2s down to 11, with shorter sections):

| New section | Keep | Cut or move |
| --- | --- | --- |
| Intro + **Google tried to bury the format** | as is, shortened | the FeedBurner paragraph can shrink to 2 sentences |
| **The rented years** | Feedly irony (#8), Feedbin + Reeder, Inoreader limits | the line-32 meta-sentence |
| **The flood** | expanded (#6) | — |
| **A lantern, and a name** | video, Pi, name, mascot, license, links | — |
| **Three scores and a reason** | merge “The stream”, “Three scores”, “For you”: the scores, For you with “Why? +1.2”, the polling numbers in one sentence | the sort/bound/address detail, the half-life arithmetic, the 2,400-character detail |
| **Questions I actually have** | checks, shortened to the “Is this sponsored?” + camera-lens example | preview cost, the drop-answers rule |
| **It learns, and I can take it back** | votes, daily taste review, Undo, the agreement column | the exact ±5/±10/0.1 numbers (they’re in `docs/feedback.md`) |
| **Stories, claims, and an agent** | merge three sections: one card per story, the claim check that only cites what you follow (a strong anti-hallucination point), the agent that confirms before it deletes | the view-spec/schema detail, the 50-pin limit, the phone note |
| **What it costs** | the $10 budget, “reading continues when the budget runs out”, own key | the forecast/per-stage paragraph |
| **How to run it** | one paragraph on one container, the quick start (#3), clients in 3 sentences + the clients image | SQLite/Drizzle/`durable.db` detail, the pipeline stage list, Better Auth |
| **What stuck** | as is, plus the architecture lessons moved from the cut section | — |

The mute-rules paragraph (line 273) sits after the install block, under “One process, two databases, one container”, where it doesn’t belong. You call it “the one I use the most”. Move it into the stream or taste section, and connect it to the Inoreader cap from “The rented years”. That callback is good.

The architecture section has your best technical insight (“store a result before showing it”, “compute the rank when it’s read”). It is stated twice: once in the section, again in “What stuck”. Keep it once, in “What stuck”.

---

## Should fix

### 8. Line 32 sounds like source negotiation, not memory

> In that 2022 essay I wrote that I had been a customer since 2013, and that I had already switched to Feedbin the year before. The first half of that still matches what I remember: years of Feedly, as a reader.

This reads like the model reconciling its sources. Your 2022 essay gives you a much better line. You left Feedly because you “didn’t need the artificial intelligence features”. Four years later you built a reader whose core is AI. That irony is the most interesting turn in the story, and the draft doesn’t use it.

> After Google Reader closed in 2013, I moved to Feedly and stayed for eight years. In 2021 I switched to Feedbin—I [wrote back then](/writing/rss-news-feed/) that I didn’t need Feedly’s AI features. Remember that sentence. It will come back to bite me.

Then pay it off in “A lantern, and a name”: “So yes, the man who left Feedly for its AI built a reader that runs every item through a model. The difference is who the AI works for.”

### 9. Feedly: the price claim isn’t supported, and the real reason is better

Line 34:

> Prices climbed. The generous parts of the cheap plans shrank.

`BLOG-NOTES.md` couldn’t reconstruct a price history, and your own 2022 reason was different (AI features you didn’t need, a better price at Feedbin). The B2B shift is documented. Keep that and drop the unsupported specifics:

> Feedly changed under me. The company turned toward market and threat intelligence for companies—team plans now cost thousands of dollars a month. A security team may want that. I wanted to read blogs.

If you do remember specific price hikes, add them with the year. That’s your experience, and you can state it as such.

### 10. Reeder Classic: your memory and the public record disagree. Your call.

Line 42 currently follows the public record. It says Rizzi “has also said Classic is not discontinued.” You remember an announcement that the old app would stop being maintained. What’s on record: TechCrunch (23 Sep 2024) quotes Rizzi saying he isn’t discontinuing it. His help page says Classic “will, of course, continue to receive updates.” One secondary source reports a 5.6 update in September 2026. I haven’t overruled you on this. If you have a link to the announcement you remember, cite it. If not, a wording that is true either way:

> Rizzi says Classic isn’t going away, and it still gets updates. But the new app is where his energy goes, and I didn’t want to keep my reading in an app its own developer had renamed _Classic_.

Also on line 42: the 🙄 fits a grievance passage, and the skill allows it. But it’s the only emoji in a 4,700-word launch post, so keep it on purpose or not at all.

### 11. The decision to build needs your own link and a date

Lines 58–60 give both reasons in one breath. Two things are missing:

- **Your own earlier promise.** _A Design Engineer’s Guide to Agentic Coding_ ends with you planning to “look much deeper into the Pi agent to learn how to create custom workflows, extensions, and AI harnesses.” Link it. Hotaru is the payoff of that sentence.
- **Time and place.** The skill asks for anchors. The video went up on 19 October 2026, so “In October, I watched IndyDevDan …” is safe. Add how long the build took (in _Guide to Agentic Coding_ you wrote “six weeks … over 110 Beans tickets”). Numbers like that are what make your posts yours.

> In May I wrote that I wanted to [look much deeper into Pi](/writing/guide-to-agentic-coding/) and learn how to build my own harness. In October, IndyDevDan published a video in which he built a news agent on [Pi Durable](https://earendil.com/posts/pi-durable/), Earendil’s experimental harness for long-running agents. It sorted stories into hype, facts, and signal. [When you watched it, and when you started the repository.] [N weeks and N tickets later …]

Also call Pi Durable “experimental”, as the announcement does. Today the draft presents it as a finished product.

### 12. Routing: MyMind doesn’t get “the rest”

Line 198:

> Save to Raindrop, or star, and a long read or a video can go on to Reader, and the rest can go to MyMind.

By default (`docs/forwarding.md`), MyMind gets **everything**: long reads, videos, and quick reads. Both are configurable. Replacement:

> Save an item to Raindrop.io, and Hotaru sends long reads and videos on to Reader and everything to MyMind—the same routing my n8n flows did before.

Also line 196: “when I was piping a rented reader through n8n”. Name it. _From Bookmark to Brain_ already says it was Inoreader → n8n → Raindrop.io.

### 13. Image rhythm and the three portrait slides

The post has 8 images, 1 video and 6 placeholders: 15 visuals. Recent posts have 0–1. After the cuts in #7, aim for about 6–7.

- `hotaru-scores.webp`, `hotaru-cost.webp` and `hotaru-clients.webp` are 1080×1350 portrait social-carousel slides, with a visible “2 / 7”, “5 / 7”, “6 / 7” in the corner. At `size="wide"` they become very tall slides in the middle of the text. Crop the carousel index out, or don’t use them at `size="wide"`.
- `hotaru-cost.webp` and `hotaru-stats.webp` show the same $0.24-of-$10.00 tile and the same stat row. Keep one (stats is the real screen).
- Of the six placeholders, keep at most two: **Settings → Checks** (nothing else shows checks) and **a story page** (it shows the claim check). Drop the iPhone home screen, the TUI and the extension popup: `hotaru-clients.webp` already covers the clients. Drop Taste: the text explains it well enough.

Suggested order: mascot (after the name) → stream → checks screenshot → story page → agent → stats → clients. That is 7 images, spread over the sections.

---

## Nice to have

### 14. Frontmatter

- `draft: true` must become `false` (or be removed) on Friday. No other post has the field.
- `cover:` is missing. Every recent post except _From Bookmark to Brain_ has one. Most existing covers are 1500 px wide at about 16:10 (1500×937 or 1500×938), so export at that size, not 1600×1000: `cover: /assets/images/cover/hotaru-goes-open-source.webp`.
- `description` is good, but it starts with “I got tired of rented feed readers”. Your descriptions lead with the reader’s benefit or the thesis. An alternative: “Twenty years of RSS, four rented readers, and a flood of AI-generated posts later, I built my own: Hotaru, a self-hosted feed reader that scores every item for Signal, Facts and Hype. Today it’s open source.”
- Tags: `["ai", "personal", "software", "technology"]` are all in the vocabulary. Fine.

### 15. Headings

“Google tried to bury the format” and “The rented years” are strong. “A budget, with a number on it” and “The other doors” are vague. The skill asks for contrast-driven or alliterative sentence-case H2s, for example “Feeds, fireflies, and a lantern”, “A budget with teeth”, and “One server, many doors”.

### 16. Smaller factual nits

- Line 26 lists “the detailed analytics” among the FeedBurner features that went away. `BLOG-NOTES.md` cites email subscriptions and “most non-core features”. Check the Google post before you name analytics specifically.
- Line 261, “A test fails when a page walks around it”: I couldn’t find this in the public docs (`auth.md`, `api.md`, the architecture overview). Keep it if it’s true from the code, or cut it with the rest of that section.
- Line 177, “Every open client sees the same one, live”: true for the web app and the TUI. `hotaru send` (CLI) sends one message. Fine as written; it just reads broader than it is.
- Line 232: the docs say deleting, pausing and muting stay in “the web app and the CLI”, not only “the app”. Minor.
- The stats screenshot says “Days are counted in UTC”, while `docs/stories.md` and `docs/costs.md` use the reader’s time zone. The post doesn’t claim anything about it, so this only matters if a sharp reader compares them. `BLOG-NOTES.md` already flags it.

### 17. Privacy

The draft is clean. There’s no hosted instance URL, no personal feeds, emails, names or invite/signup mention, and the exact source count stays hidden behind “about a thousand”. I looked at all eight images: they show demo sources only. The only account label is “Log out dev”, which is already public in the README. The agent screenshot lists three IndyDevDan video titles, which are public.

`BLOG-NOTES.md` itself mentions the friends-and-family signup and the Inoreader export date. It’s committed on this branch, so remove it (and this review) before the branch merges to `master`.

---

---

## Cover ideas

The five prompts are well specified: no-text guards, palette, and a consistent mascot description. But they share two weaknesses:

1. **They’re all about the flood, and none is about going open source.** The cover should sell Friday’s event, not the problem from 2025.
2. **Prompt 2 almost repeats `hotaru-mascot.webp`**, which already sits in the post (the book in the sky, tea, lantern). The cover and the first image would look the same.

Notes per prompt:

- **1. The flood:** the strongest for drama. The low angle and doorway give a clear silhouette. Keep it as the fallback.
- **2. Tea, while the hype breaks:** drop it, it duplicates the mascot image.
- **3. Sorting the night insects:** the clearest metaphor for what Hotaru does, but quiet. It isn’t cinematic or dramatic.
- **4. One small crate:** muddled. A crate, a rooftop, tea, a storm and a skyline compete for attention.
- **5. The unread mountain:** the funniest idea, but “an empty badge disc stuck in the mountain” and “stamping with the lantern” won’t read without text. Generators will also try to put a number on the badge.

Technical:

- **Mascot consistency needs the reference image.** Attach `brand/source/landscape.webp` (on `oss`) as an image reference or style reference. A description alone drifts. `hotaru-clients.webp` already shows a different outfit (hakama, sandals) from the landscape art.
- Export at **1500×938**, like most existing covers. Keep the mascot and the main action in the middle 70 %, in case a card view crops the edges.

### A better idea: “Opening the lantern”

This ties the cover to the event: open source means letting the fireflies out.

```text
Cinematic 16:10 illustration, no text, no letters, no numbers, no logo. Warm Ghibli-like watercolour, use the attached Hotaru reference for the character. On a grassy hilltop at night, Hotaru—the small cheerful old man with round glasses, rosy cheeks, white bushy moustache and wispy white hair, in a night-blue robe with a thin gold hem—has just opened the little door of his paper lantern. A river of glowing yellow fireflies pours out and streams down into a dark valley, where hundreds of tiny house windows light up one by one as the fireflies arrive. On the far side of the valley, a towering grey wave of blank, identical paper pages stalls and darkens where the firefly light touches it. Hotaru leans back in surprise, eyebrows up, because one firefly has landed on the tip of his nose. Dramatic wide low-angle composition, deep indigo sky, firefly yellow as the only warm light, soft paper grain, funny and triumphant. No writing anywhere.
```

### Alternative: “Moving day”

This plays on your “rented readers” and “next landlord” thread.

```text
Cinematic 16:10 illustration, no text, no letters, no logo. Warm Ghibli-like watercolour, use the attached Hotaru reference for the character. Night. Hotaru, the small old man with round glasses, white moustache and wispy hair in a night-blue robe with a gold hem, cheerfully pulls a tiny wooden handcart away from an enormous cold glass-and-steel tower. On the cart: a small wooden house with one warm lit window, a stack of books, a teapot. His firefly lantern swings from a pole on the cart. Behind him, grey paper pages spill out of every window of the tower like a slow flood, and a few fireflies follow him like loyal pets. Dramatic perspective with the tower looming, Hotaru tiny and delighted in the foreground. Deep night blue, firefly yellow, gentle humour. No signs, no writing.
```

---

## Only you can fill in

- **`[year?]` (line 44):** the year you left Feedbin and Reeder. My guess is **2024**: the new Reeder shipped in September 2024, and “about two years” of Inoreader ends about now. _From Bookmark to Brain_ (April 2026) already mentions Inoreader. Confirm it. - ANSWER: I left probably in 2025, but had a year of subscription left. I closed my Feedbin account in May 2026.
- **Reeder Classic:** the announcement you remember, with a link, or a choice of the neutral wording (#10). ANSWER: It was probably the official blog post of the author. I even subscribed to his new Reeder for a year, but just couldn't get used to it and stopped using it after a few weeks.
- **Feedly:** whether you remember specific price increases, with years (#9). ANSWER: I remember, they moved more and more features behind a higher tier and I even upgraded and payed 12-14 € per months at some time.
- **The flood:** one real morning, with a real unread count and a kind of generated post you learned to recognise (#6). ANSWER: I can give that tomorrow.
- **The build:** when you started (the video is from 19 Oct 2026), how many weeks it took, and how many tickets or commits (#11). ANSWER: What video? How long the project took can be probably seen in Linears project.
- **Your current source count:** an exact number, as in 2022 (“817”), or keep “about a thousand”. ANSWER: A thousand is fine.
- **Inoreader’s iPad/iPhone app:** one concrete annoyance instead of “I was never really happy there”. ANSWER: Its badly build, its native but not Apple Design, but at the same time not original and good usability like Reeder. It looks cheap and feels bad. The only view I could use was the tile view; it was okay. But it was a huge backstep to Reeders experience.
- **Screenshots to take** (demo account, dark mode, 2×; no hostname, no real subscriptions): ANSWER: I can do this
  - Settings → Checks: a scale check with its preview on the ten newest items.
  - A story page: first report, two later sources marked same link or same story, and the claim check.
  - Optional, only if you keep those sections: Settings → Taste, the iPhone home screen with badge and push, the TUI, the extension popup.
- **Image crops:** remove the “2 / 7”, “5 / 7”, “6 / 7” index from the three slides, or replace them.
- **Cover:** pick a prompt, generate it with the mascot reference, export it at 1500×938, and set `cover:`.
- **Friday morning:**
  - Make the GitHub repo public.
  - Publish npm 0.1.0, and check that `npx @kogakure/hotaru@0.1.0 --help` works.
  - Set `draft: false`.
  - Remove `BLOG-NOTES.md` and `BLOG-REVIEW.md` before you merge.
