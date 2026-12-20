# Ad for Good lead sourcing: Gate 0 audit

20 Dec 2026 · draft for Alexander · nothing has been collected

## Status: first pass done, key claims re-checked once the network opened (see the update below)

The research covered every item in the brief. Two limits in this cloud session stopped it from confirming most findings.

1. **The session's network blocks almost every site this work needs.** That includes every state AG and Secretary of State site, every charity site, 1% for the Planet, the press wires, Apple's podcast charts and the legal charts by Perlman & Perlman and Harbor Compliance. No page could be opened directly and no robots.txt could be read. **Every fact below comes from search-engine snippets of the cited pages** unless it is marked otherwise.
2. **The session's web-search limit (200 searches, shared by all research agents) ran out.** About 25 states and about 70 charities were never searched one by one. They are marked "unconfirmed" or "not searched", not guessed.

**Since then** you approved a separate environment with 20 named hosts, and I re-checked the most important claims directly. **The update below takes precedence over sections 2–7 wherever they disagree.** The biggest changes: California becomes an easy source, 1% for the Planet cannot be scripted, Apple's chart endpoints are off-limits, and the 5,000 target is unlikely without a 1% for the Planet list.

Confirmed decisions (from your brief): all causes, education first; $200 cap; one Google Sheet plus a CSV in `data/`; prediction markets excluded with betting; alcohol is Policy check; paid podcast database only if the free methods find fewer than 300 brands; target 5,000 passing policy, with 1,000 scoring 4–5.

File locations: this session runs in the cloud repo, not on your VPS. `~/LaughApp/...` maps to this repository: the spec and seed are in `specs/`, this report is `builds/ad-for-good-gate0.md`, and the CSV will go in `data/`.


## Update after the network was opened (20 Dec 2026)

You approved a new environment, `laughapp-podcast-outreach`, which allows 20 named hosts. I then checked the key claims directly, at one request every two seconds or slower where a site asks for that. Pages are cached in the session scratchpad. **Five findings change the plan:**

1. **California is now an easy source (A4).** The AG publishes a yearly CSV of fundraiser campaigns at https://oag.ca.gov/charities/reports (`ag-pf-2019.csv` to `ag-pf-2024.csv`). It includes every registered **"Commercial Coventurer"** campaign, with company, charity, city and state, revenue, amount paid to the charity and percentage. It has **no officer names**. Campaigns per year: 2019: 120, 2020: 153, 2021: 120, 2022: 98, 2023: 77, 2024: 63. That is **103 distinct companies from 2019 to 2024**, for example Clif Bar, Build-A-Bear, Aveda, Benefit Cosmetics, Farmgirl Flowers, Hint, David Yurman, El Pollo Loco and Ace Hardware. Some will be Policy check (wineries and spirits) or Excluded (a check-cashing chain). robots.txt allows these files and sets **Crawl-delay: 10**, which I followed. The new Registry Search Tool and Online Filing Service run on `ca-rcf.evokeplatform.com`, which is not on the allowlist yet. It could add filers from 2025–2026.
2. **1% for the Planet's directory forbids automated reading (A2).** Its robots.txt is `User-agent: * / Allow: /$ / Disallow: /`, so only the homepage may be read. **A2 cannot be scripted.** That was the largest single source (1,200–2,000 brands). Options, for you to choose:
   - (a) **you** export or browse it yourself, or ask 1% for the Planet for a member list. That is your contact, not the agent's, because the agent does no outreach.
   - (b) find members from their own pages and press releases ("member of 1% for the Planet") through search. This yields far fewer.
   - (c) drop A2.
3. **Apple's chart and lookup endpoints are disallowed (Segment B, step 1).** `itunes.apple.com/robots.txt` disallows `/*/rss/*` and `/*/lookup?` for all agents. Spotify bars scraping. The show list will instead come from:
   - your Drive lists (about 250 shows);
   - published rankings (Edison, Podtrac, Podscribe);
   - **Podcast Index**, which is free but needs your own API key;
   - reading the Apple and Spotify comedy charts by hand once.
4. **Several sites block automated clients outright**, with an "Access Denied" page from their bot protection, even for robots.txt: **GlobeNewswire, Red Cross, BCRF, mass.gov and the Tennessee Secretary of State.** Under the rules (no workarounds) these are **manual only**. That cuts A3 to PR Newswire RSS, Business Wire RSS and 3BL, and makes BCRF (one of the richest A1 pages) manual.
5. **Perlman & Perlman's robots.txt disallows Claude's user agents** (ClaudeBot, Claude-Web, anthropic-ai). I did not open their 50-state chart. Harbor Compliance allows all agents, and its chart (revised 11 Dec 2026) was used instead; see below.

**Other checks**
- **PR Newswire:** robots.txt disallows `/search/` and sets **Crawl-delay: 30**. Together with its terms, that means no scripted search; RSS only, every 30 seconds.
- **American Cancer Society promotions page:** confirmed. About 6 current promotions, with mechanics such as Cascade's $5 per Pink Cart and Henley Pacific / Sunshine Lubes round-ups.
- **Feeding America current promotions:** confirmed. About 10 current promotions, with mechanics:
  - Crate & Barrel/CB2 checkout donations
  - Cheesecake Factory $0.25 a slice
  - Tyson Foods 10 lb of protein per item
  - Elara Brands
  - IHOP
  - Simek's
  - cuddle+kind 10 meals per doll
  - BoxLunch 1 meal per $10
  - Plexus 10 meals per bag. **Plexus is a multi-level marketing company, so it is Excluded**, which is a good test of the filter.
- **New York's registry search** (charities-search.ag.ny.gov): robots.txt allows all agents.
- **Harbor Compliance:** robots.txt allows all agents.
- **GDELT API:** the connection dropped twice. Unconfirmed.
- **3BL:** `/news` returns 404; the right listing path still has to be found.

### State survey, completed from Harbor Compliance (secondary source, revised 11 Dec 2026)

Harbor Compliance's chart covers all 51 jurisdictions. It lists **12 with commercial coventurer requirements**:

| State | Licence | Bond | Contract filing | Financial report |
|---|---|---|---|---|
| Alabama | Yes ($100) | $10,000 | Yes | Yes |
| Arkansas | – | – | Yes | – |
| California | Yes ($500) | – | – | Yes (CT-6CF, per campaign) |
| Connecticut | – | – | Yes | – |
| Georgia | – | – | Yes | – |
| Hawaii | – | – | Yes | – |
| Illinois | Yes ($15) | – | – | – |
| Massachusetts | Yes ($200) | $25,000 | Yes | Yes |
| Mississippi | Yes ($0) | – | Yes | Yes |
| New Hampshire | – | – | Yes | – |
| New Jersey | – | – | Yes ($30) | Yes ($10) |
| South Carolina | Yes ($50) | – | Yes | Yes |

The other 39 (including DC and New York) are "Not required" in Harbor's chart. Tennessee is listed as no registration, although its statute requires a per-campaign agreement filing (T.C.A. 48-101-519, from the earlier search). This settles the "requires registration" column for every state that was unconfirmed. Source: https://www.harborcompliance.com/information/commercial-coventurers-registration-licensing

**Public search still unchecked** for Alabama, Mississippi, Hawaii, Illinois, Connecticut, Georgia and Arkansas: their hosts are not on the allowlist. California's CSV is the only confirmed bulk source. Contract-filing states usually file under each charity, as Massachusetts does, so I expect manual access at best. **Recommendation:** use California now. Test Alabama, Mississippi and Illinois (licensing states, so most likely to list companies) if you approve those hosts.

### Revised volume check

| Source | After dedupe and policy (est.), revised |
|---|---|
| Seed | 93 |
| A1 charities (minus bot-blocked pages; BCRF and Red Cross by hand) | 900–1,600 |
| A2 1% for the Planet | **0 by script.** 1,100–1,800 only if you supply the list (option a); about 100–300 with option b |
| A3 press releases (PRN and Business Wire RSS, 3BL, charity seasonal releases) | 400–1,000 |
| A4 California CSV | **about 60–80** (103 companies, minus non-consumer and policy) |
| A5 case studies | about 40 |
| A6 B Corp (data.world, if approved) | 500–800 |
| A8 teacher discounts | 200–500 |
| Segment B | 300–500 |
| **Total** | **about 2,600–4,900 without A2's list; 3,600–6,400 with it** |

**Honest read:** without the 1% for the Planet list, **5,000 is unlikely**. The realistic ceiling is about 3,000–4,500. With the list it is reachable. 1,000 scoring 4–5 still looks reachable either way. The pilot will measure it.

### Network hosts still needed (to ask before the pilot)

`ca-rcf.evokeplatform.com`; the charity hosts in appendix B; feed hosts for Segment B (Megaphone, ART19, Simplecast, Acast, Omny, Libsyn and others); `api.podcastindex.org`; `feeds.businesswire.com`; `data.world`; `www.podmerse.com`. That is more than a 20-host list holds, so I will propose **unrestricted network for the `laughapp-podcast-outreach` environment only**. robots.txt, terms and the request-rate rules still apply to every site.

---

## 1. What you already hold

| Asset | What it is | Use in this build |
|---|---|---|
| Seed list (`specs/ad-for-good-seed.csv`) | **97 rows, not 100.** 4 score 5, 6 score 4, 15 score 3, 36 score 2, 34 score 1, 2 Policy check (Chevron, Synchrony) and 2 Excluded (ACE Cash Express, Populus). Sources: DonorsChoose and AdoptAClassroom. **It has no Website column**, so each row needs its domain resolved before deduplication. | Worked example for scoring; first 97 rows of the sheet. Hand-set scores kept. |
| Podcast lists in Drive (LaughApp account, "Podcast Sponsorship Campaigns" and "Podcast campaigns" folders) | `laughapp_medium_shows` (26 comedy shows), `laughapp_tail_shows` (about 50 shows) and six "large" outreach batches (`gmass_2026090x_large`, about 30 shows each; overlap not yet measured). These are comedy podcasts **already tiered by size**. | Show names and tiers feed Segment B, step 1. **Only show names will be used.** The files also hold hosts' personal emails, which will not be copied. Reclassifying to the spec's tiers (top 20 / mid / small): your "large" ≈ mid, "medium" and "tail" ≈ small, unless a show is in the Apple top 20. |
| "Patreon stand-up comedian podcasts (2026-10-02)" sheet | Another comedy show list | Same use. Not opened yet (the Sheets connector could not open it; Drive can). |
| Pod Engine access | **Not found.** No key or account details appear in the repo or Drive. | Please confirm whether you have an account. If not, it costs about $67–75 a month (see section 5). |
| Apify | **Not found.** No account or token visible. | The plan needs it only optionally (free tier). |
| Earlier brand or sponsor data | None in this repository. The only other build here is `tableonline-scrape` (Finnish/Estonian restaurants), which is unrelated. | Its rate-limited fetcher and cache (`lib/http.py`, `lib/crawl.py`) can be reused. |
| Seed artifact "Ad for Good education targets" | A Claude Sheet. Same content as the CSV. | No action. |

---

## 2. Fifty-state cause-marketing registry survey (Priority 1)

### Summary (first pass; the requirement column is superseded by the Harbor Compliance table in the update above)

