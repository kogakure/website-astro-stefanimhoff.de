# Notes for “Hotaru goes open source”

Not part of the post. Research, sources, gaps, and cover prompts for the draft at `src/content/writing/2026/hotaru-goes-open-source.mdx`. Publish date in frontmatter: 2026-12-04. The post is `draft: true`, so it is left out of the writing index and of the static paths.

## What the draft asserts, and where it comes from

### Personal timeline

Used only what was asked, plus the published 2022 essay where it already states a year.

- RSS since at least 2005, first reader Google Reader. No finer personal date.
- The 2022 post says, in the author’s own words: Feedly since 2013, and a switch to Feedbin “last year” (the post is dated 2022-11-05, so that means 2021). The draft quotes that essay instead of inventing a memory. Source: `src/content/writing/2022/rss-news-feed.mdx` and <https://www.stefanimhoff.de/writing/rss-news-feed/>.
- Feedbin plus Reeder on Mac and iOS “for years” after that. No end year. The draft has `[year?]` for leaving both.
- Inoreader for about two years. No start year written.
- Building Hotaru: after the IndyDevDan video, in order to learn Pi Durable. No personal start date. The video’s public date is 19 October 2026, so “this autumn” would be fair, and the draft avoids even that.

### Google, Feedly, Feedbin, Reeder, Inoreader

- **FeedBurner acquisition.** Announced 1 June 2007. Terms not disclosed. Contemporary reports (TechCrunch, via CNET and Wired) put a rumoured price around $100 million. The draft does not use the rumour.
  - Reuters, 1 June 2007: <https://www.reuters.com/article/markets/google-acquires-web-media-distributor-feedburner-idUSN01350372/>
  - InfoWorld, 1 June 2007 (deal described as closed): <https://www.infoworld.com/article/2202253/google-buys-feedburner-to-boost-rss-services.html>
  - CNET, 1 June 2007: <https://www.cnet.com/tech/tech-industry/google-buys-rss-company-feedburner/>
  - Wired, 1 June 2007: <https://www.wired.com/2007/06/google-confirms/>
- **Google Reader.** Launched 2005. Shutdown announced 13 March 2013, for 1 July 2013. Google’s stated reasons: declining usage, and focus on fewer products. The draft’s line that RSS is awkward to meter is the author’s reading, not a sentence from the announcement. Users at the time said the same in public.
  - CNET, 13 March 2013: <https://www.cnet.com/tech/services-and-software/google-closes-the-book-on-reader-announces-july-1-sunset/>
  - Google’s post, quoted there and by TechCrunch: <https://techcrunch.com/2013/03/13/rip-google-reader/>
  - Ars Technica: <https://arstechnica.com/information-technology/2013/03/google-announces-readers-imminent-demise/>
- **FeedBurner maintenance.** Announced 14 April 2021 on the Google Search Central blog. From July 2021: feeds keep being served, new feeds can still be burned, email subscriptions and most non-core features go away. “Maintenance mode” is the wording in the follow-up coverage of that post.
  - <https://developers.google.com/search/blog/2021/04/changes-to-feedburner>
  - Liliputing, 25 June 2021: <https://liliputing.com/feedburner-goes-into-maintenance-mode-in-july-update-your-email-or-rss-subscriptions/>
- **Feedly’s shift toward companies.** The draft says prices climbed and cheap-plan limits shrank. That is the author’s experience. I did **not** reconstruct a year-by-year price history, so the essay does not quote old Pro prices.
  - A Feedly design page, as reported by HowPremium (checked against feedly.com, 28 Sep 2026), says the company was founded in 2008 and moved toward B2B and AI in 2016: <https://howpremium.com/plans/feedly/>
  - Team / market-intelligence list prices reported from feedly.com in November 2026: Standard $1,600/month and Advanced $2,400/month, billed annually. Same figures on PulseSignal (read 17 Nov 2026, rechecked 28 Nov) and HowPremium. I could not load Feedly’s own pricing page in this session, so the draft says “thousands of dollars a month” and does not print $1,600 / $2,400.
    - <https://getpulsesignal.com/pricing/feedly>
    - <https://howpremium.com/plans/feedly/>
    - Threat-intelligence plans are “on request”: <https://feedly.com/threat-intelligence/pricing>
  - Personal Pro still exists in 2026 roundups (on the order of $6–8 a month, or about $72 a year). Sources disagree on the exact current sticker, so the essay does not quote one.
    - Feedly’s own billing doc, last updated 21 Oct 2024, still shows an older Pro pair of $7/month and $65/year: <https://docs.feedly.com/article/50-i-want-to-switch-to-yearly-monthly-billing>
    - Readless, claiming the official page on 25 Nov 2026: Pro $72/year or $8 monthly; Pro+ first year $99, list $144: <https://www.readless.app/blog/feedly-pro-pricing-vs-readless-2026>
