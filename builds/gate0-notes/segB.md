# Gate 0, Segment B: comedy podcast sponsor sources (desk research, 2026-12-20)

Method: WebSearch only. The session's network blocks itunes.apple.com and rss.applemarketingtools.com (WebFetch DNS failure; curl got a proxy 403), so I could not fetch any endpoint, robots.txt or RSS feed directly. Every fact below comes from search results and is cited. Facts I could not see on a primary page are marked "unconfirmed (checked: URL)". The shared web-search budget ran out near the end, so a few items stay open (listed at the bottom). I recorded no personal names, emails or phones.

**Network note for the main session:** collection will need these hosts allowed: itunes.apple.com, rss.applemarketingtools.com, podcastcharts.byspotify.com, api.podcastindex.org, the RSS hosts (feeds.megaphone.fm, rss.art19.com, feeds.simplecast.com, feeds.acast.com, omnycontent.com, feeds.libsyn.com and others), plus whichever paid vendor is chosen.

---

## 1. Apple Podcasts charts (Comedy = genre 1303)

- **Legacy iTunes RSS chart:** `https://itunes.apple.com/us/rss/toppodcasts/limit=200/genre=1303/json` (an `explicit=true` variant also exists). This URL pattern appears in developer gists, and third-party chart scrapers describe it as Apple's public, keyless chart RSS with up to about 200 entries per storefront and genre. Sources: https://gist.github.com/prendio2/422795965eab42aca0d8bc917c7213d1 and https://apify.com/straightforward_hydra/apple-podcasts-charts-tracker.md
  - **Status: unconfirmed.** I could not fetch it from here (checked: https://itunes.apple.com/us/rss/toppodcasts/limit=200/genre=1303/json). Apple developer forum threads report that older RSS endpoints have broken at times: https://developer.apple.com/forums/thread/676316
  - Entries carry the Apple ID (`im:id`), the name and the artist. They do not carry the feed URL, so a lookup call is needed for that.
- **Apple RSS Generator (marketing tools v2):** `rss.applemarketingtools.com/api/v2/us/podcasts/top/{n}/podcasts.json`. A developer note in search results says v2 covers overall charts only and has **no genre selector**, so it cannot return a comedy chart. Unconfirmed (checked: https://rss.applemarketingtools.com/api/v2/us/podcasts/top/100/podcasts.json, blocked). Apple's help page says its charts show the top 100: https://podcasters.apple.com/support/3146-apple-podcasts-charts
- **iTunes Search/Lookup API:** `itunes.apple.com/lookup?id=<id>` and `search?media=podcast` return `feedUrl`, `collectionId` and genres. Apple's archived documentation gives a limit of **about 20 calls per minute (subject to change)**. It needs no key, and throttling shows up as 403 responses. Sources: https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/Searching.html and https://developer.apple.com/forums/thread/66399
  - Practical point: lookup takes up to 200 comma-separated IDs per call. If that holds, 200 shows need only 1 to 10 calls. This batch limit is unconfirmed here.
- **Terms:** Apple's archived Search API documentation asks large sites to cache results. I could not see the current Apple Media Services or marketing-tools terms (search budget ran out). Unconfirmed (checked: https://performance-partners.apple.com/search-api).
- **Verdict:** If the legacy chart still works, it is the best free chart source: one call gets up to 200 comedy shows, and 1 to 10 lookup calls get their feed URLs. If it is dead, use the Podcast Index category list or Apple's genre web page https://podcasts.apple.com/us/genre/1303 as a fallback (check its robots.txt first).

## 2. Spotify charts, Podcast Index, Chartable, Edison, Podtrac

- **Spotify (podcastcharts.byspotify.com):** I found **no documented public JSON.** Third-party scrapers read the page's internal data. Genre charts, including `comedy`, return **50 rows**. Source: https://apify.com/automation-lab/spotify-podcast-charts-scraper.md
  - **Terms:** Spotify's User Guidelines prohibit crawling or scraping "by automated means (including bots, scrapers, and spiders)". This clause was seen on the kr-en copy, and other regional copies were truncated in search results: https://www.spotify.com/kr-en/legal/user-guidelines/
  - robots.txt for podcastcharts.byspotify.com is unconfirmed (could not fetch).
  - **Verdict:** collect the US comedy top 50 by hand: one visit, show names typed or copied. No automated scraping.
- **Podcast Index API:** free. Each user needs their own key and secret from api.podcastindex.org, and requests must carry a real User-Agent. Endpoints include `/podcasts/trending` (filterable by language and category), `/categories/list`, `/podcasts/byfeedurl` and `/podcasts/byitunesid`, so it returns feed URLs. Sources: https://github.com/jamescridland/docs-api and https://jentic.com/apis/podcastindex.org/main
  - Rate limits are described as "no rate limits, no paid tiers" by one source. The OpenAPI spec does not state any, so this is unconfirmed.
  - **Verdict:** good free source for feed URLs and a "trending comedy" list. It needs a free key, which only the user can register.
- **Chartable:** **confirmed shut down on 12 Dec 2024** (Spotify announced the closure on 27 Sep 2024). Sources: https://help.simplecast.com/hc/en-us/articles/23468148573469 and https://rainnews.com/spotify-sunsets-podcast-attribution-pioneer-chartable/
- **Edison Podcast Metrics Top 50 (quarterly):** a public list, ranked by reach among weekly listeners aged 13+. Q3 2026 is out (Rogan #1, Dumb Blonde up to #17, Smosh Reads Reddit Stories new). Sources: https://www.edisonresearch.com/tag/podcast-rankings/ and https://www.playpodcast.net/edison-top-50-podcasts-q3-2026/
  - **Use:** a size-tier flag. Roughly 10 to 15 comedy shows appear in it.
- **Podtrac:** publishes monthly rankings of US publishers and networks, plus a top US podcasts list, publicly. Sources: https://analytics.podtrac.com/podcast-publisher-rankings and https://analytics.podtrac.com/blog/2026/6/6/may-2026-top-podcasts-publishers-and-networks
  - **Use:** network-level size tier only.
- **Podscribe:** also publishes monthly top publishers and **top advertisers** (see item 6). Source: https://podscribe.com/top-publishers

## 3. RSS sponsor-detection method: hit-rate check

I could not fetch any RSS feed (network blocked). I checked show-note text through search snippets from Apple, Audible, Podbean and Pocket Casts mirrors, which republish the RSS description. I recorded only the show, whether sponsors appear, and example brands.

| Show (host platform) | Sponsors named in episode descriptions? | Example brands seen | Evidence |
|---|---|---|---|
| This Past Weekend w/ Theo Von | **Yes**, with code THEO and vanity URLs | Good Ranchers, ShipStation, Jolie, ARMRA | https://apx-security-us.audible.com/podcast/This-Past-Weekend-w-Theo-Von/episodes/B08K56P12F |
| Bad Friends | **Yes**, with code BADFRIENDS on most reads | Ka'Chava, BlueChew, DraftKings (betting, exclude), Superpower, Displate, Manscaped, Factor, Talkspace | https://www.podbean.com/media/share/dir-kv87c-263f9a93 |
| 2 Bears, 1 Cave (YMH Studios) | **Yes**, codes BEARS and BEARS20 | BlueChew, Chubbies, IndaCloud, American Dew | https://www.podbean.com/itunes/1468013270 |
| SmartLess (Wondery/ART19) | **No.** The description holds only an ART19 privacy footer and Wondery cross-promotion | none | https://podcasts.apple.com/us/podcast/smartless/id1521578868 |
| Conan O'Brien Needs a Friend (Team Coco/SiriusXM) | **No** sponsors in the snippets; only a guest blurb, a voicemail line and an ad-free upsell | none | https://podcasts.apple.com/us/podcast/conan-obrien-needs-a-friend/id1438054347 |

- **Hit rate:** 3 of 5 shows. Independent and creator-owned shows (YMH, Bad Friends, Theo Von) list every read with a code. Shows sold by big networks (Wondery, SiriusXM, iHeart, often on ART19, Omny or Megaphone) use dynamic insertion and leave descriptions without sponsors.
- **Planning assumption:** 50 to 65% of a top-200 comedy list will yield sponsors from RSS. This is unconfirmed until the feeds are fetched.
- **Size of the RSS job:** 200 feeds, fetched once each, with sponsors parsed from items in the last 90 days.
- **Overlap:** brands repeat heavily across shows (BlueChew, Manscaped and Factor recur).
- **Volume of betting, sexual-wellness and cannabis sponsors:** high in comedy, so the policy filter will remove a noticeable share.

## 4. Pod Engine (podengine.ai)

- **What it is:** full-transcript search across 4M+ podcasts, plus contacts and ratings. **Sponsor detection exists**: it finds sponsors in recent episodes and counts brand frequency. The vendor labels it **"beta"; coverage varies by show.** Sources: https://podengine.ai/ and https://www.podengine.ai/use-cases/brands
- **Pricing:**
  - **Core:** $66.67/mo billed annually, listed elsewhere as $75/mo monthly. Limits: 2,500 searches/mo, 100 CSV/JSON exports/mo, 5 seats.
  - **Agency:** about $1,000/mo per a third party (unconfirmed). Limits: 100k searches/mo, 500 exports/mo, Airtable sync, S3 bulk delivery.
  - **Free plan:** none, trial only.
  - Sources: https://podengine.ai/pricing and https://www.techbloat.com/software/pod-engine/
- **API:** API and MCP access are included on every paid plan. One aggregator reports 3 requests/sec. Docs: https://pod-engine-api-docs-static.pages.dev/ and https://podengine.ai/solutions/podcast-api
- **Terms:** not reviewed (budget ran out). Unconfirmed (checked: https://podengine.ai/pricing).
- **Verdict:** one month of Core (about $75) is affordable under the $200 cap and covers both transcript search and the sponsor beta. "Free" in the user's plan may be wrong: Pod Engine has no free tier.

## 5. Paid sponsor databases (prices)

| Vendor | Price | Sponsor/brand data for comedy? | Export/API | Minimum term | Sources |
|---|---|---|---|---|---|
| **Podmerse** (launched 28 Oct 2026, by the FeedSpot/MillionPodcasts team) | **Free tier (no card); Pro $19/mo**, about 25% off annually | Yes: about 2M sponsored episodes, about 368.9k brands, about 44k podcasts, drawn from the episodes themselves and updated daily. Brand-to-shows and show-to-brands search, with filters for category, country, industry and last-sponsored date | CSV export ("larger exports" on Pro); no API mentioned | Monthly | https://www.advanced-television.com/2026/10/28/podmerse-launches-podcast-sponsorship-database/ and https://agilebrandguide.com/podmerse-launches-a-podcast-sponsorship-database-to-help-podcasters-find-new-sponsors/ |
| **Rephonic** | App $99 / $149 / $299 per month ($990 / $1,490 / $2,990 a year); 7-day trial. **API $299/mo for 10k requests**, "no contract or minimum" per the vendor | Yes: a `sponsors` endpoint (brand names with podcast counts, top 100 most common) and a per-podcast `promotions` endpoint (ad reads and promo codes taken from transcripts; vendor warns of errors) | API plus app export | Monthly | https://rephonic.com/developers, https://rephonic.com/developers/docs/1.1/sponsors.md, https://rephonic.com/developers/docs/1.1/podcast-promotions.md, https://rephonic.com/pricing, https://www.millionpodcasts.com/blog/podchaser-alternatives/ |
| **Podchaser Pro + Sponsors add-on** | No public price. Estimates: Pro about $2.5k to $5k a year; add-on quote only. Sponsor API is "contact us for beta access" | Yes: sponsor history across the top 5,000+ podcasts with estimated spend; brand pages for 2,000+ brands | GraphQL API (beta) | Annual (sales-led) | https://api-docs.podchaser.com/docs/guides/finding-sponsors, https://rephonic.com/blog/podchaser-pro-pricing/, https://www.podchaser.com/pro |
| **Magellan AI** | No public price (contact sales) | Yes: advertiser intelligence on the top 3,000 US podcasts | Platform/export (sales-led) | Annual, presumed (unconfirmed) | https://www.magellan.ai/solutions/advertisers, https://www.g2.com/products/magellan-ai/pricing |
| **Podscan.fm** | Premium $100/mo (2k API requests/day); Professional $200/mo (5k/day); Advanced $2,500/mo (10k/day); overage $5 per 1k requests; Enterprise from $5k/mo | Transcripts with brand-mention alerts. Sponsor tracking is listed on Enterprise. A dedicated sponsor field on lower tiers is **unconfirmed** | REST API | Monthly | https://www.podscan.fm/pricing, https://podscan.fm/rest-api, https://podscan.fm/enterprise |
| **Pod Engine** | Core about $67 to $75/mo; Agency about $1,000/mo (unconfirmed) | Yes (beta) | API, MCP, CSV | Monthly or annual | see item 4 |
| **Listen Notes API** | Free tier (300 requests/mo); PRO about $200/mo base (third-party figure) plus usage | **No sponsor data found** | API | Monthly | https://www.listennotes.com/api/pricing/, https://apis.io/plans/listennotes/listennotes-plans-pricing/ |
| **Podsights / Spotify Ad Analytics** | Free, but only for the customer's own campaigns | **No.** It is attribution of the customer's own ads, not a sponsor database | n/a | n/a | https://help.adanalytics.spotify.com/spotify-ad-analytics-faq, https://ads.spotify.com/en-US/news-and-insights/spotify-podsights-announcement/ |

## 6. Free public lists of top podcast advertisers

- **Magellan AI monthly "Top podcast advertisers" (top 15 by spend):** public pages, with an archive back to 2024. Coverage is the top 3,000 US podcasts.
  - October 2026: Quince, BetterHelp, FanDuel, DraftKings, T-Mobile and others.
  - The full quarterly benchmark report is behind a registration form.
  - Yield: about 15 brands a month, perhaps 60 to 100 distinct brands over 24 months, but these are mostly the very largest advertisers.
  - Sources: https://www.magellan.ai/top-podcast-advertisers, https://magellan.ai/research/top-podcast-advertisers/archive, https://www.magellan.ai/podnews/top-podcast-spenders, https://www.magellan.ai/research/quarterly-benchmark-report
- **Podscribe monthly "Top Podcast Advertisers":** public, by estimated 30-day spend, with month pages for 2026.
  - Leaders: Quince #1 in October; Mint Mobile, Quince and PrizePicks in September; Shopify in April to July.
  - Similar yield to Magellan, with strong overlap.
  - Sources: https://podscribe.com/top-advertisers and https://podscribe.com/top-advertisers/august-2026
- **Oxford Road:** publishes ORBIT **show** rankings by ad sales results, **not** an advertiser list. Little value for brand names; some value as a list of high-converting shows. Source: https://podnews.net/press-release/orbit-comedy
- **AdExplainer:** nothing found. Unconfirmed (checked: search only).
- **Podscan public pages:** not checked (budget).
- **Promo-code aggregators:** no maintained directory of every promo code by show was found.
  - The Ringer's "promo codes for Ringer podcast listeners" page dates from 2018 and is stale: https://www.theringer.com/2018/04/20/uncategorized/promo-codes-for-ringer-podcast-listeners
  - The "Ode" Chrome extension surfaces codes at checkout but is not browsable.
  - Dealspotr covers retailers, not shows.
  - The best free "aggregator" is effectively the **show-note mirrors** (Podbean, Audible, Pocket Casts, Player FM), which republish the RSS descriptions. Fetching the RSS directly is cleaner and avoids their terms. robots.txt for these sites was not checked.

---

## Closing table

| Option | What it gives | Price | Access | Terms/robots | Verdict |
|---|---|---|---|---|---|
| Apple legacy chart RSS (genre 1303) | Up to about 200 comedy shows with Apple IDs | Free | Public JSON, no key | Unconfirmed; Apple asks large users to cache | **Use first** (test once the host is allowed) |
| iTunes Lookup API | feedUrl for each show | Free | No key; about 20 calls/min | Cache; low volume | **Use** |
| Apple RSS Generator v2 | Overall top 100 only, no genre | Free | Public JSON | Unconfirmed | Skip (no comedy filter) |
| Spotify podcast charts | US comedy top 50 | Free | Web page only, no API | Spotify guidelines bar scraping | **Manual read once**; no bot |
| Podcast Index API | Feeds, categories, trending | Free | User's own key | Free; rate limits unconfirmed | **Use** for gaps (needs the user's key) |
| Chartable | none | n/a | Shut down 12 Dec 2024 | n/a | Dead |
| Edison Top 50 / Podtrac / Podscribe publisher ranks | Size tiers | Free | Public pages | Normal reading | Use as tier flags |
| RSS show notes (200 feeds) | Sponsor brands, codes, vanity URLs | Free | Public RSS | Public feeds meant for apps; 1 request per 2 s per host | **Core method**; about 60% of shows hit |
| Pod Engine | Transcript search plus sponsor detection (beta) | About $67 to $75/mo (no free tier) | API, MCP, CSV (100 exports/mo) | Not reviewed | Optional second pass, 1 month |
| Podmerse | about 369k brands, 44k shows, sponsor history | **Free / $19 a month** | Web plus CSV | Not reviewed | **Best paid fallback**; consider ahead of the 300-brand trigger |
| Rephonic | Sponsors plus promo-code API | $99 to $299/mo; API $299 | App and API | Vendor: no minimum | Second-choice fallback |
| Podchaser Pro + Sponsors | Sponsor history, spend estimates | About $2.5k to $5k+/yr, quote only | API beta | Annual sales contract | Over the cap; skip |
| Magellan AI (paid) | Advertiser intelligence | Quote only | Sales-led | Annual | Over the cap; skip |
| Magellan top-15 monthly (free) | About 15 top spenders a month plus archive | Free | Public pages | Normal reading | **Use**: about 60 to 100 big brands |
| Podscribe top advertisers (free) | Top spenders monthly | Free | Public pages | Normal reading | **Use** (overlaps Magellan) |
| Podscan.fm | Transcripts, brand-mention API | $100 to $200/mo | API | Not reviewed | Only if transcript work is needed |
| Listen Notes API | Metadata, no sponsors | Free / about $200 | API | n/a | Skip for sponsors |
| Spotify Ad Analytics (ex-Podsights) | Own-campaign attribution | Free | Account | n/a | Not a source |
| Promo-code aggregators | none maintained | n/a | n/a | n/a | No good free aggregator; use RSS |

## Open items (search budget exhausted)

- Apple marketing-tools terms.
- Podmerse free-tier limits and terms.
- Pod Engine and Podscan terms.
- robots.txt of the Spotify charts site and the show-note mirrors.
- A direct fetch of 5 RSS feeds to confirm the hit rate.