- **No state confirmed as "easy"**, meaning a filterable or downloadable list of commercial coventurers (CCVs). That is a finding, not a gap: where registries exist, they mostly file CCV papers under each charity, not as a list of companies.
- **Registration confirmed:** **California** (annual registration, Form CT-5CF), **Massachusetts** (registration and bond, plus each campaign contract filed within 10 days) and **South Carolina** (annual registration listing each charity under contract).
- **Per-campaign filing, no public search found:** **Tennessee** (agreement filed with the Secretary of State 5 business days before the promotion), **New Hampshire** (the charity files Form NHCT-22) and **New Jersey** (the charity files the contract and Form CCO-500).
- **Conflicting sources:** **New York** (the statute lists CCVs under registration, but the AG's filing guide lists no CCV filing) and **Illinois** (search relaunched Sept 2025; whether it covers CCVs is unconfirmed).
- **No registration, accounting on request only:** NC, OH, PA (exempt after a 2023 court ruling), VA, OR.
- **No requirement:** WA (says so outright), UT (registry abolished May 2024), ME (repealed 2013); per secondary sources only, KY, MD, MI, MN, OK.
- **Unconfirmed:** HI, MS, AL, AK, AR, CO, CT, DC, FL, GA, IN, IA, KS, LA, MO, MT, NE, NV, NM, ND, SD, TX, VT, WV, WI, WY. AZ, DE and ID are probably none, but that is not verified.
- **Count of current CCV registrants:** not visible anywhere. Harbor Compliance says 24 states have special CCV rules.

### What this means for source A4

- **California is the only state worth a pull**, and only if the new Online Filing Service (live 25 Aug 2026) can filter by registration type or export. Today the only list the AG has published is a stale 2006 PDF. Expected yield: unknown until checked. A full current CA list would probably run to a few hundred companies.
- **Massachusetts** is useful as a **verification aid for A1**: open a charity's record and look for Form 10B contracts. It cannot be a source of new names at scale.
- **Tennessee, New Hampshire and New Jersey** filings could be obtained only by public-records request. That is a request to a government office, not outreach to a company, but it is your call. I have not made one.
- **Downgrade A4** from Wave 2 to "California only, if the tool allows". Do not plan volume on it.
- **Officer names and addresses:** CT-5CF and the MA forms can show them. They will never be copied.

### Tables

The tables below are as the three research agents wrote them, with sources cited on every row.

#### Batch A (CA, NY, MA, SC, HI, MS, AL to ID)

| State | Requires reg/filing | Agency | Search tool URL | Filter by type? | Bulk download? | Fields shown | Coventurer count | Terms/robots | Feasibility | Source(s) |
|---|---|---|---|---|---|---|---|---|---|---|
| California | **Yes.** Annual registration (Form CT-5CF, $500 fee per the AG page snippet), due Jan 15, before any coventure activity, plus an annual report (past due after Jan 30). Exemptions under Gov. Code 12599.2(b). | AG, Registry of Charities and Fundraisers | Registry Search Tool (linked from oag.ca.gov/charities). The new Online Filing Service took effect 2026-08-25. Whether it has replaced the Search Tool is unconfirmed. | Unclear. CCV numbers share the "FP" prefix with commercial fundraisers and fundraising counsel. The AG says to open each record to see its type. | Partly. The oag.ca.gov/charities/listing page has a "Commercial Coventurer List" PDF, but it dates from 2006 and is stale. No current export found. The AG's annual Professional Fundraiser reports (ag-pf-summary-2021/2022.pdf) cover commercial fundraisers, not CCVs. | Unconfirmed. RST records historically show name, address, registration type and status, plus downloadable filings (CT-5CF form, annual report). | Not visible | Not checked (host blocked) | **Manual** (maybe easy if the new tool filters by type) | oag.ca.gov/charities/pf/cc; oag.ca.gov/charities/listing; oag.ca.gov/node/22681; oag.ca.gov/charities/regs/registry-of-charities-and-fundraisers-online-filing-service |
| New York | **Unclear, probably rarely.** Exec. Law 173 ("Registration and bond required") lists CCVs, and 174 bars charities from using an unregistered CCV. But the AG's requirements summary (char009.pdf) lists no CCV filing documents, and a secondary source says CCVs need not register. 173-a requires a written contract and an accounting to the charity within 90 days after the promotion. | AG Charities Bureau | charities-search.ag.ny.gov/RegistrySearch (successor to charitiesnys.com/RegistrySearch) | Unclear. There is a "fundraiser name" field. | Unconfirmed | Unconfirmed | Not visible | Not checked (host blocked) | **Not possible / unconfirmed** (no reliable CCV filing population) | nysenate.gov/legislation/laws/EXC/173; nysenate.gov/legislation/laws/EXC/173-A; nysenate.gov/legislation/laws/EXC/174; ag.ny.gov/sites/default/files/regulatory-documents/char009.pdf; ag.ny.gov/charities-nonprofits/2026-pennies-for-charity |
| Massachusetts | **Yes.** Registration (Form 10), $25,000 bond (Form 9) and $200 fee, renewed by calendar year. **Each campaign contract filed (Form 10B) within 10 days of signing and before activity.** Since 2026-01-01, all fundraiser filings go through the AG Fundraiser Portal. | AG, Non-Profit Organizations/Public Charities Division | mass.gov/info-details/search-public-charities-filings | **No.** The AG says the tool cannot search by fundraiser name. Fundraiser forms are filed under the *charity's* record as "Other/Misc." documents. | No export found | Charity; contract copy (as a document); company name inside the document | Not visible | Not checked (host blocked) | **Manual** (search one charity at a time, then open documents) | mass.gov/info-details/search-public-charities-filings; mass.gov/info-details/professional-fundraiser-guide; malegislature.gov/Laws/GeneralLaws/PartI/TitleXI/Chapter68/Section24; mass.gov/doc/form9rtf/download |
| South Carolina | **Yes.** Annual CCV registration application, $50 fee, renewed each year the CCV is active. The form lists every charity the company has an active SC contract with. | Secretary of State, Public Charities Division | Charity Search (businessfilings.sc.gov / sos.sc.gov). Whether it covers CCVs is unconfirmed. | Unconfirmed | Unconfirmed | Form asks for company and charities. What the search tool shows is unconfirmed. | Not visible | Not checked (host blocked) | **Unconfirmed** | sos.sc.gov/sites/sos/files/Documents/Charities/ccvregistration.pdf; scstatehouse.gov (copy of the CCV application PDF) |
| Hawaii | Unconfirmed. Prior knowledge (unverified): HRS ch. 467B has CCV provisions, and a search snippet mentioned a Hawaii final-accounting rule. | AG, Tax/Charities Division (unconfirmed) | Unconfirmed (checked: nothing; budget exhausted) | Unconfirmed | Unconfirmed | Unconfirmed | Not visible | Not checked | Unconfirmed | none verified |
| Mississippi | Unconfirmed. Prior knowledge (unverified): Miss. Code 79-11-501 and following (Charitable Solicitations Act). | Secretary of State, Charities Division (unconfirmed) | Unconfirmed | Unconfirmed | Unconfirmed | Unconfirmed | Not visible | Not checked | Unconfirmed | none verified |
| Alabama | Unconfirmed. A secondary source (Labyrinth) lists AL among states requiring CCV registration. | AG, Consumer Protection (unconfirmed) | Unconfirmed | Unconfirmed | Unconfirmed | Unconfirmed | Not visible | Not checked | Unconfirmed | labyrinthinc.com/licensing-for-cause-marketing-commercial-co-venturers (secondary, snippet only) |
| Alaska | Unconfirmed | Department of Law, Consumer Protection (unconfirmed) | Unconfirmed | Unconfirmed | Unconfirmed | Unconfirmed | Not visible | Not checked | Unconfirmed | none verified |
| Arizona | Unconfirmed. Prior knowledge: AZ repealed charity registration in 2013, so likely no requirement. Not verified. | n/a | n/a | n/a | n/a | n/a | n/a | n/a | Likely not possible (unverified) | none verified |
| Arkansas | Unconfirmed | AG (unconfirmed) | Unconfirmed | Unconfirmed | Unconfirmed | Unconfirmed | Not visible | Not checked | Unconfirmed | none verified |
| Colorado | Unconfirmed | Secretary of State, Charities (unconfirmed) | Unconfirmed | Unconfirmed | Unconfirmed | Unconfirmed | Not visible | Not checked | Unconfirmed | none verified |
| Connecticut | Unconfirmed | Department of Consumer Protection, Public Charities Unit (unconfirmed) | Unconfirmed | Unconfirmed | Unconfirmed | Unconfirmed | Not visible | Not checked | Unconfirmed | none verified |
| Delaware | Unconfirmed. Prior knowledge: DE has no general charity registration, so likely none. Not verified. | n/a | n/a | n/a | n/a | n/a | n/a | n/a | Likely not possible (unverified) | none verified |
| District of Columbia | Unconfirmed | DLCP / OAG (unconfirmed) | Unconfirmed | Unconfirmed | Unconfirmed | Unconfirmed | Not visible | Not checked | Unconfirmed | none verified |
| Florida | Unconfirmed | FDACS, Division of Consumer Services (unconfirmed) | Unconfirmed | Unconfirmed | Unconfirmed | Unconfirmed | Not visible | Not checked | Unconfirmed | none verified |
| Georgia | Unconfirmed | Secretary of State, Charities (unconfirmed) | Unconfirmed | Unconfirmed | Unconfirmed | Unconfirmed | Not visible | Not checked | Unconfirmed | none verified |
| Idaho | Unconfirmed. Prior knowledge: no charity registration regime, so likely none. Not verified. | n/a | n/a | n/a | n/a | n/a | n/a | n/a | Likely not possible (unverified) | none verified |

**Notes**


**California.** This is the strongest candidate. Registration is mandatory and annual, and the AG has published CCV lists in the past (2006 PDF). The open question is whether the Online Filing Service, live since 2026-08-25, gives a public search that filters by "Commercial Coventurer" or offers an export. Answer it by opening oag.ca.gov/charities once the host is allowed. Officer names may appear on CT-5CF forms, so do not copy them.

**New York.** The statute and the AG's guidance conflict. Without confirming the text of section 173(1) or any exemption (check section 172-a), treat NY as having no searchable CCV population. NY's "Pennies for Charity" reports cover professional fundraisers, not CCVs.

**Massachusetts.** This is the richest data, because actual campaign contracts are filed, but it is hard to reach: you can only browse by charity. It could work as an enrichment check for A1 charities (search the charity, look for Form 10B documents). The AG's "Marathon survey: fundraisers and commercial co-venturers" (mass.gov/doc/marathon-survey-fundraisers-and-commercial-co-venturers/download) is a one-off published list worth reading.

**South Carolina.** Registration is confirmed. A public CCV search is not.

**Secondary orientation sources (not opened, host blocked or budget exhausted).** Perlman & Perlman CCV chart (Oct 2025): perlmanandperlman.com/wp-content/uploads/2025/10/CCV-Registration-and-Reporting-Requirements-Chart.pdf. Harbor Compliance: harborcompliance.com/information/commercial-coventurers-registration-licensing (says 24 states have special CCV requirements). Labyrinth 50-state guide: labyrinthinc.com/licensing-for-cause-marketing-commercial-co-venturers.

#### Batch B (IL to NM)

| State | Requires reg/filing | Agency | Search tool URL | Filter by type? | Bulk download? | Fields shown | Coventurer count | Terms/robots | Feasibility | Source(s) |
|---|---|---|---|---|---|---|---|---|---|---|
| Illinois | unconfirmed. Secondary sources conflict: Labyrinth says CCV campaign registration is "Not required"; Urban Institute NCCS marks co-venture oversight as a "REQUIREMENT"; a Harbor snippet suggests a contract filing. Professional fund raisers must register (PFR-01, $10,000 bond if they hold funds, 14 Ill. Adm. Code 400). | AG Charitable Trust Bureau | https://charitable.illinoisattorneygeneral.gov/search (Charitable Trust Database, relaunched Sept 2025). Per the AG's announcement it covers charities; an online system for fundraisers was "being developed". | unclear | unclear | unconfirmed | not visible | not checked | manual at best (no confirmed CCV record type) | illinoisattorneygeneral.gov/Consumer-Protection/Charities/Filing-and-Reporting-for-Fundraisers ; illinoisattorneygeneral.gov/news/story/attorney-general-raoul-launches-new-online-platform-for-charitable-organizations ; ilga.gov/legislation/ilcs/ilcs3.asp?ActID=1369 ; urbaninstitute.github.io/nccs-regulation/reports/STATES/IL.html ; labyrinthinc.com/cause-marketing-commercial-co-venture-guide-illinois/ |
| Indiana | unconfirmed (not searched: search budget ran out) | AG (assumed; unconfirmed) | unconfirmed | unclear | unclear | unconfirmed | not visible | not checked | unconfirmed | none checked |
| Iowa | unconfirmed. Only a secondary snippet (Harbor CCV chart) lists Iowa as no CCV registration. | unconfirmed | unconfirmed | unclear | unclear | n/a | not visible | not checked | likely not possible (secondary only) | harborcompliance.com/commercial-coventurers-registration-licensing (snippet only; fetch blocked) |
| Kansas | unconfirmed. Only a secondary snippet (Harbor) lists Kansas as no CCV registration. | Secretary of State (charities; unconfirmed) | unconfirmed | unclear | unclear | n/a | not visible | not checked | likely not possible (secondary only) | harborcompliance.com/commercial-coventurers-registration-licensing (snippet) |
| Kentucky | no CCV registration (secondary sources only: Harbor and Labyrinth agree). Charities register with the AG (KRS 367.657); professional solicitors register (KRS 367.650-.670). | AG, Office of Consumer Protection (Charities) | ag.ky.gov/Resources/Consumer-Resources/charity/Pages/active.aspx (active charities list; content not seen) | no (no CCV category found) | unclear | n/a | n/a | not checked | not possible for CCVs | harborcompliance.com/kentucky-charitable-registration ; labyrinthinc.com/cause-marketing-commercial-co-venture-guide-kentucky/ ; ag.ky.gov/AG%20Business%20Forms/CharityRelevantStatutes.pdf |
| Louisiana | unconfirmed (not searched: search budget ran out) | unconfirmed | unconfirmed | unclear | unclear | unconfirmed | not visible | not checked | unconfirmed | none checked |
| Maine | no (current statute). Chapter 385 lists 9 MRSA §5008 (licensing of CCVs) and §5012-A (CCV disclosure) as repealed, and the §5003(3) CCV definition as repealed by PL 2013 c.313. Rule 02-041 ch.1 still mentions CCV registration and bonding, so it conflicts with the statute. | Dept. of Professional & Financial Regulation, OPOR (Charitable Solicitations) | ALMSQuery license lookup at pfr.maine.gov (URL path not seen); covers charitable orgs and professional solicitors | unclear | unclear | n/a | n/a | not checked | not possible for CCVs | legislature.maine.gov/legis/statutes/9/title9ch385sec0.html ; legislature.maine.gov/legis/bills/bills_126th/chapters/PUBLIC313.asp ; maine.gov/pfr/professionallicensing/professions/charitable-solicitations-act ; regulations.justia.com/states/maine/02/041/chapter-1/section-041-1-1 |
| Maryland | no standalone CCV registration (secondary: Labyrinth). The SOS FAQ lists only charities, professional solicitors, fund-raising counsel and public safety solicitors as registrants. A CCV registers only if its role meets one of those definitions. | Secretary of State, Charitable Organizations Division | unconfirmed (the division's pages were not opened) | unclear | unclear | n/a | n/a | not checked | not possible for CCVs | sos.maryland.gov/Charity/Pages/FAQ.aspx ; sos.maryland.gov/Charity/Pages/default.aspx ; labyrinthinc.com/cause-marketing-commercial-co-venture-guide-maryland/ |
| Michigan | no CCV registration (secondary: Harbor and Labyrinth). The Charitable Organizations and Solicitations Act (MCL 400.271 et seq., amended by 2010 PA 377) defines "commercial coventurer" according to bill history; the current definition and duties were not confirmed. Professional fundraisers are licensed and bonded (MCL 400.287). | AG, Charitable Trust Section | unconfirmed (michigan.gov/agcharity was not opened) | unclear | unclear | n/a | n/a | not checked | not possible for CCVs (unconfirmed) | michigan.gov/consumerprotection/about/frequently-asked-questions/faq-categories-folder/charity-pfr-ps-questions ; legislature.mi.gov/documents/mcl/pdf/MCL-400-272.pdf ; labyrinthinc.com/?p=31464 |
| Minnesota | no direct CCV registration (secondary: Labyrinth). Minn. Stat. 309.501 is repealed (2007 c.101 s.4) and was about combined charities. No current CCV section was found in ch. 309. | AG, Charities Division | unconfirmed | unclear | unclear | n/a | n/a | not checked | not possible for CCVs (unconfirmed) | revisor.mn.gov/statutes/cite/309/pdf ; labyrinthinc.com/cause-marketing-commercial-co-venture-guide-minnesota/ |
| Missouri | unconfirmed (not searched: search budget ran out) | AG (assumed; unconfirmed) | unconfirmed | unclear | unclear | unconfirmed | not visible | not checked | unconfirmed | none checked |
| Montana | unconfirmed. Only a secondary snippet (Harbor) lists Montana as no CCV registration. | unconfirmed | unconfirmed | unclear | unclear | n/a | not visible | not checked | likely not possible (secondary only) | harborcompliance.com/commercial-coventurers-registration-licensing (snippet) |
| Nebraska | unconfirmed (not searched: search budget ran out) | unconfirmed | unconfirmed | unclear | unclear | unconfirmed | not visible | not checked | unconfirmed | none checked |
| Nevada | unconfirmed. Only a secondary snippet (Harbor) lists Nevada as no CCV registration. | Secretary of State (charities; unconfirmed) | unconfirmed | unclear | unclear | n/a | not visible | not checked | likely not possible (secondary only) | harborcompliance.com/commercial-coventurers-registration-licensing (snippet) |
| New Hampshire | notice only: the charity files. RSA 7:28-d requires every charitable trust that lets a CCV run a charitable sales promotion to file a notice with the AG before the promotion starts in NH. Form NHCT-22 (Notice of Charitable Sales Promotion) covers both the charity and the CCV, the start date, required terms, and a copy of the signed agreement. CCVs themselves do not register. | DOJ (AG), Charitable Trusts Unit | No CCV search found. The Unit publishes a registered-charities PDF (mm.nh.gov/files/uploads/doj/remote-docs/registered-charities.pdf, updated 6/19/2024) and lists of approved paid-solicitor campaigns and a paid-solicitor disclosure PDF (doj.nh.gov/bureaus/charitable-trusts/donorspublic). No published list of NHCT-22 notices was found. | no | PDF lists only (charities and paid-solicitor campaigns); no CCV list found | NHCT-22 holds charity, CCV company, start date and agreement copy, but filings were not seen published | not visible | not checked | not possible online; NHCT-22 filings would need a public-records request, which counts as outreach and is out of scope | gc.nh.gov/rsa/html/I/7/7-28-d.htm ; mm.nh.gov/files/uploads/doj/remote-docs/form-nhct-22-notice-of-charitable-sales-promotion.pdf ; doj.nh.gov/bureaus/charitable-trusts/fundraisers ; gc.nh.gov/rules/state_agencies/jus400.html |
| New Jersey | notice only: contract filing plus final report, both by the charity. N.J.S.A. 45:17A-29: the charity must get a written contract from the CCV and file a copy with the Division at least 10 days before the promotion. After the promotion, the charity files Form CCO-500 ($10 fee; N.J.A.C. 13:48-9.2). The contract must name the charity and the CCV and state the per-unit amount or percentage. No CCV registration (secondary: Harbor). | Division of Consumer Affairs, Charities Registration & Investigation Section | Charity directory at nj.gov/lps/ca2/charities (current registrants only). An older njconsumeraffairs.gov/charities/Pages/directory.aspx is dated Oct 2014. There is also a "New Jersey Charity Search" app. Neither was confirmed to show CCV contracts. | no (no CCV record type found) | unclear | not visible (contracts filed but not seen published) | not visible | not checked | not possible online (contracts are filed but not shown to be public) | njconsumeraffairs.gov/Statutes/Charitable-Registration-and-Investigation-Act.pdf ; njconsumeraffairs.gov/regulations/Chapter-48-Charitable-Fund-Raising.pdf ; njconsumeraffairs.gov/charities/Pages/charities-registration-information.aspx ; njconsumeraffairs.gov/News/Pages/01132019.aspx |
| New Mexico | unconfirmed (not searched: search budget ran out) | AG (assumed; unconfirmed) | unconfirmed | unclear | unclear | unconfirmed | not visible | not checked | unconfirmed | none checked |

**Notes**


- **Illinois:** This is the most important open question in the batch. Secondary sources disagree, and no official AG text naming CCVs turned up. Next step: open 225 ILCS 460 (ilga.gov ActID=1369) and 14 Ill. Adm. Code 400.20 and search them for "co-venturer". Then test whether charitable.illinoisattorneygeneral.gov/search returns fundraiser records.
- **New Hampshire:** The legal requirement is clear (RSA 7:28-d plus NHCT-22), but no public list of notices was found. The Donors/Public page lists only paid-solicitor campaigns. If the network is opened, check doj.nh.gov/bureaus/charitable-trusts/donorspublic for a "charitable sales promotion" list.
- **New Jersey:** CCV contracts and CCO-500 reports are filed by the charity. No evidence that they are searchable online. Worth checking whether the NJ charity search shows "commercial co-venture" filings on a charity's record.
- **Maine:** The statute repealed CCV licensing in 2013, but a stale rule still mentions it. Treat Maine as no requirement unless OPOR's site says otherwise.
- **Kentucky, Michigan, Maryland, Minnesota:** Only secondary sources say there is no CCV registration. They are consistent with each other, but the official pages were not opened.
- **Unsearched states:** Indiana, Iowa, Kansas, Louisiana, Missouri, Montana, Nebraska, Nevada and New Mexico need a second pass. Fetch Perlman & Perlman's Oct 2025 "CCV Registration and Reporting Requirements Chart" PDF first once its host is allowed, then confirm each state against its statute.

#### Batch C (NC to WY)

| State | Requires reg/filing | Agency | Search tool URL | Filter by type? | Bulk download? | Fields shown | Coventurer count | Terms/robots | Feasibility | Source(s) |
|---|---|---|---|---|---|---|---|---|---|---|
| North Carolina | No CCV license found. Notice only: the coventurer prepares a final accounting per promotion and gives it to the Dept within 10 days of a request (G.S. 131F-18). The charity's license application asks about CCV contracts. | NC Secretary of State, Charitable Solicitation Licensing Division | https://www.sosnc.gov/online_services/search (CSL "Search Our Registry"; https://sosnc.gov/divisions/charities) | unclear. The registry covers charities, sponsors, consultants and solicitors; no CCV category was seen. | unclear | not visible for CCVs. Solicitor and consultant contracts are said to be viewable. | not visible | not checked (host blocked) | not possible for CCVs. Manual at most via charity records. | https://www.ncleg.gov/EnactedLegislation/Statutes/HTML/BySection/Chapter_131F/GS_131F-2.html ; https://www.ncleg.gov/EnactedLegislation/Statutes/HTML/BySection/Chapter_131F/GS_131F-18.html ; https://sosnc.gov/divisions/charities |
| North Dakota | unconfirmed (search budget ran out) | ND Secretary of State (charitable organizations), unconfirmed | unconfirmed | unconfirmed | unconfirmed | unconfirmed | not visible | not checked | unconfirmed | none checked |
| Ohio | No CCV registration. Notice only: CCV needs the charity's written consent and must disclose the benefit in ads. Final accounting goes to the AG within 10 days of a request (ORC 1716.09). Records kept 3 years (1716.11). The charity registers and must include charitable sales promotions. HB 184 (135th GA) amends ch. 1716; whether it was enacted is unconfirmed. | Ohio Attorney General, Charitable Law Section | https://charitableregistration.ohioago.gov/Charities/ResearchCharities | no CCV type (shows charities, plus solicitor campaigns per charity) | Professional solicitor list downloadable as PDF (https://charitable.ohioago.gov/getattachment/d3ad4c09-ed75-4e84-b823-dd386441e7b3/Professional-Fundraisers-Registered-in-Ohio). No CCV list. | n/a for CCVs | not visible | not checked (host blocked) | not possible for CCVs | https://codes.ohio.gov/ohio-revised-code/chapter-1716 ; https://codes.ohio.gov/assets/laws/revised-code/authenticated/17/1716/1716.09/11-7-1990/1716.09-11-7-1990.pdf ; https://codes.ohio.gov/ohio-revised-code/section-1716.11 ; https://charitable.ohioago.gov/Research-Charities/View-Charity-Annual-Report-Filings |
| Oklahoma | No (secondary sources only: "CCV licensure is not required on the State level"). Charities register with the SOS under 18 O.S. 552.1a. | Oklahoma Secretary of State, Charitable Organizations | unconfirmed (no search URL found) | n/a | unconfirmed | n/a | not visible | not checked | not possible | https://oklahoma.gov/content/dam/ok/en/sos/documents/businesses/forms/Fm0101.pdf ; https://labyrinthinc.com/cause-marketing-commercial-co-venture-guide-oklahoma/ (secondary) |
| Oregon | No CCV registration (secondary sources). ORS 128.801 defines the CCV. A CCV accounting duty is indexed at ORS 128.848; its text was not confirmed. | Oregon DOJ, Charitable Activities Section | https://justice.oregon.gov/charities/ (also https://www.doj.state.or.us/charigroup/Pages/searchcharities.aspx) | no CCV type | DOJ export unclear. The SOS nonprofit corporation search exports to a spreadsheet, but it is not CCV data. | n/a | not visible | not checked (host blocked) | not possible for CCVs | https://oregon.public.law/statutes/ors_128.801 ; https://www.doj.state.or.us/charitable-activities/about-us/ ; https://sos.oregon.gov/business/Pages/research-oregon-nonprofit-data.aspx ; https://labyrinthinc.com/cause-marketing-commercial-co-venture-guide-oregon/ (secondary) |
| Pennsylvania | No CCV registration. Commonwealth Court (Houghton Enterprises v. DOS, 2023) says CCVs are not subject to the Act's registration (10 P.S. 162.9). Charities using CCVs have duties under 162.5(b)(10). Lowenstein survey: written agreement plus final accounting obligations (unverified against statute). | PA Dept of State, Bureau of Corporations and Charitable Organizations | "Charity Search" linked from https://www.pa.gov/agencies/dos/programs/charities.html (covers charities, professional solicitors and fundraising counsel) | no CCV type | unclear | n/a | not visible | not checked (host blocked) | not possible for CCVs. Charity filings could show CCV relationships, but only by manual review. | https://www.pa.gov/content/dam/copapwp-pagov/en/dos/programs/charities/CharitiesSolicitationAct-1-2018.pdf ; https://www.pacourts.us/assets/opinions/Commonwealth/out/930CD21_6-29-23.pdf?cb=2 ; https://www.lowenstein.com/media/5254/charitable-solicitation-survey-october-2019.pdf (secondary) |
| Rhode Island | unconfirmed. Secondary sources say there is no CCV registration. A 2010 bill (H 7255) would have required CCV registration with DBR; whether it was enacted is unconfirmed. Statute ch. 5-53.1 was not reached. | RI Dept of Business Regulation (charities), unconfirmed | unconfirmed | unconfirmed | unconfirmed | unconfirmed | not visible | not checked | unconfirmed (likely not possible) | http://webserver.rilin.state.ri.us/BillText/BillText10/HouseText10/H7255.htm ; https://labyrinthinc.com/cause-marketing-commercial-co-venture-guide-rhode-island/ (secondary) |
| South Dakota | unconfirmed (search budget ran out; believed to have no charity registration regime, not verified) | n/a | unconfirmed | | | | | not checked | unconfirmed | none checked |
| Tennessee | Campaign filing: yes. CCV may not run a promotion unless the charity is registered or exempt. A written agreement must be filed with the SOS at least 5 business days before the promotion, using Form SS-6086 "Notice of Charitable Sales Promotion" (T.C.A. 48-101-519). Sources disagree on whether the charity or the CCV files; the statute points to the charity. No separate CCV registration. CCV keeps records 3 years. | TN Secretary of State, Division of Charitable Solicitations and Gaming | unconfirmed. No public search of SS-6086 filings was found. Forms page: https://sos.tn.gov/charities/services/charity-forms | unconfirmed | unconfirmed | Filing contents (per statute): parties, promotion description, start date, agreement copy. Public visibility unconfirmed. | not visible | not checked | manual at best. Filings exist, but public search is unconfirmed; a public-records request may be needed. | https://law.justia.com/codes/tennessee/title-48/miscellaneous-corporation-provisions/chapter-101/part-5/section-48-101-519/ ; https://sos.tn.gov/charities/services/charity-forms ; https://www.jdsupra.com/legalnews/new-ccv-laws-9138968/ (secondary) |
| Texas | No (secondary only; first orientation search said Texas generally does not require CCV registration). Not verified on a state page. | n/a | n/a | | | | | not checked | not possible (unconfirmed) | secondary only: https://labyrinthinc.com/licensing-for-cause-marketing-commercial-co-venturers |
| Utah | No CCV registration (secondary). HB 43 (2024) removed charity registration with DCP, effective 5/1/2024. One unverified source says professional fundraisers still register. A notice-of-promotion email filing appears in one secondary source; not confirmed against statute. | Utah Dept of Commerce, Division of Consumer Protection | none found for CCVs | n/a | n/a | n/a | not visible | not checked | not possible | https://le.utah.gov/xcode/Title13/Chapter22/C13-22-S2_2023022720230227.pdf ; https://le.utah.gov/~2024/bills/hbillint/HB0043S01_ComparedWith_HB0043.pdf ; http://www.cpaatlaw.com/2024/04/utah-repeals-charitable-solicitation.html (secondary) ; https://labyrinthinc.com/cause-marketing-commercial-co-venture-guide-utah (secondary) |
| Vermont | unconfirmed (search budget ran out) | | | | | | | not checked | unconfirmed | none checked |
| Virginia | No CCV registration. Va. Code 57-61.2: the charity must be registered or exempt; a written agreement (CCV rep plus two charity officers) is required before the promotion; records are kept 3 years and produced to the Commissioner on request. No filing with the state is required. | VDACS, Office of Charitable and Regulatory Programs | unconfirmed (VDACS charity search URL not reached) | n/a | n/a | n/a | not visible | not checked | not possible | https://law.lis.virginia.gov/vacode/title57/chapter5/section57-61.2 ; https://law.lis.virginia.gov/vacode/title57/chapter5/section57-48/ ; https://www.vdacs.virginia.gov/pdf/ocalaw.pdf |
| Washington | No. The SOS forms page states: "Commercial Coventurer: These are not recorded with our office" (cites RCW 19.09.020(4)). WAC 434-120-212 ("Registration by commercial coventurers") appears in the 2020 WAC index; its status in 2024 was not confirmed, but the SOS statement governs practice. | WA Secretary of State, Charities Program | https://ccfs.sos.wa.gov/ (charities and commercial fundraisers only) | no CCV type | Commercial Fundraiser Activity Reports (PDF): https://sos.wa.gov/corporations-charities/nonprofits-charities/charities/information-donors/commercial-fundraiser-activity-reports (fundraisers, not CCVs) | n/a | not recorded | not checked (host blocked) | not possible for CCVs | https://www.sos.wa.gov/corporations-charities/nonprofits-charities/charities/all-forms ; https://app.leg.wa.gov/rcw/default.aspx?cite=19.09&full=true ; https://lawfilesext.leg.wa.gov/Law/WACArchive/2020/WAC%20434%20-120%20%20CHAPTER.htm |
| West Virginia | unconfirmed (search budget ran out) | WV Secretary of State (charities), unconfirmed | unconfirmed | | | | | not checked | unconfirmed | none checked |
| Wisconsin | unconfirmed (search budget ran out) | | | | | | | not checked | unconfirmed | none checked |
| Wyoming | unconfirmed. A Labyrinth Wyoming CCV guide exists (https://labyrinthinc.com/cause-marketing-commercial-co-venture-guide-wyoming/) but was not read. | | | | | | | not checked | unconfirmed | none checked |

**Notes**

- **NC**: The coventurer is defined in 131F-2(6) and also covers "sponsor sales promotions" (for police and emergency services). No provision requiring a CCV license was found in the snippets. Read 131F-5 and 131F-16 before finalizing.
- **OH**: The AG's research tool shows solicitor campaigns for each charity, but CCV promotions are not a filing category. The CCV data that exists is accountings produced on request, so it is not public.
- **PA**: The BCO-10 charity registration form may ask about CCV arrangements (162.5(b)(10)). Those answers would sit inside individual charity filings, not in a CCV list.
- **TN**: This is the only state in this batch with a mandatory per-campaign pre-filing. It is the best candidate for a public-records request (no outreach is allowed under the current rules, so flag it for the user to decide).
- **WA**: WA keeps a well-documented public registry for *commercial fundraisers*, with $25k bond and annual activity reports. These are paid solicitors, not brands, so they are not useful for the lead list.
- **UT**: The charity registry is gone since May 2024, so there is no state CCV data.
- **Unresearched (ND, SD, TX, VT, WV, WI, WY)**: Secondary charts (Harbor Compliance, Perlman & Perlman) generally list none of these as CCV-registration states. That still needs verification once search or fetch access returns.

---

## 3. Feasibility of every source in the spec

All robots.txt and terms entries are **unconfirmed unless quoted**, because the hosts were blocked. Each must be checked before the first request to that site.

| # | Source | Access | Records | US consumer yield (est.) | Terms / robots | Cost | Verdict |
|---|---|---|---|---|---|---|---|
| A1 | Charity partner and disclosure pages | Public HTML, one page or a few per charity | 154 charities listed (appendix B); about 28 have disclosure-type pages | 1,000–1,800 unique brands after dedupe (rough: 28 rich pages × 20–100 brands, plus partner logo walls) | Per charity; check each | Free | **Easy to manual.** Core source. |
| A2 | 1% for the Planet directory | Public directory; an API or JSON behind it is unconfirmed | 4,298 businesses (2025 annual report) to 5,200+ (homepage) | 1,200–2,000 | Unconfirmed | Free | **Likely easy.** Largest single source. |
| A3 | Press releases | PR Newswire: **terms ban robots, spiders and data mining** (prnewswire.com/terms-of-use), so no scripted search; its subject RSS is possible. GlobeNewswire and Business Wire: subject and keyword RSS. 3BL: plain HTML (about 57,000 items). Discovery through the **GDELT DOC API** (free, 2017 onward, 3-month windows) and Google News RSS, then open each hit once. | Very large | 800–2,000 distinct brands across the 11 query sets | PRN restrictive; others unconfirmed | Free | **Manual to easy**, using GDELT and RSS for discovery and never PRN's search pages |
| A4 | State CCV filings | See section 2 | Unknown | CA only, unknown size | Unchecked | Free | **Downgraded**: CA only, if its tool can filter |
| A5 | Giving-app customers | Beam: no public brand list. ShoppingGives and Givz case studies: about 50 brands. Shopify app reviews: about 600–1,000 reviews across about 15 apps. | | About 50 from case studies; reviews could add 300–600 store names | **Shopify terms ban automated monitoring**, so reviews are by hand only | Free | **Case studies only.** Hand-read reviews only if still short of target. Note: an installed app does not prove a running campaign, so it needs a second piece of evidence. |
| A6 | B Corp | Directory: **terms ban robots and allow only personal, non-commercial use**, so not possible. "B Corp Impact Data" on data.world: CSV, CC BY-SA 4.0 per a mirror, needs a free data.world login. | About 10,800 global; about 2,000–2,700 US and Canada | 800–1,000, but a B Corp is not proof of sales-linked giving; each still needs a campaign or evidence URL | Directory: no. Dataset: open licence (to confirm). | Free | **Only through data.world, and only if you approve creating a free login.** Rows need their own evidence. |
| A7 | Meta Ad Library | Meta's docs: the API returns ads outside the EU **only if political or social-issue**. US commercial ads are not available. | 0 via API | 0 | n/a | Free | **Drop** (manual spot checks only) |
| A8 | Teacher discounts | ID.me shop (paginated, many placeholder pages with no real offer); SheerID seasonal releases of about 35 brands | | 300–600, cold | Unconfirmed | Free | **Wave 3 only**, as the spec says |
| B1 | Show list | Apple legacy comedy chart (genre 1303), up to about 200 shows, no key; iTunes Lookup gives each feed URL. Spotify's comedy chart (top 50): **Spotify bars scraping**, so read it once by hand. Podcast Index: free, needs your own key. Your Drive lists: about 100–250 shows. Edison, Podtrac and Podscribe ranks for tiers. | 250–400 shows | n/a | Apple: cache, low volume | Free | **Easy** |
| B2a | RSS show notes | Public feeds | 250–400 feeds, last 90 days | Sample of 5 big shows: 3 named sponsors (Theo Von, Bad Friends, 2 Bears 1 Cave); SmartLess and Conan did not, because network shows insert ads dynamically. Estimated 50–65% of shows hit. **About 300–500 distinct non-betting brands.** | Feeds are meant for apps; 1 request every 2 seconds per host | Free | **Easy.** Core method. |
| B2b | Pod Engine transcripts | Transcript search; sponsor detection is in beta | | Adds the brands that show notes miss | Not reviewed | About $67–75 a month, no free tier | Optional, one month |
| B2c | Paid sponsor database | See section 5 | | | | | Only below 300 brands, per your decision |

### Volume check against the target (first pass; superseded by the revised check in the update above)

| Source | Gross rows (est.) | After dedupe and policy (est.) |
|---|---|---|
| Seed | 97 | 93 targetable |
| A1 charities | 1,500–2,500 | 1,000–1,800 |
| A2 1% for the Planet | 1,200–2,000 | 1,100–1,800 |
| A3 press releases | 800–2,000 | 500–1,300 |
| A4 California | 0–300 | 0–200 |
| A5 case studies | about 50 | about 40 |
| A6 B Corp (if login approved) | 800–1,000 | 500–800 |
| A8 teacher discounts | 300–600 | 200–500 |
| Segment B | 300–500 | 300–500 (about 15–25% also in Segment A) |
| **Total** | **5,200–9,000** | **about 4,000–7,000** |

**5,000 passing policy is reachable but not certain.** The low end falls short, so the target depends on A2 and A3 coming in near the middle of their ranges. **1,000 scoring 4–5 looks reachable.** Most 1% for the Planet members and most podcast advertisers on mid and small shows are small, independent and recent givers, which puts them at a base of 4. The pilot will measure both, and I will report the real ceiling rather than pad the list.

---

## 4. Expanded A1 charity list (Priority 2)

**Status: 154 unique charities listed after merging the two lists, which meets the brief's 150. About 70 of them still lack a partner or disclosure URL because the search limit ran out, and none has been fetched yet.** Full tables, with partner page and disclosure page URLs, are in appendix B.

The richest pages found (disclosure pages with mechanics, amounts or long brand lists):

| Charity | Page | Why |
|---|---|---|
| Breast Cancer Research Foundation | bcrf.org/partners/ (one page per brand) | Probably 50–100+ brands, with exact mechanics and caps |
| Feeding America | feedingamerica.org/about-us/partners/current-promotions | One page per promotion with the per-purchase pledge |
| Vitamin Angels | vitaminangels.org/corporate-partners/corporate-partners-index/ | Probably 100+ brands, mostly consumer packaged goods (supplements may need a Policy check) |
| American Cancer Society | cancer.org/about-us/our-partners/partners-promotions.html | Current promotions list |
| Alzheimer's Association | alz.org/get-involved-now/our-partners-sponsors/cause_marketing | One page per partner, with minimums |
| St. Jude | Thanks and Giving shop page and the CCAM partners page | 60+ brands in past years |
| Alex's Lemonade Stand | alexslemonade.org/campaign/business-partners/partner-products | Mechanics such as 20% of sales or $1 per unit |
| American Red Cross | redcross.org/.../sponsorship-and-marketing-campaigns.html | Amounts and minimums |
| Habitat for Humanity | habitat.org/about/partners/cause-marketing | Amounts and caps |
| WWF-US | Yearly corporate transparency report (PDF, FY18–FY24) | Every partner, with mechanics |
| Save the Children US, Make-A-Wish, NAMI, CARE, ASPCA, Wounded Warrior Project, Team Rubicon, Team RWB, Soldiers' Angels | see appendix B | Partner promotion pages |

Useful side finding: several charities publish their **minimum commitment** (for example United Way $100K, Breakthrough T1D $100K, Humane World $25K, North Shore Animal League $10K). That helps judge whether a brand gives at LaughApp's deal size.

---

## 5. Prices for paid options

| Option | What it gives | Price | Fits the $200 cap? |
|---|---|---|---|
| **Podmerse** | Claims about 369K brands across about 44K podcasts, with sponsor history and CSV export | Free tier; **Pro $19/month** | Yes |
| Pod Engine | Transcript search plus beta sponsor detection; API; 2,500 searches and 100 exports a month | About $67–75/month, no free tier | Yes (one month) |
| Rephonic | Sponsors and promo-code data; API | $99–299/month; API $299/month; no minimum term | App tier yes; API no |
| Podscan.fm | Transcripts, brand-mention API | $100–200/month; sponsor field unconfirmed below Enterprise | Borderline |
| Podchaser Pro, sponsor add-on | Sponsor history, spend estimates | Quote only; about $2,500–5,000+ a year | **No** |
| Magellan AI (paid) | Advertiser intelligence | Quote only, annual | **No** |
| Magellan AI and Podscribe top-advertiser lists | About 15 top spenders a month, with archives | Free | n/a. About 60–100 large brands. |
| Apify | Optional runners for charts and RSS | Free tier $5/month of usage; Starter $29/month ($19 in older pages, unconfirmed) | Yes; probably not needed |

All prices come from search results and vendor snippets. Each will be confirmed on the vendor's page before you are asked to buy anything.

---

## 6. My suggestions

**Add**
1. **Charities' own seasonal press releases** (No Kid Hungry back-to-school, Boys & Girls Clubs, Habitat holiday, Red Cross holiday, St. Jude Thanks and Giving). Each names 20–60 partner brands. Run them inside A3.
2. **Give.org charity reviews**: each has a "cause marketing disclosures" section. That shows which charities run sales-linked campaigns, including ones missing from the A1 list.
3. **Charity transparency and annual reports** (for example WWF-US's report lists every corporate partner with mechanics). Run them inside A1.
4. **Magellan AI and Podscribe free monthly top-advertiser lists** for Segment B. They cost nothing, but most brands on them are big (score 1–2).
5. **Podmerse at $19 for one month**, as a check on the RSS method's coverage. The free method is forecast at 300–500 brands, close to your 300 trigger. **This needs your yes, because the brief says no database unless free methods fall below 300.**
6. **GDELT** as the press-release discovery layer. It keeps A3 within each wire's terms.

**Drop or downgrade**
- **A7 Meta Ad Library**: drop, because the API has no US commercial ads.
- **A6 B Corp directory scraping**: not allowed by its terms. Use the open dataset or drop the source.
- **A5 Shopify reviews**: by hand only, and only if still short.
- **A4 state filings**: California only.

**Better order**: A2 first, because it is the biggest and most uniform source and gives the most 4s. Then A1, then Segment B (RSS), then A3. The pilot keeps your three sources.

**Two flags on the rubric**
- Vitamin Angels and similar partner lists are heavy with **supplement brands**. Those with health claims go to Policy check, per the spec. Expect a sizeable Policy check pile.
- Many 1% for the Planet members are outdoor brands in **one region or selling B2B**. The −1 for weak audience fit will apply often.

---

## 7. Plan

| Step | What | Expected rows | Time (agent) | Spend |
|---|---|---|---|---|
| 0b. Finish Gate 0 | Network approved; confirm robots, terms and pages for every source; finish the unconfirmed states and charities | n/a | 1 session | $0 |
| 1. Pilot | 50 rows each from A1 (Kids In Need Foundation, First Book, Reading Is Fundamental), A2 and Segment B (RSS); score; you spot-check 20 | 150 | Half a day | $0 |
| 2. Wave 1 | A1 (all 154 charities), A2 (full directory), A3 (11 query sets, 2023–2026), Segment B (RSS for 250–400 shows) | About 3,000–5,000 after dedupe | 2–3 days of polite crawling (1 request every 2 seconds per site) | $0–19 (Podmerse, if approved) |
| 3. Wave 2 | California CCV (if feasible), A5 case studies, A6 data.world (if login approved) | About 500–1,000 | 1 day | $0 |
| 4. Wave 3 | A8, only if short of target | 200–500 | Half a day | $0 |
| 5. Finish | Dedupe by domain, cross-match segments, score, five checks, handover | n/a | Half a day | $0 |
| **Total** | | **About 4,000–7,000** | **About 5–6 working days** | **$0–$100** (Podmerse $19 plus Pod Engine about $75 if you want both) |

Output: one Google Sheet created through the Sheets connector (the connector could not open your existing sheets, but it can create new ones), plus `data/ad-for-good-leads.csv` in this repository.

### Network (done: environment created; see the update above for the next request)

The collection itself needs open access to several hundred sites (one per charity and brand, plus the podcast feed hosts). An allowlist of 20 named hosts cannot cover that. I am proposing a separate personal environment for this repository, so your Default environment stays unchanged. It starts with the 20 hosts needed to finish Gate 0. Before Wave 1 I will ask again, either for unrestricted access on that environment or for a longer host list.

---

## 8. Decisions I need from you

1. **Approve this Gate 0 report**, or mark what to change.
2. ~~Network card~~: done.
3. **Podmerse, $19 for one month**, as a coverage check for Segment B. Yes or no?
4. **data.world free login** for the B Corp open dataset. Yes, or drop A6?
5. **Pod Engine**: do you already have an account? If not, should I skip it?
6. **1% for the Planet**: (a) you supply the member list, (b) search-based discovery only, or (c) drop A2?
7. **Podcast Index API key**: will you register one (free), since Apple's chart and lookup endpoints are off-limits by robots.txt?
8. **Network**: unrestricted access for the `laughapp-podcast-outreach` environment only, before the pilot?
9. **Public-records requests** for Tennessee, New Hampshire and New Jersey CCV filings: these are not outreach to brands, but they do contact a state office. Yes or no?

---

## Appendix A. Where each finding came from

The working notes of each research agent (search-snippet sources, open items) are kept in `builds/gate0-notes/`.

## Appendix B. A1 charity list (names and URLs, not yet scraped)


Compiled 2026-12-20. Desk research only, nothing scraped.

**IMPORTANT LIMITS ON THIS RESEARCH**
- **No page was fetched.** This session's network settings block every charity host: WebFetch and curl both failed for stjude.org and adoptaclassroom.org with "host not allowed". Every URL below was **seen in a search engine index** but never loaded. "Verified?" therefore reads `Search-index only` (the URL came back as a search result whose title/snippet matched) or `Not searched`. Nothing here is fetch-verified.
- **The search budget ran out partway through** (the 200-call shared session limit). Charities from the brief that were never searched are listed at the end with their home domain only.
- Brand counts and mechanics come from search snippets, so they are indicative. "?" means unknown.
- Disclosure status: **found** = a page that lists current sales-linked promotions or campaigns, or the charity's own CCV/cause-marketing disclosure rules. **partners page only** = only a logo/tier/partner list or pitch page. **none found** = search turned up nothing usable.

| Cause | Charity | Website | Corporate partners URL | Disclosure URL | Est. brands named | Mechanics/amounts shown? | Verified? |
|---|---|---|---|---|---|---|---|
| Education | AdoptAClassroom.org (ALREADY DONE) | adoptaclassroom.org | n/a | https://www.adoptaclassroom.org/adoptaclassroom-org-cause-marketing-disclosure-page/ — found | done | done | Done earlier (fetch blocked this session) |
| Education | DonorsChoose (ALREADY DONE) | donorschoose.org | https://www.donorschoose.org/partnerships | https://help.donorschoose.org/hc/en-us/articles/202002863-Cause-marketing-and-commercial-co-venture-guidelines ; https://donorschoose.org/blog/creating-transparency-in-our-cause-marketing-campaigns — found (blog says campaign min/max and totals are published; LOFT, Kleenex named) | done | Yes (min/max per campaign) | Done earlier; search-index only |
| Education | Kids In Need Foundation | kinf.org | https://www.kinf.org/cause-marketing | https://www.kinf.org/partner-opportunities/cause-marketing — partners page only ("Cause Marketing Campaigns"; past examples Chipotle round-up, Dixon Ticonderoga) | ? (campaign examples) | Partial (mechanic types) | Search-index only |
| Education | First Book | firstbook.org | https://firstbook.org/partners/corporate-partnerships ; https://firstbook.org/blog/partner_type/corporate ; https://firstbook.org/partners/case-studies | none found (individual partner pages exist, e.g. /partner/polo-ralph-lauren, /partner/kpmg, /partner/cs-grocer) | many partner pages (blog index by partner type) | Partial (case studies, e.g. "15% of net sales") | Search-index only |
| Education | Reading Is Fundamental | rif.org | https://www.rif.org/partner-with-us ; https://rif.org/partner-us/corporate-partners/corporate-partner-spotlight-macys | none found (Give.org review lists RIF as using cause-related marketing: https://give.org/charity-reviews/Education-and-Literacy/Reading-Is-Fundamental-in-Washington-dc-1564) | ? | No | Search-index only |
| Education | Fund for Public Schools (NYC) | fundforpublicschools.org | none found (https://www.fundforpublicschools.org/about only) | none found | ? | No | Search-index only |
| Hunger | Feeding America | feedingamerica.org | https://www.feedingamerica.org/about-us/partners | **https://feedingamerica.org/about-us/partners/current-promotions** — found (paginated, one sub-page per promotion, e.g. /current-promotions/elpolloloco, /hyvee, /WowWowWaffles, /project-feeding-kids). Partner rules PDF: https://feedingamerica.org/sites/default/files/2025-04/EXT_Communications%20FAQ%20&%20Guidance%20for%20Partners.pdf | multi-page list (likely 30+ promotions) | Yes (per-purchase meals and $ pledges, durations) | Search-index only |
| Hunger | No Kid Hungry / Share Our Strength | nokidhungry.org | https://www.nokidhungry.org/partners ; https://www.nokidhungry.org/become-corporate-partner | **https://www.nokidhungry.org/brandsthatgive** (named in NKH press releases as the full list of participating partners and promotions); older list https://www.nokidhungry.org/corporate-partner-coronavirus-promotions — found | seasonal lists (~20–40 brands each back-to-school and holiday release) | Yes (promotion-level) | Search-index only (brandsthatgive URL taken from press release text, not seen directly) |
| Hunger | Meals on Wheels America | mealsonwheelsamerica.org | https://www.mealsonwheelsamerica.org/our-work/corporate-partners/ | Corporate support guidelines PDF (rules, not campaign list): https://www.mealsonwheelsamerica.org/docs/default-source/development/meals-on-wheels-america-corporate-support-guidelines.pdf — partners page only | ~10–20 | No | Search-index only |
| Hunger | World Food Program USA | wfpusa.org | https://wfpusa.org/get-involved/corporate-partnerships/ | "CRM Partners" page https://www.wfpusa.org/?p=75729 ; ERASE HUNGER campaign page https://www.wfpusa.org/?p=108405 — found (CRM partner list) | ~7+ CRM partners per campaign | Partial (e.g. "One Bag = One Meal") | Search-index only |
| Hunger | Rise Against Hunger | riseagainsthunger.org | https://riseagainsthunger.org/partner-with-us/corporate-partnerships/ | none found | few (Zambrero, Kraft Heinz) | Partial | Search-index only |
| Hunger | Vitamin Angels | vitaminangels.org | https://vitaminangels.org/corporate-partners/ ; **https://vitaminangels.org/corporate-partners/corporate-partners-index/** | partners index — found (large brand index of supplement/CPG brands; December $1-per-purchase campaign capped at $10k per brand mentioned) | large (index of brand partners; likely 100+) | Partial | Search-index only |
| Children's health | St. Jude Children's Research Hospital | stjude.org | https://www.stjude.org/get-involved/other-ways/partner-with-st-jude/corporate-partners/companies.html (tiered by giving level) | **https://www.stjude.org/get-involved/other-ways/st-jude-thanks-and-giving/shop-and-support-st-jude.html** ; **https://www.stjude.org/get-involved/other-ways/childhood-cancer-awareness-month/ccam-partners.html** — found (Thanks and Giving historically 60+ brands); guidance https://www.stjude.org/get-involved/other-ways/partner-with-st-jude/business-resources-for-cause-marketing.html | 60+ (Thanks and Giving) plus tiered company list | Partial (checkout and product mechanics) | Search-index only; fetch failed (host blocked) |
| Children's health | Make-A-Wish America | wish.org | https://wish.org/corporate-partners | **Promotions That Give Back** https://wish.org/node/2766 ; **Ongoing National Promotions** https://wish.org/node/130787 ; Cause-Marketing Promotions https://wish.org/node/57146 — found | likely 20–50 | Yes (some: e.g. Fanatics $10M/3 yrs) | Search-index only |
| Children's health | Children's Miracle Network Hospitals | cmn.org (formerly cmnhospitals.org) | https://cmn.org/our-partners/ ("Find a Corporate Partner" tool; 100+ partners) | none found nationally; hospital-level sponsor lists e.g. https://health.ucdavis.edu/children/childrens-miracle-network/partners , https://www.hendrickhealth.org/give/childrens-miracle-network-hospitals/childrens-miracle-network-hospital-partners — partners page only | 100+ | No (checkout/round-up implied) | Search-index only |
| Children's health | Ronald McDonald House Charities | rmhc.org | https://rmhc.org/about-us/our-partners ; https://rmhc.org/ways-to-give/become-a-corporate-partner | none found nationally (chapter pages, e.g. https://rmhcsc.org/sponsors) | ~10–30 | No | Search-index only |
| Children's health | Alex's Lemonade Stand Foundation | alexslemonade.org | https://www.alexslemonade.org/get-your-company-involved/cause-related-marketing ; tier lists e.g. https://alexslemonade.org/companies-curing-childhood-cancer/partners/above-100k , https://alexslemonade.org/campaign/business-partners/100000-249000-partners | **https://www.alexslemonade.org/campaign/business-partners/partner-products** ; **https://alexslemonade.org/campaign/business-partners/partner-events-promotions** — found | 50+ across products, promotions and tier pages | Yes (e.g. 20% of sales, $1 per unit, checkout dates) | Search-index only |
| Children's health | Smile Train | smiletrain.org | https://smiletrain.org/corporate-partnerships | per-partner pages, e.g. https://www.smiletrain.org/corporate-partnerships/candid , /kylie-cosmetics , /haleon — partners page only | ~15–25 | Yes on partner pages (e.g. Candid $25 per kit) | Search-index only |
| Children's health | Operation Smile | operationsmile.org | https://www.operationsmile.org/about-us/corporate-partners/ | none found | ~10–15 | No | Search-index only |
| Mental health | NAMI | nami.org | https://www.nami.org/who-we-are/our-finances/major-foundation-corporate-sponsorships/ ; https://www.nami.org/corporate-and-strategic-partnerships/ | **https://www.nami.org/personal-giving/ways-of-giving/nami-gift-guide/** — found (cause-marketing gift guide); policy PDF https://www.nami.org/wp-content/uploads/2023/08/BOD_OPs_Business_Support_Relationships.pdf | ~10–20 in gift guide; sponsorship page lists more with $ amounts | Yes (e.g. 20% of purchases, 50% of price) | Search-index only |
| Mental health | The Jed Foundation | jedfoundation.org | https://jedfoundation.org/about/featured-corporate-partners/ | none found | ~10–20 | Partial | Search-index only |
| Mental health | Crisis Text Line | crisistextline.org | https://www.crisistextline.org/corporate-partnerships/ ; https://www.crisistextline.org/partnerships-hub/ | none found | ~5–10 | No | Search-index only |
| Mental health | To Write Love on Her Arms | twloha.com | none found (partnership info on https://twloha.com/about/) | none found | ? | No | Search-index only |
| Mental health | Mental Health America | mhanational.org | https://mhanational.org/partner-us/partners ; https://mhanational.org/partnership-types/ | none found | ~15 | No | Search-index only |
| Mental health | American Foundation for Suicide Prevention | afsp.org | https://afsp.org/corporate-partners ; https://afsp.org/partners | none found | ~10 | No | Search-index only |
| Mental health | Born This Way Foundation | bornthisway.foundation | none found (campaign page e.g. https://bornthisway.foundation/starbucks/) | none found | ? | No | Search-index only |
| Mental health | Active Minds | activeminds.org | https://activeminds.org/partners/ ; https://activeminds.org/become-a-partner/ | none found | ~10–20 by tier | No | Search-index only |
| Mental health | The Trevor Project | thetrevorproject.org | https://www.thetrevorproject.org/partner-with-us/ ; https://www.thetrevorproject.org/blog/tag/corporate-partner/ | none found (prospectus PDFs mention CCVs, $25k min: https://www.thetrevorproject.org/wp-content/uploads/2023/01/Become_a_Trevor_Champion.pdf) | many in blog tag | Partial | Search-index only |
| Mental health | Bring Change to Mind | bringchange2mind.org | none found (site nav has "Our Partners", URL not surfaced) | none found | ? | No | Search-index only (homepage domain only) |
| Mental health | Project Healthy Minds | projecthealthyminds.com | https://www.projecthealthyminds.com/get-involved/brand-partnerships ; https://projecthealthyminds.com/corporate-coalition | none found | ~5–10 | No | Search-index only |
| Youth | Boys & Girls Clubs of America | bgca.org | Back-to-school partner releases, e.g. https://www.bgca.org/news-stories/2025/July/corporations-unite-in-action-to-support-americas-youth/ | **Partner promotions page** /about-us/our-partners/partner-promotions (seen only on staging host https://stg.bgca.org/about-us/our-partners/partner-promotions; live URL presumably https://www.bgca.org/about-us/our-partners/partner-promotions) — found (unconfirmed live) | ~20 per seasonal release | Partial | Search-index only (staging URL) |
| Youth | Big Brothers Big Sisters of America | bbbs.org | https://www.bbbs.org/?p=1146 (partnership page; slug not surfaced) | none found | ? | No | Search-index only |
| Youth | Save the Children US | savethechildren.org | https://www.savethechildren.org/us/about-us/become-a-partner/corporations ; https://savethechildren.org/us/about-us/become-a-partner/corporations/featured-partners | **https://www.savethechildren.org/us/about-us/become-a-partner/corporations/cause-marketing/cause-marketing-partners** — found | ~20–40 | Yes (e.g. Olivela 20% of proceeds) | Search-index only |
| Youth | Girl Scouts of the USA | girlscouts.org | https://girlscouts.org/en/support-us/invest/our-partners.html | none found nationally (council cause-marketing guidance PDF: https://www.girlscoutsccc.org/content/dam/girlscoutsccc-redesign/documents/Cookie_Related_IP_and_Cause_Marketing_03_2025.pdf) | ~20 | No | Search-index only |
| Youth | Special Olympics | specialolympics.org | https://specialolympics.org/get-involved/partners-of-the-movement/corporate-partners | none found | ~30 tiered | No | Search-index only |
| Youth | UNICEF USA | unicefusa.org | https://unicefusa.org/about-unicef-usa/partnerships | **https://unicefusa.org/specialoffers** (special offers/promotions) ; holiday partners story https://www.unicefusa.org/stories/partners-stand-hope-unicef-holiday-season — found | ~5–15 | Partial | Search-index only |
| Youth | Toys for Tots | toysfortots.org | https://www.toysfortots.org/corporate-sponsors/ ; https://www.toysfortots.org/corporate-sponsors/sponsorship-levels/national-corporate-donors/ ; https://www.toysfortots.org/corporate-sponsors/sponsorship-levels/national-corporate-event-sponsors/ | partners page only (CCVs require licensing agreement; sponsors $25k+) | likely 100+ national sponsors | No | Search-index only |
| Youth | Child's Play | childsplaycharity.org | none found (sponsor tiers exist; partner profile e.g. Hi-Rez) | none found | ? | No | Not confirmed |
| Youth | Baby2Baby | baby2baby.org | https://baby2baby.org/become-a-sponsor | none found (2024 annual report lists sponsors: https://baby2baby.org/wp-content/uploads/2025/04/2024_Baby2Baby_Annual_Report.pdf) | many in annual report | No | Search-index only |
| Youth | Cradles to Crayons | cradlestocrayons.org | https://www.cradlestocrayons.org/boston/take-action/fund-the-cause/corporate-partnerships/ (also /chicago/, /philadelphia/) | none found | logos (count unknown) | No | Search-index only |
| Youth | Pajama Program | pajamaprogram.org | Brand Partnerships https://pajamaprogram.org/?p=29 | none found | ~10 | Partial | Search-index only |
| Environment/housing (bonus) | Habitat for Humanity | habitat.org | https://www.habitat.org/about/partners | **https://www.habitat.org/about/partners/cause-marketing** — found; plus annual holiday releases e.g. https://www.habitat.org/newsroom/2025/habitat-humanitys-corporate-partners-support-building-more-prosperous-and-vibrant | ~20–40 | Yes (e.g. $50 per thermostat up to $100k; 3% of gift card) | Search-index only |
| Animal welfare (bonus) | ASPCA | aspca.org | Strategic Cause Partnerships https://www.aspca.org/about-us/strategic-cause-partnerships/becoming-business-ambassador | none found (press releases per partner) | ~10–20 | Partial (e.g. Walker's $100k min) | Search-index only |
| Animal welfare (bonus) | Best Friends Animal Society | bestfriends.org | https://bestfriends.org/corporate-partners ; https://bestfriends.org/stories/more-features/corporate-partners?page=1 | none found | ~20–30 | No | Search-index only |
| Disaster relief (bonus) | American Red Cross | redcross.org | https://www.redcross.org/donations/companies-and-foundations/cause-marketing.html | Required consumer disclosures doc (2019): https://www.redcross.org/content/dam/redcross/donations/CRM_Resources_RCO_page_-_Required_Consumer_Disclosures_1.18.19.docx ; cause-marketing resources https://www.redcross.org/donations/companies-and-foundations/cause-marketing-resources.html ; holiday partner news https://www.redcross.org/about-us/news-and-events/news/2026/2026-holiday-partners-support-the-red-cross.html — found (rules plus annual partner list) | ~5–20 per holiday list | Partial | Search-index only |

### Charities from the brief NOT searched (search budget exhausted)
Listed with home domain only; partner/disclosure URLs still to find. Domains are the well-known official ones, not checked this session.

| Cause | Charity | Website | Status |
|---|---|---|---|
| Education | Teach For America | teachforamerica.org | Not searched |
| Education | Communities In Schools | communitiesinschools.org | Not searched |
| Education | Pencils of Promise | pencilsofpromise.org | Not searched |
| Education | Girls Who Code | girlswhocode.com | Not searched |
| Education | Code.org | code.org | Not searched |
| Education | Junior Achievement USA | jausa.ja.org | Not searched |
| Education | Treasures 4 Teachers | treasures4teachers.org | Not searched |
| Education | Scholastic-linked (Scholastic Book Clubs / Book Fairs giving) | scholastic.com | Not searched |
| Education | Kinder/early-ed foundations (unspecified) | ? | Not searched |
| Hunger | Action Against Hunger USA | actionagainsthunger.org | Not searched |
| Hunger | City Harvest | cityharvest.org | Not searched |
| Hunger | Feeding Children Everywhere | feedingchildreneverywhere.org | Not searched |
| Hunger | Food bank networks (e.g. Greater Chicago Food Depository, LA Regional Food Bank) | various | Not searched |
| Children's health | Pediatric Cancer Research Foundation | pcrf-kids.org | Not searched |
| Children's health | Starlight Children's Foundation | starlight.org | Not searched |
| Children's health | Boston Children's Hospital | childrenshospital.org | Not searched |
| Children's health | Children's Hospital of Philadelphia (CHOP) | chop.edu | Not searched |
| Children's health | Shriners Children's | shrinerschildrens.org | Not searched |
| Youth | YMCA of the USA | ymca.org | Not searched (search blocked by budget) |



Desk research only. No brand lists were scraped.

**Verification status. Read this first.** Every row is **unverified**. WebFetch to charity sites failed with DNS "ENOTFOUND", because the hosts are outside this session's allowed network: komen.org, bcrf.org, nationalbreastcancer.org, cancer.org, redcross.org, nature.org, woundedwarriorproject.org and bestfriends.org all failed. curl through the proxy was also refused (403) for bcrf.org and others. I stopped trying more hosts, as the tool instructed. The shared WebSearch budget (200 calls a turn) then ran out partway through.
- URLs below were **seen in search-engine results** (title + URL + snippet). Mechanics and amounts in the notes come from search snippets only.
- "—" means no URL was located in the searches run, not that none exists.
- To verify: allow the charity hosts in the environment's network settings (or run from the VPS), then fetch each URL once at no more than 1 request per 2 seconds per site.

Status key: **D** = page that appears to list campaigns with mechanics or amounts (disclosure-type); **P** = partners or cause-marketing program page only; **N** = nothing located.

| Cause | Charity | Website | Corporate partners URL | Disclosure URL | Est. brands named | Mechanics/amounts shown? | Verified? |
|---|---|---|---|---|---|---|---|
| Health (breast cancer) | Breast Cancer Research Foundation | bcrf.org | https://www.bcrf.org/partners/ | D: per-brand pages, e.g. https://www.bcrf.org/partners/vineyard-vines/ , https://www.bcrf.org/partners/chicos/ , https://www.bcrf.org/partners/bushbalm-pro/ , https://www.bcrf.org/partners/aliceandolivia/ ; guidelines https://www.bcrf.org/wp-content/uploads/2026/07/BCRF-Partnership-Guidelines-2026.pdf | Likely 50-100+ (one page per partner) | Yes in snippets ($0.05/unit up to $50k Brillo; 10% Sept-Dec Vineyard Vines; $100k min Bushbalm; $1/case gloves) | Unverified (host blocked) |
| Health (cancer) | American Cancer Society | cancer.org | https://www.cancer.org/about-us/our-partners/cause-marketing.html | D: https://www.cancer.org/about-us/our-partners/partners-promotions.html | Unknown, list of promotions | Yes in snippets (Cascade $5/cart; NFL Crucial Catch 100%) | Unverified (host blocked) |
| Health (Alzheimer's) | Alzheimer's Association | alz.org | https://www.alz.org/get-involved-now/our-partners-sponsors/cause_marketing | D: same page with per-partner subpages, e.g. .../cause_marketing/cutco , .../welspun , .../wayforth , .../hermes-of-paris , .../edward_jones | ~10-30 partner subpages | Yes (Cutco 10% of engraved purple items, $100k min, June 2026) | Unverified (search only) |
| Health (breast cancer) | Susan G. Komen | komen.org | https://komen.org/how-to-help/support-our-partners/become-a-partner/form/ (form); legacy partner pages e.g. https://ww5.komen.org/Partners/ProFlowersAndProvideCommerce.aspx | Best-practice PDF https://www.komen.org/wp-content/uploads/Five-Best-Practices-for-Transparent-Cause-Marketing-Final.pdf ; current partner/promotion list URL not located (news: https://www.komen.org/news/shop-for-the-cure-susan-g-komen-launches-2025-program-with-partners-committed-to-supporting-the-breast-cancer-community/) | Shop for the Cure 2025 list (count unknown) | Press release names partners; mechanics unknown | Unverified (host blocked) |
| Health (breast cancer) | National Breast Cancer Foundation | nationalbreastcancer.org | Press: https://www.nationalbreastcancer.org/press-release/shoppinggives-announces-breast-cancer-awareness-coalition-benefitting-national-breast-cancer-foundation/ ; https://www.nationalbreastcancer.org/press-release/national-breast-cancer-foundation-launches-charitable-partner-learning-center/ | N (partners listing URL not located) | Unknown (ShoppingGives coalition = many small brands) | Unknown | Unverified (host blocked) |
| Health (T1D) | Breakthrough T1D (JDRF) | breakthrought1d.org | https://www.breakthrought1d.org/about/corporate-partnerships/cause-marketing/ | P (acknowledges partners by commitment level) | Unknown | Program terms ($100k national min) | Unverified |
| Health (heart) | American Heart Association | heart.org | Newsroom: https://newsroom.heart.org/news/retailers-nationwide-support-heart-and-stroke-health-through-annual-life-is-why-campaign ; https://newsroom.heart.org/news/national-retailers-support-heart-and-stroke-health-through-annual-life-is-whyTM-campaign | P (Life is Why checkout campaign retailer lists in press releases) | ~10-30 retailers a year | Checkout mechanic; amounts unknown | Unverified |
| Health (HIV) | (RED) | red.org | https://red.org/partners ; https://www.red.org/partnerships/ | P (partner list, product-linked) | ~20-40 logos | Unknown | Unverified |
| Health (cancer) | LIVESTRONG | livestrong.org | https://livestrong.org/who-we-are/corporate-partners | P | Unknown | Unknown | Unverified |
| Health (men's) | Movember | us.movember.com | https://us.movember.com/faq?view=243 (cause-related marketing policy) | N | Unknown | Policy only | Unverified |
| Health (autism) | Autism Speaks | autismspeaks.org | https://www.autismspeaks.org/corporate-partner ; https://www.autismspeaks.org/become-partner | P | Unknown | Unknown | Unverified |
| Health (blood cancer) | Leukemia & Lymphoma Society | lls.org | — | N | — | — | Not located |
| Health/inclusion | Special Olympics | specialolympics.org | https://specialolympics.org/get-involved/partners-of-the-movement/corporate-partners ; https://www.specialolympics.org/corporate-partnerships-with-special-olympics | P; state example https://www.specialolympicsva.org/cause-related-marketing | ~20-40 logos | Some (Aerie point-of-sale July 8-31; J&J match up to $100k; P&G commissary promotion) | Unverified |
| Health (children) | St. Jude | stjude.org | https://www.stjude.org/get-involved/other-ways/partner-with-st-jude/business-resources-for-cause-marketing.html | N (partner list URL not located) | — | — | Unverified |
| Environment | World Wildlife Fund (US) | worldwildlife.org | Transparency reports: https://assets.worldwildlife.org/www-prd/documents/Updated_Final_FY24_-_WWFUS_Corporate_Transparency_Report.pdf ; FY23 https://files.worldwildlife.org/wwfcmsprod/files/Publication/file/3zszlhtcz7_FY23_WWFUS_Corporate_Transparency_Report_Final_.pdf | D: annual report lists every partner by type, with cause-marketing mechanics; guidelines https://assets.worldwildlife.org/www-prd/documents/1ta4vm21m6_WWF_Cause_Marketing_Guidelines.pdf | ~50-100 partners a year | Yes (WallBottle $3/purchase; Banana Republic points; Marriott Bonvoy) | Unverified |
| Environment | The Nature Conservancy | nature.org | https://nature.org/en-us/about-us/who-we-are/how-we-work/working-with-companies/cause-marketing/marketing-partnership ; https://www.nature.org/Disney | D likely (cause-marketing section with per-campaign pages) | Unknown | Unknown | Unverified (host blocked) |
| Environment | National Wildlife Federation | nwf.org | https://www.nwf.org/About-Us/Partners-and-Supporters/Corporate-Relationships | P/D? (corporate relationships page) | Unknown | Unknown | Unverified |
| Environment | Surfrider Foundation | surfrider.org | https://www.surfrider.org/partnerships/about | P | Unknown | Unknown | Unverified |
| Environment | Ocean Conservancy | oceanconservancy.org | https://oceanconservancy.org/about/partners ; https://oceanconservancy.org/corporate-support ; https://oceanconservancy.org/donate/shop-to-give | P, plus Shop to Give (brand list) ; guidelines https://oceanconservancy.org/wp-content/uploads/2017/04/oc-guidelines-for-marketing.pdf | Shop to Give likely 20-50 brands | Unknown | Unverified |
| Environment | Rainforest Alliance | rainforest-alliance.org | https://www.rainforest-alliance.org/for-business/cause-marketing/ | P; examples https://www.rainforest-alliance.org/business/marketing-sustainability/marketing-examples-from-partner-companies/ ; guidelines https://rainforest-alliance.org/business/cause-marketing-guidelines | ~10-20 examples (many non-US) | Some | Unverified |
| Environment (water) | Water.org | water.org | https://water.org/partners/funding-partners/ ; https://water.org/about-us/ways-donate/cause-marketing/ | D likely: https://water.org/about-us/ways-donate/shop-support/ (shop-to-support brand list) | Shop list likely 20-60 brands | Likely ($ or % per product) | Unverified |
| Environment (water) | charity: water | charitywater.org | https://www.charitywater.org/brand-partnerships | P | ~10-30 logos | Some (Uniqlo bag fee) | Unverified |
| Environment | Coral Reef Alliance | coral.org | https://coral.org/ways-to-give/partners ; https://coral.org/corporate-partners/ | P | ~10-20 | Some | Unverified |
| Environment | Trees for the Future | trees.org | https://trees.org/corporate-sponsorships | P | Unknown | Tiers only | Unverified |
| Environment | One Tree Planted | onetreeplanted.org | https://onetreeplanted.org/products/corporate-sustainability | P (partner list page not located) | Very large (thousands of tree-per-sale partners) | Typically $1 = 1 tree | Unverified |
| Environment | Xerces Society | xerces.org | Fact sheet https://xerces.org/sites/default/files/2019-10/Xerces%20Business%20Partnership%20Fact%20Sheet.pdf | N | — | — | Unverified |
| Environment | Pollinator Partnership | pollinator.org | https://www.pollinator.org/nappc/partners | P | ~20-40 logos | No | Unverified |
| Environment | Plastic Bank | plasticbank.com | Blog only: https://plasticbank.com/blog/crafting-purposeful-marketing/ | N | — | — | Unverified |
| Environment | Oceana | oceana.org | Deck: https://oceana.org/wp-content/uploads/sites/18/2024/07/Website-Deck.pdf | N | — | — | Unverified |
| Environment | Waterkeeper Alliance | waterkeeper.org | — | N | — | — | Not located |
| Environment | National Park Foundation | nationalparks.org | — (old archived page only) | N | ~50 partners (2019 claim) | — | Not located |
| Environment | National Forest Foundation | nationalforests.org | — | N | — | — | Not located |
| Environment | Arbor Day Foundation | arborday.org | — | N | — | — | Not located |
| Environment | Conservation International | conservation.org | — | N | — | — | Not located |
| Environment | Sierra Club Foundation | sierraclubfoundation.org | — | N | — | — | Not located |
| Environment | NRDC | nrdc.org | — | N | — | — | Not located |
| Environment | EARTHDAY.ORG | earthday.org | — | N | — | — | Not located |
| Environment | American Forests | americanforests.org | — | N | — | — | Not located |
| Environment | Eden Reforestation Projects | eden-plantingtrees.org | — | N | — | — | Not located |
| Environment | Protect Our Winters | protectourwinters.org | — | N | — | — | Not located |
| Environment | Leave No Trace | lnt.org | — | N | — | — | Not located |
| Environment | 5 Gyres | 5gyres.org | — | N | — | — | Not located |
| Environment | National Audubon Society | audubon.org | — | N | — | — | Not located |
| Animal welfare | ASPCA | aspca.org | https://www.aspca.org/about-us/strategic-cause-partnerships ; https://www.aspca.org/about-us/strategic-cause-partnerships/becoming-business-ambassador | D likely (Strategic Cause Partnerships lists partners and offers, e.g. BuzzRx $1 per use); https://www.aspca.org/about-us/strategic-cause-partnerships/amazon-aspca | ~20-40 partners | Yes in snippets (BuzzRx $1/save) | Unverified |
| Animal welfare | Best Friends Animal Society | bestfriends.org | https://bestfriends.org/corporate-partners | P (partner list: Blue Buffalo, Purina, Pedigree, Walmart, Uber Eats...) | ~20-40 | Unknown | Unverified (host blocked) |
| Animal welfare | Humane World for Animals (ex-HSUS) | humaneworld.org | https://www.humaneworld.org/en/partner-us | P | Unknown | Terms ($25k min) | Unverified |
| Animal welfare | North Shore Animal League America | animalleague.org | https://www.animalleague.org/get-involved/become-a-corporate-partner/ | P | Unknown | Terms ($10k guaranteed min) | Unverified |
| Animal welfare | American Humane | americanhumane.org | https://www.americanhumane.org/support-our-work/corporate-giving/partner-with-us/ ; https://www.americanhumane.org/support-our-work/corporate-giving/ | P | Unknown | Lists program types | Unverified |
| Animal/multi | Greater Good Charities | greatergood.org | https://greatergood.org/get-involved#fundraise | P | Unknown | % of sales and round-up offered | Unverified |
| Animal welfare | Wildlife Conservation Society | wcs.org | https://www.wcs.org/corporations/cause-marketing ; https://www.wcs.org/corporations/sponsorship | P | Unknown | Unknown | Unverified |
| Animal welfare | Petco Love | petcolove.org | — | N | — | — | Not located |
| Animal welfare | Bissell Pet Foundation | bissellpetfoundation.org | — | N | — | — | Not located |
| Animal welfare | RedRover | redrover.org | — | N | — | — | Not located |
| Animal welfare | Defenders of Wildlife | defenders.org | — | N | — | — | Not located |
| Animal welfare | Jane Goodall Institute | janegoodall.org | — | N | — | — | Not located |
| Animal welfare | Mercy For Animals | mercyforanimals.org | — | N (unlikely to do product cause marketing) | — | — | Not located |
| Disaster | American Red Cross | redcross.org | https://www.redcross.org/donations/companies-and-foundations/cause-marketing.html | D: https://www.redcross.org/donations/companies-and-foundations/cause-marketing/sponsorship-and-marketing-campaigns.html ; also https://www.redcross.org/donations/companies-and-foundations/raise-funds-through-product-sales.html | ~15-30 campaigns | Yes in snippets (BMW/MINI $5/kit, $150k annual min; AA miles per $; Lyft round-up; Lowe's round-up) | Unverified (host blocked) |
| Disaster/housing | Habitat for Humanity | habitat.org | https://www.habitat.org/support/corporate-giving | D likely: https://www.habitat.org/about/partners/cause-marketing | ~20-40 (Floor & Decor checkout, Lowe's...) | Likely | Unverified |
| Disaster/poverty | CARE | care.org | https://www.care.org/about-us/strategic-partners/corporate-partnerships/ | D likely: https://www.care.org/about-us/strategic-partners/corporate-partnerships/cause-marketing-partners/ | ~10-25 | Some (Tiffany Infinite Strength 100% of profits, $3.8M) | Unverified |
| Disaster | Team Rubicon | teamrubiconusa.org | https://teamrubiconusa.org/how-to-get-involved/become-a-partner/ | D likely: https://teamrubiconusa.org/how-to-get-involved/become-a-partner/cause-marketing/ | ~10-30 | Some (eBay sellers 10%+) | Unverified |
| Disaster | GlobalGiving | globalgiving.org | https://support.globalgiving.org/hc/en-us/articles/360026161332-How-does-GlobalGiving-partner-with-corporations | N (learn articles only) | — | — | Unverified |
| Disaster | Direct Relief | directrelief.org | — | N | — | — | Not located |
| Disaster | World Central Kitchen | wck.org | — | N | — | — | Not located |
| Disaster | Americares | americares.org | — | N | — | — | Not located |
| Disaster | Good360 | good360.org | — | N | — | — | Not located |
| Disaster | Convoy of Hope | convoyofhope.org | — | N | — | — | Not located |
| Disaster | Samaritan's Purse | samaritanspurse.org | — | N | — | — | Not located |
| Disaster | All Hands and Hearts | hands.org | — | N | — | — | Not located |
| Disaster | Center for Disaster Philanthropy | disasterphilanthropy.org | — | N | — | — | Not located |
| Veterans | Wounded Warrior Project | woundedwarriorproject.org | https://woundedwarriorproject.org/corporate-giving ; https://woundedwarriorproject.org/sponsors | D likely: https://www.woundedwarriorproject.org/give-back/support-our-partners (partner offers with mechanics); checkout program https://www.woundedwarriorproject.org/corporate-giving/charity-checkout-campaign | ~30-60 | Yes in snippets (DEVIL-DOG $175k regardless of sales; Mojo $5 donation, 15% pass, Apr 2-May 25 2026) | Unverified (host blocked) |
| Veterans | USO | uso.org | https://www.uso.org/take-action/corporate-partners | P | ~50+ logos | Program types only | Unverified |
| Veterans | Fisher House Foundation | fisherhouse.org | https://www.fisherhouse.org/get-involved/ways-to-give/company-partnerships/ | P | Unknown | Unknown | Unverified |
| Veterans | Operation Gratitude | operationgratitude.com | https://www.operationgratitude.com/corporate-partnerships ; https://www.operationgratitude.com/partner-with-us | P | Unknown | Unknown | Unverified |
| Veterans | Homes For Our Troops | hfotusa.org | https://www.hfotusa.org/get-involved/support_our_mission/partner/ ; https://www.hfotusa.org/get-involved/support_our_mission/partner/partnership-and-corporate-philanthropy/design-a-cause-marketing-campaign/ | P | Unknown | Unknown | Unverified |
| Veterans | Team Red, White & Blue | teamrwb.org | https://teamrwb.org/partners | D-ish: per-partner pages, e.g. https://www.teamrwb.org/partners/the-generals-hot-sauce/ | ~20-40 | Yes ($7 per 3-pack; Yuengling cans $300k+) | Unverified |
| Veterans | Soldiers' Angels | soldiersangels.org | https://soldiersangels.org/ways-to-give/ | D likely: https://soldiersangels.org/ways-to-give/cause-related-marketing/ | ~10-30 projects | Some (Longtab Brewing portion of proceeds) | Unverified |
| Veterans | Stop Soldier Suicide | stopsoldiersuicide.org | Impact report https://stopsoldiersuicide.org/2022-impact-report | N | 450+ corporate partners (2022 claim) | — | Unverified |
| Veterans | Gary Sinise Foundation | garysinisefoundation.org | — | N | — | — | Not located |
| Veterans | Folds of Honor | foldsofhonor.org | — | N | — | — | Not located |
| Veterans | Hope For The Warriors | hopeforthewarriors.org | — | N | — | — | Not located |
| Veterans | Building Homes for Heroes | buildinghomesforheroes.org | — | N | — | — | Not located |
| Veterans | Tunnel to Towers | t2t.org | — | N | — | — | Not located |
| Poverty | United Way | unitedway.org | https://www.unitedway.org/corporate-partners ; https://www.unitedway.org/how-you-can-help/partner-with-us | P ; questionnaire https://www.unitedway.org/sites/default/files/2025-10/Corporate%20%26%20Cause%20Partnership%20Questionnaire_0.pdf | ~30-60 logos | Terms ($100k min, 10% of retail suggested) | Unverified |
| Poverty | The Salvation Army | salvationarmyusa.org | https://www.salvationarmyusa.org/usa-central-territory/corporate-partnerships/ ; https://www.salvationarmyusa.org/2026-annual-report/ | P | Unknown | Unknown | Unverified |
| Poverty/hunger | Feed the Children | feedthechildren.org | https://www.feedthechildren.org/campaigns/put-child-hunger-to-bed/ | P (national cause campaign) | Unknown | Unknown | Unverified |
| Poverty | Dress for Success | dressforsuccess.org | Affiliate page https://midfairfieldcounty.dressforsuccess.org/get-involved/corporate-partnerships/ (national page not located) | P | Unknown | Some (Talbots 30% net proceeds) | Unverified |
| Poverty | Kiva | kiva.org | https://www.kiva.org/lp/try-kiva-partnership | P | Unknown | No | Unverified |
| Equity | GLAAD | glaad.org | — (only https://www.glaad.org/manhattan/getinvolved) | N | — | — | Not located |
| Poverty | Goodwill Industries | goodwill.org | — | N | — | — | Not located |
| Youth/housing | Covenant House | covenanthouse.org | — | N | — | — | Not located |
| Equity | NAACP Legal Defense Fund | naacpldf.org | — | N | — | — | Not located |
| Equity (LGBTQ) | It Gets Better Project | itgetsbetter.org | — | N | — | — | Not located |
| Equity (LGBTQ) | Hetrick-Martin Institute | hmi.org | — | N | — | — | Not located |
| Disaster/other (added) | Mercy Corps | mercycorps.org | — | Guidelines https://www.mercycorps.org/who-we-are/cause-marketing-guidelines | — | Policy | Unverified |
| Other (added) | American Association for Cancer Research | aacr.org | — | https://www.aacr.org/CauseMarketing | Unknown | Unknown | Unverified |
| Education (added; overlaps other list) | DonorsChoose | donorschoose.org | — | Guidelines https://help.donorschoose.org/hc/en-us/articles/202002863-Cause-marketing-and-commercial-co-venture-guidelines | — | Policy | Unverified |

### Counts
- Charities listed: 96 (93 from the brief + 3 added).
- D (disclosure-type page with campaign mechanics, or a per-partner page family): 14 (BCRF, ACS, Alzheimer's Assn, WWF-US transparency report, Red Cross, WWP, ASPCA, Habitat, CARE, Team Rubicon, Team RWB, Soldiers' Angels, Water.org shop page, TNC). Komen has a 2025 Shop for the Cure list but the current URL was not located. All 14 are unverified.
- P (partners or program page only): 32.
- N (nothing located or policy only): 50, many because the search budget ran out before they were searched individually.

### Gaps to close once network/search allows
1. Fetch every D page to confirm it exists and to count brands.
2. Search individually for the N rows, especially Komen's current partner list, NBCF partners, St. Jude partners, Gary Sinise Foundation, Folds of Honor, Tunnel to Towers, Petco Love, Arbor Day, One Tree Planted's partner directory, National Park Foundation, NFF and LLS.
3. Hosts that must be allowed for verification (seen failing): komen.org, bcrf.org, nationalbreastcancer.org, cancer.org, redcross.org, nature.org, woundedwarriorproject.org, bestfriends.org. The others are probably blocked too.