- **Reeder.** The memory that Classic “would stop being maintained” does **not** match what Silvio Rizzi published. The draft follows the public record and keeps the objection to position-based reading.
  - 3 Sep 2024: Reeder 5 renamed Reeder Classic ahead of the new app (MacGeneration): <https://www.macg.co/logiciels/2024/09/reeder-5-devient-reeder-classic-pour-faire-place-au-nouveau-reeder-qui-nest-plus-vraiment-un-lecteur-de-flux-rss-145747>
  - TechCrunch, 23 Sep 2024: new Reeder drops the unread count; Classic kept under the new name; Rizzi told them he was not discontinuing the old app: <https://techcrunch.com/2024/09/23/the-new-reeder-app-is-built-for-rss-youtube-reddit-mastodon-and-more/>
  - Rizzi’s help page: Classic “is not being discontinued,” stays a one-time purchase, and “will, of course, continue to receive updates.” New app is a subscription. At the time of that page the price he names is $1/month or $10/year. Later App Store roundups show $1.99/month or $14.99/year. The draft does not quote a price.
    - <https://reederapp.com/help/>
  - New Reeder syncs a timeline position through iCloud and does not plan third-party sync (Feedbin, Feedly, Inoreader), because it does not track read/unread. Secondary write-up of his FAQ: <https://www.readless.app/blog/reeder-vs-feedly-2026>
  - Classic was still being updated in 2026. A Feeder.co roundup says 5.6 on 25 Sep 2026. I did not open the App Store release notes myself.
- **Inoreader limits.** Current Pro, from Inoreader’s own help, updated 30 Oct 2026:
  - 50 filters per account, content and duplicate filters sharing the pool. Disabled filters still count. More in steps of 10, up to 120, as a paid add-on. Free includes none.
    - <https://www.inoreader.com/help/pro/filters/how-many-filters-are-included-in-pro-plans>
  - Before 7 Apr 2026 the split was 30 content filters and 10 duplicate filters. The combined pool of 50 is newer than most of a two-year subscription.
    - <https://www.inoreader.com/blog/2026/04/new-combined-filter-quotas.html>
  - 30 rules on Pro, more as an add-on.
    - <https://www.inoreader.com/features/rules>
  - The “bad native iPad/iOS app” line is the author’s experience. I did not pull App Store ratings.

### Pi Durable and the video

- IndyDevDan, “My Jev Pi Durable Agent CURATES News: HYPE, FACT, or SIGNAL,” YouTube `OLqP8jxJ0Wc`, published 19 October 2026, about 22 minutes. The description points at <https://github.com/disler/pi-durable-news-agent>. Hotaru’s public README credits that repo for ranking stories as Hype, Facts and Signal.
  - <https://www.youtube.com/watch?v=OLqP8jxJ0Wc>
- Pi Durable: Earendil’s experimental harness for long-running agents. SQLite, memory and JSONL storage. It does not replace the Pi coding agent. Announcement: <https://earendil.com/posts/pi-durable/>. The page date I saw in search (27 Nov 2026) may be a crawl date. The draft links the post and does not date it.
- Pi itself is Mario Zechner’s harness; Earendil (Armin Ronacher, Colin Daymond Hanna) acquired the project. Not needed in the essay. <https://earendil.com/posts/announcing-pi-and-lefos/>

### Hotaru, from `origin/oss` only

Read with `git show origin/oss:…` in `/Users/stefanimhoff/Code/personal/hotaru`. The working tree was not used for product facts. Version 0.1.0 and AGPL-3.0-or-later are the README badge and `LICENSE`. Name and artwork are excluded: `TRADEMARKS.md`, stated in the README.

Docs used:

- `README.md` — feature list, clients, quick start, credits
- `docs/architecture/overview.md` — one SvelteKit/Node process, two SQLite files, clients don’t run work
- `docs/deployment.md`, `docs/self-hosting.md` — one container, ~1 GB RAM running, ~2 GB building, `ORIGIN`, `BETTER_AUTH_SECRET`, Compose
- `docs/scheduler.md` — adaptive polling, 15 minutes to a week, hibernate after 90 days, the 3,600 vs 24,500 figure
- `docs/scores.md`, `docs/ranking.md`, `docs/checks.md`, `docs/feedback.md`
- `docs/stories.md`, `docs/research.md` — claim checks are bounded (other items already in the stream, a few automatic runs a day, twenty a day if you ask)
- `docs/pipeline.md`, `docs/costs.md`, `docs/chat.md`, `docs/views.md`, `docs/agents.md`
- `docs/cli.md`, `docs/tui.md`, `docs/extension.md`, `docs/notifications.md`
- `docs/forwarding.md`, `docs/filters.md`, `docs/rules.md` — 200 mute rules and 200 action rules
- `docs/stream.md` — votes

