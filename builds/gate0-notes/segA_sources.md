# Gate 0, Segment A: source feasibility (A2, A3, A5, A6, A7, A8, plus Apify)

Desk research, 2026-12-20. Nothing was collected.

**Limits on this pass:**
- Direct page fetching was blocked in this session. curl and WebFetch to every target host failed with proxy 403 or ENOTFOUND, including onepercentfortheplanet.org, prnewswire.com, globenewswire.com, apps.shopify.com, bcorporation.net and apify.com.
- So no robots.txt file was read directly, and no page source was checked for JSON or API endpoints.
- Every fact below comes from search-engine snippets of the cited URLs. Items not seen in a snippet are marked "unconfirmed (checked: URL)".
- The shared web-search budget (200 calls) ran out before the Bing News, 3BL detail and a few count checks.
- To finish the robots, terms and API checks, the session's network settings must allow these hosts: directories.onepercentfortheplanet.org, www.prnewswire.com, www.businesswire.com, www.globenewswire.com, www.3blmedia.com, apps.shopify.com, www.bcorporation.net, data.world, shop.id.me, www.sheerid.com, apify.com, api.gdeltproject.org, news.google.com.

---

## A2. 1% for the Planet business member directory

**Record counts**
- Official 2025 annual report: 4,298 total business members, with 820 new in 2025. Source: https://www.onepercentfortheplanet.org/stories/2025-annual-report-impact-highlights
- The 2024 annual report says 4,715 business members (https://www.onepercentfortheplanet.org/annual-report-2024).
- The homepage counter says "5,200+ business members, 110 countries" (https://www.onepercentfortheplanet.org/).
- The figures conflict. Treat the total as about 4,300 to 5,200.
- Largest cohort is Professional & Business Services at about 750 members (https://www.onepercentfortheplanet.org/stories/b2b-professional-services-1-percent-for-the-planet-membership). These are not consumer brands.

**Unconfirmed: US count, filters, join year, API**
- US member count: unconfirmed (checked: https://directories.onepercentfortheplanet.org).
- Country and category filters: unconfirmed (same URL).
- "Member since" or join year field: unconfirmed (same URL).
- Underlying API (Algolia, Airtable, Salesforce): unconfirmed. No public API or export is documented anywhere I could find (checked: https://en.wikipedia.org/wiki/One_Percent_for_the_Planet and searches). Wikipedia links to individual profile pages on the directory.

**Membership types.** There are full-company members (1% of total revenue) and product-line members (1% of one product's sales) (https://www.onepercentfortheplanet.org/membership-info). Product-line members are a sales-linked giving mechanic, which suits our rubric well.

**robots.txt and terms:** unconfirmed (checked: https://directories.onepercentfortheplanet.org/robots.txt, host blocked).

**Cost:** free.

**Estimate.** If the US is about 50 to 60% of members, minus B2B and services, expect roughly 1,200 to 2,000 US consumer brands. This is my own estimate, not a published figure.

**Verdict:** easy if the directory paginates in HTML or JSON. Re-check robots, terms and the JSON endpoint once the host is allowed (3 to 5 requests, 1 every 2 seconds).

---

## A3. Press release wires

### PR Newswire (prnewswire.com, owned by Cision)
- **RSS by subject:** official index at https://prnewswire.com/rss/
  - Categories include All News Releases, Consumer Products & Retail, Consumer Technology, Entertainment & Media, Environment, Health, People & Culture and General Business.
  - URL pattern: /rss/news-releases-list.rss, and per category /rss/<category>/<category>-list.rss (seen via https://feeder.co/discover/site/prnewswire.com).
  - No keyword RSS found. Subject feeds show only recent items, so they can't backfill 2023 to 2025.
- **Site search without login:** unconfirmed.
- **robots.txt** (snippet of https://www.prnewswire.com/robots.txt):
  - Visible lines: `Disallow: /templates/get-bitly-url.txt`, `Disallow: /widget-landing-page.html`, `Disallow: /multivu/`, an AI-context link to /llms.txt, and many Sitemap lines.
  - Whether /search is disallowed, and any crawl-delay: unconfirmed, because the file was truncated.
  - An Apify actor listing says RSS and search pages are allowed by robots (https://apify.com/crawlerbros/pr-newswire-scraper). That is a third-party claim.
- **Terms of use** (https://prnewswire.com/terms-of-use/, last updated Sept 1, 2023): the snippet says users may not "use any robot, spider, site search/retrieval application, or other manual or automatic device to access, download, index, or 'data mine'" content.
  - **This bars scripted search and scraping.** RSS feeds are offered for site syndication. Whether reading the RSS feeds programmatically is allowed is unconfirmed.
  - The sitemaps listed in robots.txt are a possible discovery layer, but the terms still apply.
- **Verdict:**
  - Scripted search: not possible under the terms.
  - RSS subject feeds: forward-looking only, permitted use unconfirmed.
  - Backfill: do it through a discovery layer (GDELT or Google News, see below), then open individual release URLs by hand or at a low rate, subject to a terms re-check.

### Business Wire (businesswire.com)
- **Feeds:** Business Wire offers RSS, Atom, NX and FTP feeds, building feeds from "over 250 subject and industry keyword options" (https://businesswire.com/help/feed-options, https://www.businesswire.com/en/media-journalist-tools).
  - These are aimed at media partners. Whether they need registration is unconfirmed.
  - Free-text keyword RSS: not found.
- **Public search without login, robots.txt and terms:** unconfirmed (checked: https://www.businesswire.com/robots.txt, host blocked).
- **Verdict:** manual, via a discovery layer, until the terms are confirmed.

### GlobeNewswire (globenewswire.com, owned by Notified/Intrado)
- **RSS (third-party evidence):**
  - Feeds exist per subject (/RssFeed/subjectcode/<code>, "77 subject feeds, 176 industry feeds") (https://www.firecrawl.dev/alexandria/agents/providers/globenewswire-com).
  - Keyword-search RSS exists at /Rss/search/<token> (https://feeder.co/discover/606a27350e/globenewswire-com-index).
  - The official media page confirms "customized newsfeeds by subject, industry, location or stock exchange" (https://www.globenewswire.com/home/about/media-relations).
  - **A saved keyword-search RSS is the best compliant wire option, if the terms allow it.**
- **Terms:** they govern "access to and use of GlobeNewswire" (https://portal.notified.com/terms-conditions/en). The anti-robot clause text is unconfirmed.
- **robots.txt:** unconfirmed (checked: https://www.globenewswire.com/robots.txt).
- **Verdict:** keyword RSS for forward collection is likely easy. Backfill depth is unconfirmed.

### 3BL Media / CSRwire (3blmedia.com, csrwire.com)
- 3BL's CSR News listing paginates in plain HTML: https://www.3blmedia.com/CSR-News?page=N, indexed past page 5,700, so about 57,000+ items over all years.
- CSRwire has tag pages, e.g. https://csrwire.com/press-release-tag/corporate-sustainability/.
- Both footers link to Terms of Use. The text, RSS and robots are all unconfirmed (checked: https://www.3blmedia.com/robots.txt, host blocked).
- **Concentrated, relevant source:** CSR and cause content, many consumer brands.
- **Verdict:** likely easy (HTML pagination), pending the terms check.

### Cision
- cision.com does not appear to offer a public press-release search. It is a paid newsroom and distribution product (https://www.cision.com/products/sem-press-release/).
- PR Newswire is Cision's public wire.
- Cision Canada (https://www.cision.ca/news) has a release listing, but its search access is unconfirmed.
- **Verdict:** covered by PR Newswire. No separate source.

### Discovery layers
- **GDELT DOC 2.0 API** (free, no key)
  - Searches from 2017 to now. Article-list modes cover only the last 3 months of a given window, so run queries in rolling 3-month windows to cover 2023 to 2026 (https://blog.gdeltproject.org/doc-2-0-updates-1-5-year-searching-and-updated-mobile-interface/, https://blog.gdeltproject.org/gdelt-doc-2-0-api-debuts/).
  - Returns up to about 250 articles per call. Covers news sites, and wire releases where they are republished.
  - **Compliant and easy.**
- **Google News RSS** (https://news.google.com/rss/search?q=<query>+when:1y&hl=en-US&gl=US&ceid=US:en)
  - Undocumented by Google; community-documented (https://newscatcherapi.com/blog/google-news-rss-search-parameters-the-missing-documentaiton, https://docs.feedly.com/article/375-what-are-some-of-the-advanced-keyword-alerts-google-news-search-parameters).
  - Returns about 100 items per feed. Use it as a supplementary layer, at low volume.
- **Bing News:** unconfirmed (search budget exhausted). The Bing Search APIs were reported retired in Aug 2025, which is also unconfirmed.

### Yield estimate
- A single phrase such as "for every purchase" donate surfaced brands like Dove/BBBS, Pure Life/Feeding America, Purdori, Free Yourself, FABRIC, Jarrow and Elara (examples via https://www.prnewswire.com/news-releases/free-yourself-donates-100-of-sales-to-the-farmlink-project-to-deliver-10-million-pounds-of-food-before-thanksgiving-302603674.html).
- My rough estimate is 150 to 400 distinct brands per phrase across all wires for 2023 to 2026.
- The 11 query variants together might give about 800 to 2,000 distinct brands before dedupe and policy filtering.
- These are estimates, not counts.

---

## A5. Giving-app customers

### The apps
- **Beam Impact** (beamimpact.com)
  - No public full brand directory was found.
  - Consumer pages let shoppers filter brands by cause: https://beamimpact.com/for-beamers and https://www.beamimpact.com/beamers. These may list brands, which is unconfirmed.
  - Network size is "130+ mission-driven brands", e.g. Instacart, Roots, Parade (https://jobs.technyc.org/companies/beam-impact, third party).
  - Docs: https://docs.beamimpact.com/docs/introduction/what-is-beam.
- **ShoppingGives**
  - Case studies: https://shoppinggives.com/case-studies/, naming Steve Madden, Olaplex, KraveBeauty, Bookish Box, Everyday California, White + Warren, Kenneth Cole, Natori, Anatomie and others. About 15 to 30 brands.
  - Shopify app: https://apps.shopify.com/shoppinggives/reviews. Shown as 67 to 120 reviews; snapshots differ.
- **Givz**
  - Few public case studies. Known users include H&M, Terez, TB12, Wagmo and Sakara Life (https://www.cbinsights.com/company/givz/customers, https://www.featuredcustomers.com/vendor/givz).
  - Shopify app "Givz Donation Driven Marketing": about 22 to 24 reviews (https://apps.shopify.com/convert-discounts-to-donations/reviews).

### Shopify review counts (from snippets; these change)

| App | Reviews | Source |
|---|---|---|
| Pledge / Give & Grow Donations | 30 to 73 | https://apps.shopify.com/give-grow, https://apps.shopify.com/partners/pledgeling-staging |
| Greenspark | about 60 | https://apps.shopify.com/greenspark |
| Shop for Good (DailyKarma) | 87 | https://apps.shopify.com/dailykarma/reviews |
| Virtue Charity Donations | 49 (UK, CA and global charities) | https://apps.shopify.com/virtue |
| Donate Bee | 8 | https://apps.shopify.com/donate-bee/reviews |
| EcoCart | about 100 (unconfirmed which listing) | |
| Beam Impact | unconfirmed | |
| Round Up / Change, Ecologi, Klevergive, GoodGivings, Givepanel | unconfirmed (search budget) | |

- Comparison lists: https://www.libautech.com/best-shopify-apps/best-shopify-donation-apps, https://letsmetrix.com/blogs/best-shopify-apps-for-donations-with-real-ratings.

### Can reviews map to brands?
- Each Shopify review shows the store name and country. Store names are usually the brand name, so mapping is high but not perfect.
- **Limit:** a review proves the app was installed, not that a campaign is running. Each brand would then need its own site checked for evidence.

### robots and terms
- apps.shopify.com/robots.txt: unconfirmed (host blocked).
- Shopify's Terms of Service say: "You agree not to access the Services or monitor any material or information from the Services using any robot, spider, scraper, or other automated means" (https://shopify.com/terms, seen as a regional copy at https://www.shopify.in/partners/app-store-terms). It is unclear whether this covers public App Store pages, but it should be read conservatively.

### Cost
- Free by hand.
- Apify review actors cost about $0.02 to $2 per 1,000 reviews (see the Apify section). Running them would conflict with the Shopify ToS clause.

### Estimate
- About 15 donation and climate apps at 10 to 150 reviews each gives roughly 600 to 1,000 reviewing stores. Perhaps 50 to 60% are US, so about 300 to 600 US store names.
- Plus about 50 named brands from vendor case studies.

### Verdict
- **Manual** for reading Shopify reviews: about 15 apps × a few pages each, done by a person reading a public page.
- Vendor case-study pages are easy.

---

## A6. B Corp directory and open data

**Counts**
- More than 10,800 certified B Corps in 102 countries and 163 industries (https://www.bcorporation.net/en-us/news/press/b-corp-turns-20-powered-by-community-built-for-what-comes-next/).
- US and Canada: "more than 2,000" (https://usca.bcorporation.net/). The 2024 report puts the US and Canada at 25% of global, about 2,700 (https://usca.bcorporation.net/a-year-of-impact-in-motion-b-labs-2024-annual-report-summary/).
- A US-only count is unconfirmed.

**Directory filters.** Third-party scraper listings say the directory filters by operating country, HQ country, industry, sector, size, ownership and status (https://apify.com/crawlerbros/bcorp-directory-scraper, https://apify.com/njoylab/b-corporation-data-scraper).

**Terms (https://bcorporation.net/terms-of-use)**
- They prohibit "use of any robot, spider or other automatic device, process or means to access the Website for any purpose, including monitoring or copying".
- They also limit use to "personal, non-commercial use only".
- **Scraping the directory is not allowed.**
- robots.txt: unconfirmed.

**Open dataset**
- "B Corp Impact Data" is at data.world/blab/b-corp-impact-data, maintained by B Lab Global's Insights team.
- Sources: https://kb.bimpactassessment.net/support/solutions/articles/43000570530-using-sql-in-b-corp-impact-data-tutorial-, https://data.world/blog/celebrating-our-open-data-partners-b-lab-global (Nov 2023).
- Fields: company name, country, state and city, industry, sector, size, certification dates, and overall, area and topic scores. Question-level answers are not included; they are on WRDS for academics only.
- License: CC BY-SA 4.0 per a Kaggle mirror (https://baselight.app/u/kaggle/dataset/thedevastator_b_corporation_impact_data). The license on data.world itself is unconfirmed.
- Size: the mirror describes "over 5,000 certified B Corps". The data.world copy includes historical and decertified companies, so the row count is unconfirmed.
- Currency: B Lab moved to V2 standards in 2025 and 2026 and mentions a separate new V2 dataset (https://www.bcorporation.net//news/blog/b-lab-research-fellowship-2027). The data.world V1.6 set may be stale.
- data.world needs a free account to download. That is a login, which our rules disallow without approval.
- Also: a Public B Corps list at data.world/blab/public-b-corps.

**Estimate.** About 2,000 to 2,500 US B Corps, of which perhaps 40% are consumer brands, so about 800 to 1,000. B Corp status is not evidence of sales-linked giving, so this source needs a mechanic check per brand.

**Cost:** free.

**Verdict:**
- Directory scraping: **not possible** under the terms.
- Open dataset: **easy if the user approves a free data.world login**, otherwise manual.

---

## A7. Meta Ad Library

- Meta's ads_archive reference says: "Ads that did not reach any location in the EU will only return if they are about social issues, elections or politics" (https://developers.facebook.com/docs/graph-api/reference/ads_archive/).
- Meta Transparency describes the same scope: political and issue ads plus ads delivered to the EU (https://transparency.meta.com/researchtools/ad-library-tools).
- UK coverage is disputed by third-party guides.
- The API also needs identity verification and a developer app, which is a login.
- **US-only commercial cause-marketing ads are not in the API.**
- **Verdict: manual only.** Use the public Ad Library website for spot checks of specific brands. It is not a discovery source.

---

## A8. Teacher-discount listings

**ID.me Shop**
- Teacher hub: https://shop.id.me/teacher, paginated (?page=2).
- Brand pages follow the pattern /discounts/<id>-<brand>/teacher, with IDs up to about 14,000.
- Many brand pages say "We're not aware that [brand] offers Teachers discounts" (e.g. https://shop.id.me/discounts/13966-iedm/teacher). **These are placeholder pages and must not count as evidence.**
- The site claims "thousands of brands". The number with a real teacher offer is unconfirmed, perhaps several hundred.
- robots.txt and terms: unconfirmed.

**SheerID**
- No public offer directory was confirmed. A "SheerID Teacher Deals" page is referenced but its contents were not seen.
- Its press releases list about 33 to 38 brands per season: May 2024, Aug 2024 and 2025 (https://www.sheerid.com/press-releases/special-2025-offers-for-educators/, https://www.businesswire.com/news/home/20240805371039/en, https://www.businesswire.com/news/home/20230809337300/en/).
- Across 2023 to 2025, perhaps 80 to 120 distinct brands.

**Aggregators**
- NBC Select (https://www.nbcnews.com/select/shopping/best-teacher-discounts-rcna100002) and AOL "50+ teacher discounts" (https://www.aol.com/50-teacher-exclusive-discounts-2023-193919860.html).
- About 50 brands each, with heavy overlap.

**Relevance.** A teacher discount is not charity giving. It signals affinity with the education audience, not a sales-linked donation, so use it as a secondary or priority signal only.

**Estimate:** about 300 to 600 US brands across all three, after removing placeholders.

**Verdict:** manual to easy (paginated HTML), pending the ID.me robots and terms check.

---

## Apify

**Pricing** (https://apify.com/pricing, https://docs.apify.com/account/subscriptions, third-party https://automationatlas.io/answers/apify-pricing-explained-2026/)

| Plan | Monthly price | Compute unit price |
|---|---|---|
| Free | $0, with $5 of usage that renews monthly; no card | $0.20 |
| Starter | **$29 per third-party mid-2026 sources; older official snippets show $19; unconfirmed** | about $0.20 |
| Scale | $199 | about $0.16 |
| Business | $999 | about $0.13 |

- Prepaid usage does not roll over.

**Actors** (prices from listing snippets; confirm before use)

| Purpose | Actor | Price |
|---|---|---|
| Shopify app reviews | fetch_cat/shopify-app-reviews-scraper | about $0.50 per 1,000 reviews |
| Shopify app reviews | viktorov_aa/shopify-app-store | $0.50 per 1,000 reviews |
| Shopify app reviews | steadyrows/shopify-apps | $0.30 per 1,000, plus $0.002 per run |
| Shopify app reviews | freshactors/shopify-app-store-scraper | $0.0001 per review |
| Shopify app reviews | ethanteague | $2 per 1,000 |
| PR Newswire | parseforge/pr-newswire-scraper | $18 per 1,000 |
| PR Newswire | crawlerbros/pr-newswire-scraper | $3 per 1,000 |
| PR Newswire | nexgendata | $50 per 1,000 |
| GlobeNewswire | parseforge/globenewswire-releases-scraper | $19 per 1,000 |
| GlobeNewswire | crawlerbros/globenewswire-scraper | price unconfirmed |
| Multiple wires | lokki/press-release-intelligence-scraper (PRN, GNW, PRWeb, EIN, BW RSS) | price unconfirmed |
| Apple Podcasts charts | logiover | from $1 per 1,000 |
| Apple Podcasts charts | axery | $2 per 1,000 |
| Apple Podcasts charts | gio21 | $3 per 1,000 |
| Apple Podcasts charts | taroyamada | $3 per 1,000 |
| Apple Podcasts charts | tidydata podcast-scraper | $1.60 per 1,000 |
| Spotify podcast charts | maximedupre/spotify-podcast-charts | $0.01 per 1,000 |
| Spotify podcast charts | automation-lab/spotify-podcast-charts-scraper | pay per event |
| GDELT | logiover/gdelt-news-scraper | price unconfirmed; the free API makes it unnecessary |

**Caution.** Using an Apify actor does not change the target site's terms. The PR Newswire, Shopify and B Corp terms bar automated access whoever runs the scraper.

**Cost.** The Apify needs in this plan fit inside Free ($5) or one month of Starter ($29 or less).

---

## Summary table

| Source | Access method | Records | US consumer yield est. | robots/terms | Cost | Feasibility |
|---|---|---|---|---|---|---|
| A2 1% for the Planet | Public directory HTML; API or JSON unconfirmed | 4,298 (2025 AR) to 5,200+ (homepage) businesses | about 1,200 to 2,000 (estimate) | unconfirmed (host blocked) | Free | Easy, likely; re-check robots and JSON |
| A3 PR Newswire | Subject RSS (/rss/); search scraping barred | Very large | Part of the 800 to 2,000 combined across A3 | ToS bans robot, spider, search retrieval and data mining; robots /search unconfirmed | Free | Manual, via a discovery layer |
| A3 Business Wire | Media-partner RSS and Atom by 250+ subject keywords | Very large | (combined) | unconfirmed | Free, possibly registration | Manual |
| A3 GlobeNewswire | Subject, industry and keyword-search RSS | Large | (combined) | Terms text unconfirmed | Free | Easy for forward collection; backfill unconfirmed |
| A3 3BL/CSRwire | HTML pagination of CSR News (about 5,700+ pages) | about 57,000 items | 200 to 500 cause-focused (estimate) | unconfirmed | Free | Easy, likely |
| A3 Cision | No public search; same as PRN | n/a | n/a | n/a | n/a | Not a separate source |
| A3 GDELT DOC API | Free JSON API, 2017 onward, 3-month article windows | about 250 per call | Discovery layer for all wires | Open API | Free | Easy |
| A3 Google News RSS | Undocumented RSS search | about 100 per feed | Supplement | Use at low volume | Free | Easy, as a supplement |
| A5 Shopify app reviews | Public review pages | about 600 to 1,000 reviews across about 15 apps | about 300 to 600 store names | Shopify ToS bans automated monitoring; robots unconfirmed | Free by hand; Apify about $1 | Manual |
| A5 Vendor case studies (Beam, ShoppingGives, Givz) | Public HTML | about 50 named | about 50 | unconfirmed | Free | Easy |
| A6 B Corp directory | Public site | about 10,800 global, about 2,000 to 2,700 US+CA | about 800 to 1,000 (needs mechanic check) | ToS bans robots and commercial use | Free | Not possible (scrape) |
| A6 B Corp Impact Data (data.world) | CSV download, free account | over 5,000 (mirror; includes historical) | same pool | CC BY-SA 4.0 (mirror; unconfirmed on data.world) | Free, needs login | Easy with approved login; V1.6 data may be stale |
| A7 Meta Ad Library API | Graph API ads_archive | US commercial ads not returned | 0 via API | Needs ID verification | Free | Manual only (website spot checks) |
| A8 ID.me Shop teacher | Paginated HTML | "thousands" of brand pages, many placeholders | about 200 to 400 real offers (estimate) | unconfirmed | Free | Manual to easy |
| A8 SheerID and aggregators | Press releases and roundups | about 35 brands per season; about 50 per roundup | about 100 to 200 | unconfirmed | Free | Manual |
| Apify | Paid actors | n/a | n/a | Does not override site terms | Free $5/mo; Starter $29 (or $19), unconfirmed | Optional |
