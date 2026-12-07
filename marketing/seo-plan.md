# Unicorncat SEO plan

December 2026. Grounded in measured studies (Pew, Ahrefs, Seer Interactive, Gartner, 6sense, Google's own documentation), not SEO-blog folklore. Sources at the bottom.

## The honest frame

1. SEO is the third channel for a consultancy like this, behind referrals and LinkedIn. Professional-services buyer research (Hinge, 6sense, TaxDome 2025) has referrals as the top discovery channel; buyers contact firms about 61% of the way through their decision. Search is how a shortlisted firm gets validated, so the site's job is to survive scrutiny more than to generate cold traffic.
2. Informational-content clicks have collapsed. Pew (Jul 2025): with an AI summary on the page, users clicked a result in 8% of visits vs 15% without. Seer (Sep 2025): organic CTR on informational queries with AI Overviews fell 61%. Ahrefs (Dec 2025): position-1 CTR down 58% on AIO queries. "What is RAG" explainers are the worst investment available.
3. Bottom-funnel still works. AI Overviews appear on only 8% of commercial and 5% of transactional queries (Seer 2026), and bottom-funnel pages convert at roughly 25x top-of-funnel content (4.78% vs 0.19%, Search Engine Journal client data). The three service pages are the right SEO asset class.
4. Getting cited by ChatGPT is mostly the same work as ranking in Google: 88% of ChatGPT's citations come from the search index (Ahrefs, 1.4M prompts). Descriptive titles and slugs that match how a question is asked, clear headings, pages updated within the year. AI referral traffic is real but small today (0.1-0.3% of visits across several panels) and underreported.
5. Timeline honesty: only 1.74% of new pages reach Google's top 10 within a year (Ahrefs, 1M URLs). Low-competition long-tail can rank in weeks; anything competitive takes 6-12+ months. Nothing on this site is measured today, so step one is measurement, or in a year there's no way to know if any of this worked.

## Do this week (about a half day total)

1. Google Search Console verification, plus a privacy-friendly analytics (Plausible, GoatCounter, or similar). GSC is the only free source of query and impression data. ~1 hour.
2. `@astrojs/sitemap` and a `public/robots.txt` that points at the sitemap. The config already sets `site`, so this is a 30-minute change.
3. Meta descriptions for the pages missing them: home, about, blog index, archives. Wire each post's `description` frontmatter into the head in `blog/[slug].astro`; the field already exists in the schema and goes nowhere. ~1 hour.
4. Canonical URL plus Open Graph and Twitter tags in `base.astro`. No ranking effect; it controls how links look in Slack and LinkedIn, which is where consultancy links actually travel. ~1 hour.
5. Organization JSON-LD on the homepage: name, logo, founders, LinkedIn sameAs. Helps brand disambiguation in the knowledge graph and in AI assistants. ~30 minutes.
6. Google Business Profile as a service-area business (Wyoming / Mountain West). Free, about an hour. Expect little from the local pack for B2B AI consulting, but GBP data also feeds Maps and assistants.

## This quarter

1. Point each service page at one buyable query and keep it updated: /chatbots at "custom AI chatbot built on your own data/documents", /training at "hands-on AI training for teams", /software at the long tail of "custom internal tools consultancy" phrasing. Freshness matters for LLM citation (90% of ChatGPT's most-cited pages were updated within the past year).
2. The AHC case study, when they approve details. First-hand, specific project write-ups are exactly what LLMs cite and what peer institutions search for. Highest-value single page available to this site.
3. Three to five Workbench posts on ultra-narrow questions you have first-hand answers to, bottom-funnel biased: what a custom AI chatbot costs, when AI is the wrong answer, what it takes to make decades of institutional records chatbot-ready. Signed by the author, genuinely edited; Google's scaled-content policy (Mar 2024) targets volume-for-rankings content, so the pipeline posts are fine only while each one is actually useful.
4. Earn a handful of real links: a link from AHC or UW (ask them), a Code4Lib Journal article or conference lightning talk about the build, open-source anything from the stack. A few genuine .edu and community links beat any quantity of directory submissions.
5. Link the archives page from somewhere (footer or services row) the day you want it indexed; it's currently invisible to crawlers by design.

## Skip, with reasons

1. llms.txt: measured to do nothing (no AI system reads it per Google's Mueller; SE Ranking found zero correlation with citations across 300k domains).
2. FAQ/HowTo schema for rich results: dead. Google restricted FAQ rich results in 2023 and confirmed they stopped appearing entirely as of May 2026.
3. Core Web Vitals optimization: Astro static output already passes; Google describes CWV as barely more than a tie-breaker.
4. A content treadmill, AI-written or not: the worst-hit query class, a documented policy risk, and off-brand.

## Query targets to validate

No SEO tool is connected, so these carry no invented volume numbers; they are intent guesses to check against GSC impressions after about three months.

| Query shape | Intent | Competition guess | Page |
|---|---|---|---|
| custom AI chatbot on your own data/documents | commercial | moderate | /chatbots |
| hands-on AI training for teams | commercial | moderate | /training |
| AI chatbot for university archives / collections | commercial | low | /archives |
| chat with archival collections (precedent searches) | informational | low | AHC case study |
| AI consulting Wyoming / Mountain West | local | low | home + GBP |

## Measurement

Monthly: GSC queries and impressions, analytics referrers including chatgpt.com and perplexity.ai, contact-form submissions by landing page. Judge the plan at 6 months on impressions and at 12 on leads; expect the referral network to out-produce search the whole first year.

## Sources

Pew Research Center (Jul 2025, 900-adult browsing panel); Ahrefs: AIO CTR update (Dec 2025), time-to-rank study (1M URLs), ChatGPT citation study (1.4M prompts), llms.txt study (137k sites); Seer Interactive AIO CTR series (Sep 2025, 2026 update); Semrush and SE Ranking AI-traffic panels (2026); Search Engine Journal bottom-funnel conversion data; Google Search Central (scaled content policy Mar 2024; FAQ rich result deprecation May 2026); Mueller/Splitt statements on CWV; Gartner B2B buyer surveys (2025-2026); G2 buyer behavior reports (2025-2026, vendor caveat); 6sense 2025 Buyer Experience Study; Hinge professional-services buyer research; Google Business Profile service-area documentation.