The 3,600 / 24,500 fetch figures in the essay are the public measurement “with the 1,021 sources from the Inoreader export on 2026-11-12” in `docs/scheduler.md`. The draft says “about a thousand sources” and does not mention the export or the date.

Models, as the docs name them, not as I inferred them:

- Gate and scores: jev, one call, first 2,400 characters. Fallback GPT-6 Luna, whole levels 0 / 33 / 67 / 100.
- Summaries: `openai/gpt-6-luna`, fallback `deepseek/deepseek-v4.1-flash` (the sample in `docs/costs.md`).
- Chat default: `anthropic/claude-haiku-5.5`, override `CHAT_MODEL`.
- jev’s documented list price in `docs/checks.md` is $0.042 per million input tokens. Left out of the essay. I did not find an independent jev product page in this pass.

Claim-check behaviour is easy to oversell. The README says “a claim check.” `docs/research.md` is narrower: no live web lookup, only up to four other items you already follow, automatic only for a top-of-For-you item that is already in a multi-source story, at most a few automatic checks a day, twenty a day including manual ones. The essay follows the narrower doc. The displayed Signal/Facts/Hype numbers are not rewritten; the Facts _part of the rank_ moves, up to +0.3 or down to −0.6.

Budget: default $10, target from the docs “under 10 €” and expected spend “$1–5.50.” The essay says “a few dollars, and under €10” and does not present the $0.24 in the screenshot as a real bill. Those screenshots are the public demo (`docs/images/readme/` on `oss`, plus the launch slides).

Registration and invites are not in the essay. The docs say registration is off until an admin turns it on. Friends-and-family signup for any hosted instance stays out.

### Images in the post

Public, copied into `public/assets/images/posts/`:

| File                  | From                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------- |
| `hotaru-mascot.webp`  | `brand/source/landscape.webp` on `oss`                                                |
| `hotaru-stream.webp`  | `docs/images/readme/stream-night.webp`                                                |
| `hotaru-ranking.webp` | `docs/images/readme/settings-ranking.webp`                                            |
| `hotaru-agent.webp`   | `docs/images/readme/agent-view.webp`                                                  |
| `hotaru-stats.webp`   | `docs/images/readme/stats-night.webp`                                                 |
| `hotaru-scores.webp`  | `~/Pictures/hotaru-launch/reddit/gallery/02-scores.png`, converted with `cwebp -q 82` |
| `hotaru-cost.webp`    | same folder, `05-cost.png`                                                            |
| `hotaru-clients.webp` | same folder, `06-clients.png`                                                         |

The README screenshots include a sidebar label “Log out dev.” That label is already in the public README. No hostname, email, or private feed list. The launch slides are composed from those public shots and the site’s demo copy (`~/Pictures/hotaru-launch/SPECS.md`); they carry a carousel index (“2 / 7”), which is why the captions don’t pretend they are raw product screens.

The stats screenshot says “Days are counted in UTC.” `docs/costs.md` says the budget month uses the reader’s time zone. The essay follows the costs doc for the budget and does not claim the stats charts use that zone. Worth a look before publish, in case the screenshot is older than the doc.

No cover is set. `cover` is optional in the writing schema. Pick one, export 16:10, and set `cover: /assets/images/cover/hotaru-goes-open-source.webp`.

## Placeholders and blanks to fill

In the post:

- `[year?]` — the year he left Feedbin and Reeder.
- `{/* IMAGE: Settings → Checks … */}`
- `{/* IMAGE: Settings → Taste … */}`
- `{/* IMAGE: a story page … */}`
- `{/* IMAGE: an iPhone home screen … */}`
- `{/* IMAGE: hotaru tui … */}`
- `{/* IMAGE: the extension popup … */}`

This site’s MDX rejects HTML comments (`<!-- -->` breaks the build: “to create a comment in MDX, use `{/* text */}`”). The placeholders are MDX comments, `{/* IMAGE: … */}`, which also do not render. Search for `IMAGE:` to find them.

Not verified, and left as the author’s view:

- That Feedly’s personal prices “climbed” and that the cheap limits “shrank,” as a dated sequence. The direction of the company is documented. The personal price history is not, in this pass.
- Feedbin’s pace and the feel of its web UI.
- The quality of Inoreader’s native iPad/iOS app.
- The exact day he watched the IndyDevDan video, and the day he started the repo.
- Pi Durable’s announcement date, if someone wants it in the essay.
- Current Feedly personal sticker price (sources disagree).
- Reeder Classic 5.6 on 25 Sep 2026 (one secondary source; not the App Store page).
- Whether jev’s $0.042 / million figure is still the OpenRouter list price on publish day. It is what Hotaru’s docs say.

Store links, as given, not re-fetched in a browser:

- <https://chromewebstore.google.com/detail/hotaru/kgkepekhehnlmlbjgggobfjgcnoffham>
- <https://addons.mozilla.org/firefox/addon/hotaru_feeds/>
- <https://www.npmjs.com/package/@kogakure/hotaru> is what `docs/cli.md` points at for `npx @kogakure/hotaru`. I did not confirm the package is public yet. If the publish and this post go out together, check npm before the morning.

## Cover ideas

Not part of the post. 16:10 covers, 1600×1000, no text in the image. Match the mascot in `brand/source/landscape.webp`: a small cheerful old man, round face, rosy cheeks, closed smiling eyes, round glasses, white bushy moustache and eyebrows, wispy white hair, night-blue robe with a thin gold hem, paper lantern with a firefly mark, warm Ghibli-like watercolour, deep night blue and firefly yellow.

### 1. The flood

Hotaru braces in a doorway and holds the lantern up as a waist-high flood of identical printed articles tries to push into a quiet reading room.

```text
Cinematic 16:10 illustration, 1600×1000, no text, no letters, no logo. Warm Ghibli-like watercolour. A small cheerful old man, Hotaru, with a round face, rosy cheeks, closed smiling eyes, round glasses, a white bushy moustache, wispy white hair, and a night-blue robe with a thin gold hem, stands braced in a wooden doorway. He holds a glowing paper lantern, a firefly silhouette cut into its side, and the lantern light is the only thing holding back a comic flood of identical blank newspaper pages pouring down a staircase toward him. The pages are grey and endless; a few real fireflies glow yellow in the lantern light, calm and funny rather than frightening. Deep night-blue shadows, firefly yellow highlights, soft paper texture, dramatic low angle, no text.
```

### 2. Tea, while the hype breaks

He sits on the open book in the night sky, tea in hand, and a wave of shouting headlines breaks around the lantern like water around a stone.

```text
Cinematic 16:10 illustration, 1600×1000, no text, no letters, no logo. Warm Ghibli-like watercolour. Hotaru, a small old man with round glasses, a white bushy moustache, wispy white hair, rosy cheeks and a night-blue robe with gold trim, sits cross-legged on a giant open book flying through a deep indigo sky. He sips tea from a small cup, eyes closed, unbothered. In his other hand a paper lantern with a firefly mark glows warm yellow. A huge curling wave made of blank newspaper pages and grey paper boats crashes around the book and splits on the lantern light, while real fireflies drift through the spray. Dramatic, funny, calm at the centre. Star field, soft pigment, no text.
```

### 3. Sorting the night insects

On a wooden desk he sorts glowing fireflies from drab grey moths, the lantern used as a lamp over two little piles.

```text
Cinematic 16:10 illustration, 1600×1000, no text, no letters, no logo. Warm Ghibli-like watercolour, close and theatrical. Hotaru, the small old man in a night-blue robe with a gold hem, round glasses, white moustache and wispy hair, leans over a dark wooden desk at night. His paper lantern, firefly mark on the shade, hangs low and lights two piles: on the left, a handful of plump glowing yellow fireflies resting on a blank card; on the right, a fussing cloud of plain grey moths he is gently waving away with a folded blank paper fan. His expression is patient and amused. Deep blue room, one pool of firefly yellow, visible watercolour grain, no text anywhere, no writing on the cards.
```

### 4. One small crate in the storm

He perches on a single wooden crate while a storm of loose pages orbits a distant city of glass towers, the lantern the only light he trusts.

```text
Cinematic 16:10 illustration, 1600×1000, no text, no letters, no logo. Warm Ghibli-like watercolour. A windswept night rooftop. Hotaru, small and cheerful, night-blue robe, round glasses, white bushy moustache, wispy white hair, sits on one humble wooden crate tied with rope, as if the whole library fits inside it. He raises a glowing paper lantern with a firefly on it. Around him a storm of blank pages whirls toward a far-off skyline of cold glass towers. A few fireflies orbit the crate like tame stars. Dramatic wide sky, deep night blue, firefly yellow, funny because he is having tea in the middle of the gale, cup balanced on the crate. No signs, no text.
```

### 5. The unread mountain

A mountain of blank papers wears a giant empty badge shape; he stamps the nearest sheet with the lantern’s light and looks terribly pleased.

```text
Cinematic 16:10 illustration, 1600×1000, no text, no letters, no numerals, no logo. Warm Ghibli-like watercolour. Hotaru, the old man in the night-blue robe with gold trim, round glasses, rosy cheeks, white moustache and wild wispy hair, stands at the foot of a ridiculous mountain of blank paper sheets in a night garden. An enormous empty circular badge, like a smooth stone disc with no marking, is stuck in the mountainside. He presses his glowing firefly lantern against the nearest sheet as if it were a stamp, eyes squeezed shut in delight, one foot lifted. Fireflies laugh in the air around him. Deep indigo night, warm lantern yellow, soft Ghibli pigment, dramatic and silly, absolutely no text, no numbers, no letters.
```

### 1b. The news tsunami (variations of 1)

```text
Cinematic 16:10 illustration, 1600×1000, no text, no letters, no logo. Warm Ghibli-like watercolour in the spirit of Hokusai's Great Wave. On a small wooden jetty at night stands Hotaru, a small cheerful old man with a round face, rosy cheeks, closed smiling eyes, round glasses, a white bushy moustache, wispy white hair and a night-blue robe with a thin gold hem. Behind and above him rises a towering typhoon wave, ten times his height, made entirely of churning blank newspaper pages, magazine sheets and paper scraps, its crest curling into claw-like spray of flying paper. He holds up a glowing paper lantern with a firefly silhouette cut into its shade, and the wave bends and parts around the warm light as if hitting an invisible wall. A few real fireflies glow calmly inside the lantern's halo. Dramatic low angle, storm clouds, deep night blue, firefly yellow, the scale is epic but his calm smile makes it funny. No text, no writing on the pages.
```

```text
Cinematic 16:10 illustration, 1600×1000, no text, no letters, no logo. Warm Ghibli-like watercolour, epic disaster-movie composition. A coastal hill at night during a typhoon: a colossal tsunami of paper, thousands of blank pages, folded leaflets and paper boats, rushes in from the sea toward a lone little figure. Hotaru, the small old man in a night-blue robe with a gold hem, round glasses, white bushy moustache and wild wispy hair whipped by the wind, plants his sandals on the rock, one hand holding his tea cup, the other raising a glowing paper lantern with a firefly mark. A cone of warm yellow light cuts a calm, clear path through the roaring paper wall, and inside it fireflies float peacefully. Rain streaks, flying paper, deep indigo and stormy teal, firefly yellow at the centre. Dramatic and funny. No text anywhere, no letters on the paper.
```

### 4b. One small crate, old village (variations of 4)

```text
Cinematic 16:10 illustration, 1600×1000, no text, no letters, no signs, no logo. Warm Ghibli-like watercolour. A windy autumn night on a grassy hillside above an idyllic old Japanese village: wooden houses with dark tiled roofs, a small shrine with a red torii, terraced rice fields, a river with a stone bridge, warm lights in paper windows. Hotaru, a small cheerful old man with round glasses, rosy cheeks, a white bushy moustache, wispy white hair and a night-blue robe with a thin gold hem, sits on one humble wooden crate tied with rope, as if his whole library fits inside it, his tea cup balanced on the lid. A swirling storm of blank pages spirals across the sky above the village, but he raises a glowing paper lantern with a firefly mark and the pages curve away from him. Fireflies orbit the crate like tame stars. Wide sky, deep night blue, firefly yellow, cosy and dramatic at once. No text, no signs.
```

```text
Cinematic 16:10 illustration, 1600×1000, no text, no letters, no signs, no logo. Warm Ghibli-like watercolour, like a small seaside town from a Ghibli film. Night, stormy but warm: on the stone steps above a little harbour town with crooked wooden houses, laundry lines, lanterns and a tiny train crossing a bridge, Hotaru, the small old man in a night-blue robe with gold trim, round glasses, white moustache and wind-blown wispy hair, sits on a single wooden crate tied with rope. A gale of loose blank pages and paper scraps blows in from the sea and swirls over the rooftops; he holds up his glowing firefly lantern, cheerful and unbothered, a cup of tea in the other hand. A few fireflies circle him; the town's windows glow the same warm yellow as his lantern. Deep night blue, firefly yellow, funny and cinematic. No text, no signs, no writing anywhere.
```
