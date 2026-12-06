# Distribution-built-in channels for small developers (2025–2026): mobile subscription apps + platform add-on marketplaces

> Research method note: WebFetch was blocked in this session (revenuecat.com, ppc.land not resolvable), so all findings below come from WebSearch result snippets/summaries. The shared web-search budget ran out after ~22 searches, so Q5 (Chrome) is thin and Q6 (WordPress/Atlassian/Workspace/templates/HubSpot/GHL/ChatGPT apps, India payouts) has no cited data. Many RevenueCat figures are via secondary write-ups of the 2026 report (pricepush.app newsletter, SaaStr, Medium, sqmagazine, 9to5Mac); treat exact decimals as "reported", verify on revenuecat.com/state-of-subscription-apps before publishing. Today = 2026-12-06.

## Q1. Mobile subscription market data (RevenueCat SOSA 2025/2026, Sensor Tower State of Mobile 2026)

### Takeaway
The subscription app market is large and growing (non-game app IAP $85.6B in 2025, now bigger than games) but heavily concentrated: only ~17% of new subscription apps reach $1k MRR within two years and ~4.6–5% reach $10k; new-app supply has exploded 7x since 2022 while 2025+ launches capture ~3% of revenue. Hard paywalls, longer trials, North American users and Photo & Video / Health & Fitness categories are the strongest levers; India/SEA users monetize ~5x worse per install.

### Cited Findings
**Market size / concentration**
- Sensor Tower State of Mobile 2026: 2025 IAP + paid app revenue = $167B across iOS + Google Play (+10.6% YoY); non-game apps $85.6B vs games $81.8B — first time apps out-earned games; app IAP grew 21% YoY — [PocketGamer.biz](https://www.pocketgamer.biz/global-mobile-in-app-purchase-revenue-hit-167bn-in-2025); [Sensor Tower press release](https://sensortower.com/press/press-release-boosted-by-gen-ai-services-consumers-spent-more-money-in-apps-than-games-for-first-time)
- GenAI app IAP revenue more than tripled to >$5B in 2025 (TechCrunch); Marketing Dive cites $4.33B (+254%); ChatGPT alone ~$3.4B IAP — sources differ on category definition — [TechCrunch](https://techcrunch.com/2026/01/21/consumers-spent-more-on-mobile-apps-than-games-in-2025-driven-by-ai-app-adoption); [Marketing Dive](https://marketingdive.com/news/microdrama-apps-stand-out-on-mobile-heres-what-the-numbers-say/812610)
- Short-drama apps +115% YoY to ~$2.98B; Books/comics $4.2B (−1%); livestreaming −9% — [9to5Mac summary of Sensor Tower](https://9to5mac.com/2026/01/21/sensor-towers-state-of-mobile-2026-tiktok-dominates-ai-apps-surge-games-lose-ground/)
- RevenueCat SOSA 2026 dataset: 115,000+ apps, $16B+ revenue, >1B transactions, covering FY2025 — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps); [SaaStr](https://www.saastr.com/the-top-10-learnings-from-revenuecats-state-of-subscription-apps-how-115000-mobile-apps-deliver-16b-in-revenue-whats-working-whats-quietly-killing-growth/)
- Top 25% of apps grew revenue 80% YoY while bottom 25% shrank 33% — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps)
- Apps launched before 2020 generate ~69% of subscription revenue; apps launched 2025 or later ~3% — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps); [DEV Community](https://dev.to/axrisi/app-economy-2026-why-new-apps-get-3-of-subscription-revenue-3cj8)
- New subscription app launches: ~2,000/month (Jan 2022) → 14,700+/month (Jan 2026); iOS = ~77% of new subscription launches (up from ~67% in 2023) — [RevenueCat SOSA 2026 coverage](https://arpubrothers.com/blog/revenuecat-subscription-app-report-2026/)

**Share of apps reaching revenue milestones**
- SOSA 2026: share of new apps reaching $1,000 monthly revenue within two years fell from 19% (2024) to 17% (17.3%) in 2025 — [9to5Mac](https://9to5mac.com/2026/03/04/new-report-looks-into-the-sustainability-of-the-subscription-app-market-for-2026/); [Floot](https://floot.com/blog/app-store-statistics)
- SOSA 2026: share of new apps crossing $10,000/month fell from 5.3% (2024) to 4.6% (2025) — [RevenueCat SOSA 2026 insights](https://www.revenuecat.com/sosa-26-insights) (via search summary)
- SOSA 2025 (March 2025): ~5% of apps exceed $10k monthly revenue within two years; top 5% of apps earn ~500x the revenue of the bottom 95% — [Sherwood News](https://sherwood.news/tech/data-shows-most-new-apps-dont-just-fail-they-completely-bomb/); [TechRepublic](https://www.techrepublic.com/article/news-apps-revenue-developers/)
- SOSA 2024 (March 2024): only 3.5% of apps reach $10k MRR; majority never reach $1k — [TechCrunch, 2024-03-12](https://techcrunch.com/2024/03/12/most-subscription-mobile-apps-dont-make-money-new-report-shows/)
- Average/median monthly revenue of all apps one year after launch ≈ $72 (reported as median by secondary sources; unconfirmed) — [Floot](https://floot.com/blog/app-store-statistics)
- Photo & Video had the highest share of new apps crossing $1k MRR (21.4%); Business category 14.7% — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps) (via search summary)

**Conversion / paywalls / trials**
- Hard paywalls convert ~5x better than freemium (download-to-paid) — [SaaStr](https://www.saastr.com/the-top-10-learnings-from-revenuecats-state-of-subscription-apps-how-115000-mobile-apps-deliver-16b-in-revenue-whats-working-whats-quietly-killing-growth/)
- >50% of free-trial cancellations happen on day 0 — [RevenueCat SOSA 2026 coverage](https://arpubrothers.com/blog/revenuecat-subscription-app-report-2026/)
- Trials 17+ days: median trial-to-paid 42.5% vs 25.5% for ≤4-day trials (all categories); Health & Fitness: 5–9 day trials 46.8% vs 10–16 day 40.4% — [RevenueCat free-trial-length blog](https://www.revenuecat.com/blog/growth/free-trial-length) (via search summary)
- Health & Fitness median trial-to-paid 37.7% (top quartile >51.4%); Travel and H&F have highest median trial conversion — [Sahha.ai](https://sahha.ai/blog/health-app-monetization-first-month/) citing RevenueCat
- Median download-to-trial 6.9%; download-to-paid within 35 days 2.9% (reported H&F context) ; revenue per install $0.48 (D14) → $0.66 (D60) — [Sahha.ai](https://sahha.ai/blog/health-fitness-app-market-2026/) citing RevenueCat
- Download-to-paid by region: North America 2.6% (one source says 2.8%), Western Europe 2.0%, India/SEA 1.4% — [pricepush.app](https://pricepush.app/blog/revenuecat-sosa-2026-pricing-localization-insights); [pricepush newsletter](https://newsletter.pricepush.app/p/i-read-all-336-pages-of-revenuecats)
- ~31% of Google Play cancellations are involuntary billing failures — [RevenueCat SOSA 2026 coverage](https://arpubrothers.com/blog/revenuecat-subscription-app-report-2026/)

**Pricing**
- North America median prices (identical across stores): $6.99 weekly, $9.99 monthly, $39.99 yearly — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps)
- Global medians: yearly $34.80 (up from $31.60), monthly ~$10, weekly $5.99 — [Medium (Chuvak Pavel)](https://chuvak-pavel.medium.com/state-of-app-monetization-2026-key-trends-from-revenuecat-and-adapty-8bdc23a4bb6f)
- India/SEA medians: annual $18.32 vs $39.99 NA; monthly $3.75 vs $9.99 NA — [pricepush.app](https://pricepush.app/blog/revenuecat-sosa-2026-pricing-localization-insights)
- Weekly plans' share of revenue rose from 43.3% (two years earlier) to 55.5% in 2025 (secondary claim — likely refers to a subset such as new/high-growth apps; verify) — [Medium (Chuvak Pavel)](https://chuvak-pavel.medium.com/state-of-app-monetization-2026-key-trends-from-revenuecat-and-adapty-8bdc23a4bb6f)

**Revenue per install / LTV / retention**
- D60 revenue per install (median): North America $0.55 vs India/SEA $0.11 (~5x gap); Google Play NA $0.26, Google Play India/SEA $0.04 — [pricepush.app](https://pricepush.app/blog/revenuecat-sosa-2026-pricing-localization-insights); [pricepush newsletter](https://newsletter.pricepush.app/p/i-read-all-336-pages-of-revenuecats)
- Year-one value per paying user: North America $32 vs India/SEA $14 (~2.3x) — [pricepush.app](https://pricepush.app/blog/revenuecat-sosa-2026-pricing-localization-insights)
- Health & Fitness median revenue per payer after one year $35.64 — [Sahha.ai](https://sahha.ai/blog/health-fitness-app-market-2026/)
- Annual-plan first-year retention fell from 31% to 28% (all categories) — [Sahha.ai](https://sahha.ai/blog/health-fitness-app-market-2026/) citing RevenueCat
- AI-powered apps earn ~41% more revenue per payer but churn ~30% faster — [ppc.land](https://ppc.land/ai-apps-earn-41-more-per-user-but-churn-30-faster-revenuecat-finds/) (title/snippet)

### Inferences
- "Typical" outcome for a new subscription app is <$100/month; the $5.7k/month target is a top ~5–7% outcome (between the 17% $1k line and 4.6% $10k line).
- Because NA D60 RPI is ~$0.55 (App Store), reaching ~$5,700/month in new-cohort revenue roughly implies ~10,000+ new NA installs/month sustained (before renewals compound), or ~50,000 India/SEA installs — this is why paid UGC/ads or organic virality is necessary.
- Math for target (₹5 lakh ≈ $5,700 net): after Apple/Google 15% small-business commission, need ~$6,700 gross/month. Examples: ~2,000 annual subs at $39.99 (≈$6.7k/month amortized) OR ~700 monthly subs at $9.99 OR ~250 active weekly subs at $6.99 (≈$7.5k/month). With 2.6% download-to-paid in NA, ~700 net new paying users/month ≈ ~27,000 installs/month for a monthly-plan app before churn.

### Gaps
- Could not open RevenueCat primary page; category-by-category medians for education/productivity/utilities and exact $100k MRR share not confirmed.
- No Appfigures 2025/2026 "share of apps above $X" figure found yet.

## Q2. Known indie / small-team subscription apps making $10k–$500k+/month, and their growth tactics

### Takeaway
The breakout consumer-app wins of 2024–2026 (Cal AI, Umax, RizzGPT/Plug AI, Quittr, Bible Chat) share a formula: a single "camera/AI magic moment" or identity/self-improvement promise, a hard paywall with weekly/annual plans, and distribution bought through fixed-fee TikTok/Instagram creator networks rather than store search. Revenue figures are mostly founder-reported or third-party estimates and conflict across sources; the scale of marketing spend (mid-six figures to $1M+/month at Cal AI) shows the formula is capital- and creative-intensive once past early traction.

### Cited Findings
**Cal AI (AI calorie counter from food photos; founders Zach Yadegari & Henry Langmack, teens)**
- Month 1 revenue ~$28k, month 2 ~$115k; ~$1M MRR at month 6; ~$2M/month via influencer marketing; reported $5.7M monthly revenue by Jan 2026 with >$1M/month ad spend (secondary case study) — [Superframeworks case study](https://superframeworks.com/case-study/cal-ai)
- Latka (founder interview May 2025): ~250 influencers paid a fixed monthly fee to post on TikTok/Instagram; "mid-six figures" monthly marketing spend; Latka lists $35M 2025 revenue — figures conflict with founder saying "a little over 10 [M]" collected YTD in May 2025 — [Latka interview](https://getlatka.com/companies/calai.app/interviews/cal-ai-zach-yadegari-2025)
- Fortune (Sept 2025): ~$30M projected annual revenue; Superframeworks: 30 employees, 15M+ downloads by late 2025 — [Fortune](https://fortune.com/2025/09/27/gen-z-founder-treats-college-like-vacation-30-million-app-by-18/)
- Acquired by MyFitnessPal (March 2026; terms not found) — [Superframeworks](https://superframeworks.com/case-study/cal-ai) (title: "$0 to $50M+ ARR in 18 Months — Then Acquired by MyFitnessPal")
- Starter Story estimated $2M/month (Oct 2024, estimate) — [Starter Story](https://www.starterstory.com/cal-ai-breakdown)

**Blake Anderson portfolio (Umax, RizzGPT/Plug AI, co-founder Cal AI, partner in Quittr)**
- Umax (AI looksmaxxing face rating): 10M+ downloads, ~$500k monthly revenue, ~$700k/month at peak (podcast transcript); another interview "still doing 350–400k a month" — [Whop blog](https://whop.com/blog/looksmaxxing-blake-anderson/); [Scale Nuggets](https://scalenuggets.beehiiv.com/p/23yearold-whos-making-11myear-ai-apps)
- RizzGPT (renamed Plug AI): 3M+ downloads, ~$200k monthly revenue (self-reported, 2024-era) — [Stormy.ai case study](https://stormy.ai/blog/riz-gpt-influencer-marketing-case-study); [Whop blog](https://whop.com/blog/looksmaxxing-blake-anderson/)

**Quittr (porn-quitting app; founder Alex Slater, 19)**
- Starter Story (Dec 2024): ~$50k/month — [Starter Story](https://www.starterstory.com/quittr-breakdown)
- After Blake Anderson partnered to scale marketing: reportedly $40k in a single day and ~$300k monthly revenue (App Mafia blog; self-promotional source) — [il.ly App Mafia blog](https://il.ly/blog/app-mafia); vc.ru headline "$35k/day" — [vc.ru](https://vc.ru/growth/1762617-kak-quittr-dorosli-do-35k-den)
- Pricing: monthly $9.99–$14.99, yearly $19.99–$29.99, lifetime $49.99; Adapty estimates ~$20k/month (estimate disagrees sharply with self-reports) — [Adapty paywall library](https://adapty.io/paywall-library/quittr/)

**Faith / prayer apps**
- Hallow: Appfigures estimates ~$40M net revenue in 2025; ~280k downloads/month; Lent spikes (~$10M Mar 2024; $9.7M Apr 2025); trajectory flat — [Appfigures](https://appfigures.com/resources/insights/hallow-lent-surge-prayer-app-revenue)
- Bible Chat (AI Bible chat): Appfigures est. $6.3M net total since 2023 launch; best month (March 2025) ~$750k net — [Appfigures, Apr 2025](https://appfigures.com/resources/insights/20250418?f=5)

**Screen-time blockers**
- Opal: third-party estimate ~$500k/month (Screensdesign; unverified); Freedom and Opal sell lifetime tiers; ScreenZen is donation-funded; Brick is hardware ("no subscriptions ever") — [Trends.vc](https://trends.vc/screen-time-blocking-apps-forced-versus-opt-in-the-licence-fence-lifetime-pricing/); [Screensdesign](https://screensdesign.com/discover/apps/opal-screen-time-control/)
- Year-one retention by plan (cited by Trends.vc, likely RevenueCat): annual 44.1%, monthly 17.0%, weekly 3.4% — [Trends.vc](https://trends.vc/screen-time-blocking-apps-forced-versus-opt-in-the-licence-fence-lifetime-pricing/)

**Other utilities / portfolio anecdotes**
- Bank Statement Converter (fintech utility, web) ~$12k/month by Sept 2023 with <2 hrs/week (2023 data) — [Rushilo](https://rushilo.com/blog/how-much-indie-apps-make-per-month)
- Trend Apps: 17.7% of tracked Utilities apps earn >$1k/month from store sales + IAP — [Trend Apps utilities stats](https://trendapps.dev/statistics/categories/utilities/)
- Analysis of 931,000 "indie" apps estimates only ~0.9% earn $10k+/month (store-estimate-based) — [DEV Community](https://dev.to/appsupa/solo-app-developer-income-what-931000-indie-apps-really-earn-3797)
- IndieHackers: "From zero to $10k/mo app portfolio in a year" (self-reported portfolio approach) — [Indie Hackers](https://indiehackers.com/post/71h2PPGYn1VnPOkj9qi6)

**Growth tactics / acquisition costs**
- Superwall case: solo iOS founder doubled revenue in 6 months with flat installs via weekly vs annual pricing tests, discount flows, money-back-guarantee messaging; weekly subs carry most of his revenue (article July 2026) — [Superwall case study](https://superwall.com/case-studies/how-an-indie-developer-switched-from-revenuecat-back-to-superwall)
- Paywall test placing weekly plan on main screen + trial toggle + real reviews → +17.02% ARPU — [RevenueCat blog](https://www.revenuecat.com/blog/growth/paywall-tests-grow-app-revenue/)
- RevenueCat guidance: new apps should consider "pay-to-play" hard paywall — [RevenueCat blog](https://www.revenuecat.com/blog/growth/paywall-tests-grow-app-revenue/)
- UGC creator pay: $75–$500 per video (no-audience UGC) or $200–$2,000 per piece by tier; one founder model = $20 base/video + view-milestone bonuses (20k/100k/500k/1M), avoid uncapped pay-per-view — [Airbridge UGC playbook](https://www.airbridge.io/en/resources/playbook/ugc); [Hirevire](https://hirevire.com/blog/cost-to-hire-tiktok-creators)
- Optimize cost per paid subscriber, not CPI (example: $200 vs $47 per subscriber between two videos); one marketer tested ~50 videos to find one that cut CPI 5x — [Airbridge](https://www.airbridge.io/en/resources/playbook/ugc)
- TikTok app-install CPI benchmarks ~$0.50–$1.80; CPM ~$3.20–$10 (vendor benchmarks) — [Business of Apps](https://businessofapps.com/marketplace/tiktok/research/tiktok-ads-cost); [Influee](https://influee.co/blog/tiktok-ads-cost)

### Inferences
- Winning niches in 2024–2026 consumer subscriptions: AI-camera utilities (calorie/food, face/looks rating, plant/card/insect ID, homework solvers), habit-breaking/self-improvement (porn, smoking, screen time), faith (Bible/prayer with AI chat), and dating/"rizz" assistants. They target emotionally urgent jobs where a hard paywall is tolerated.
- For an India-based founder targeting ~$6.7k gross/month: at a plausible blended cost of ~$20–50 per paid subscriber via UGC (inferred from Airbridge example range), acquiring ~300–700 paid subs/month implies ~$6k–35k/month in marketing in the scaling phase — UGC is cheap in India to produce, but US-facing creators are needed for US conversion. Organic UGC (founder-run faceless TikTok/IG accounts) is the low-cash alternative.
- Revenue claims for these apps are inconsistent (Quittr $20k est. vs $300k self-reported); third-party estimates (Appfigures/Sensor Tower) usually underestimate web-paid and over/under-estimate by 2x+.

### Gaps
- No verified revenue for plant/card identifier or AI homework helper indie apps found within search budget (PictureThis, Gauth etc. are large company products).
- No neutral, 2025-dated study of UGC cost per paying subscriber.

## Q3. India angle for mobile: India vs US/global users, Google Play vs iOS

### Takeaway
An India-based developer should build for US/Tier-1 users on iOS first. India/SEA users convert about half as often, pay about 2–2.5x less per payer, and earn about 5x less revenue per install. On Google Play, India/SEA revenue per install is only $0.04 at D60, versus $0.55 for App Store North America. India's install volume (No. 1 Google Play market) is only worth chasing with localized pricing or ads/hybrid models.

### Cited Findings
- D60 revenue per install (median): North America $0.55 vs India/SEA $0.11; Google Play North America $0.26; Google Play India/SEA $0.04 — [pricepush.app summary of RevenueCat SOSA 2026](https://pricepush.app/blog/revenuecat-sosa-2026-pricing-localization-insights); [pricepush newsletter](https://newsletter.pricepush.app/p/i-read-all-336-pages-of-revenuecats)
- Year-one value per paying user: NA $32 vs India/SEA $14; download-to-paid: NA 2.6% (or 2.8%), W. Europe 2.0%, India/SEA 1.4% — [pricepush.app](https://pricepush.app/blog/revenuecat-sosa-2026-pricing-localization-insights)
- Median prices: India/SEA annual $18.32 vs NA $39.99; monthly $3.75 vs $9.99 — [pricepush.app](https://pricepush.app/blog/revenuecat-sosa-2026-pricing-localization-insights)
- iOS = ~77% of new subscription app launches (2026 report), up from ~67% in 2023, meaning more competition on iOS too — [arpubrothers summary](https://arpubrothers.com/blog/revenuecat-subscription-app-report-2026/)
- ~31% of Google Play subscription cancellations are involuntary billing failures, which hurts Android subscription economics further — [arpubrothers summary](https://arpubrothers.com/blog/revenuecat-subscription-app-report-2026/)
- India dominates Google Play downloads (26.2B, about 3x the No. 2 market) — [FoxData](https://foxdata.com/en/blogs/app-downloads-by-country-2025-top-markets-on-app-store-google-play/)
- Store revenue split 2025 (sources conflict): App Store $117B vs Google Play $49B in one source; $85B vs $47B in another — [Business of Apps app data report](https://www.businessofapps.com/data/app-data-report/); [Appy Pie](https://www.appypie.com/blog/app-store-vs-google-play-stats) (search summary; attribution between the two not pinned)
- Blog claim: monthly ARPU iOS $10.4 vs Android $1.4 (methodology unknown; low reliability) — [MobileAction](https://www.mobileaction.co/blog/app-store-vs-play-store/) (search summary)
- Localized pricing in India, Brazil and SEA reportedly yields "meaningfully higher subscription conversion" (citing RevenueCat benchmarks); advice to prioritize the US, Japan, Germany and Australia before India for productivity tools — [AppsOps](https://appsops.store/blog/app-store-subscription-arpu-by-geography-2026); [MobileAction](https://www.mobileaction.co/blog/app-store-vs-play-store/) (search summary)
- Some coverage argues Android and emerging markets now lead subscription growth (opinion piece) — [The Source Code](https://www.the-sourcecode.com/business-tech/subscription-app-market-shift-android-emerging-markets-strategy-2026)

### Inferences
- To reach $5,700/month from India-only users would take about 52k installs/month (iOS India/SEA RPI) or about 140k installs/month (Google Play India/SEA RPI), against about 10k NA App Store installs. An India-based founder's cost advantage is in building and producing content, not in the market.
- Hybrid plan: launch iOS + US English first, add Android once paywall economics are proven, use localized price tiers (around $18/yr in India) to capture extra volume without cannibalizing.

### Gaps
- No primary Sensor Tower/Appfigures India consumer-spend figure for 2025 was confirmed. The "$4.1B India annual revenue" figure seen in search was unclear about scope, so it is excluded.
- Payout mechanics for Indian developers (Apple/Google bank wire, FIRA/GST export treatment) were not researched because the search budget ran out.

## Q4. Shopify App Store: economics, categories, niches, small-team examples

### Takeaway
Shopify is the best-documented B2B marketplace for small developers. Revenue share is 0% on the first $1M of lifetime app revenue (15% after), merchants pay recurring monthly fees, and the store's built-in discovery lets solo apps reach $5k–$20k MRR. Typical timelines are 12–24 months, though, and crowded categories (shipping labels, upsell, reviews, discounts) have 250–650 competitors each. The rule change in June 2025 (annual reset to lifetime cap) is a reminder of platform risk.

### Cited Findings
**Economics**
- Revenue share (effective June 16, 2025): 0% on the first $1M lifetime gross app revenue (counting from Jan 1, 2025), then 15%. Developers with ≥$20M App Store revenue in the prior year, or ≥$100M company revenue, pay 15% on everything. Calculated on gross (refunds not deducted). Related Partner accounts are aggregated toward the $1M — [shopify.dev revenue share docs](https://shopify.dev/docs/apps/launch/distribution/revenue-share)
- Previous (2021) rule: 0% on the first $1M of annual revenue, reset each January. The 2025 change made it a one-time lifetime cap ("Why did it start taxing them in 2025?") — [Stratrix](https://www.stratrix.com/flywheel/shopify-s-merchant-and-app-flywheel)
- Shopify reports a "$1.3 billion app ecosystem" in developer payouts (year not confirmed in snippet); another source ties $1B to the June 2025 change, and the two are inconsistent — [Shopify News](https://www.shopify.com/news/billion-dollar-ecosystem); [Solomedia](https://solomediagroup.com/blogs/insights/shopify-app-statistics)

**Store size / categories**
- App counts (conflicting): ~12,320 apps (Jan 2025); 14,600+ (Store Leads); ~17,591 active apps (Apr 2026); one claim of >21,000 at end-2025 — [Meetanshi](https://meetanshi.com/blog/shopify-app-store-statistics/); [MageComp](https://magecomp.com/blog/shopify-app-store-statistics/) (search summary; per-figure attribution not pinned)
- Most crowded categories by app count: Shipping Labels (645), Upsell & cross-sell (412), Analytics (382), Discounts (381), Product Reviews (250). By total reviews, Product Reviews, SEO and Popups rank highest. Judge.me is installed on ~16.1% of stores — [Meetanshi](https://meetanshi.com/blog/shopify-app-store-statistics/); [MageComp](https://magecomp.com/blog/shopify-app-store-statistics/) (search summary)

**Earnings bands & examples**
- Analysis: most documented solo/2-person Shopify apps sit in the $2k–$20k MRR band. A full-time living ($5k–$10k MRR) typically takes 12–24 months of compounding rather than a launch spike, and MRR ≠ profit — [AdsX](https://adsx.com/blog/how-much-shopify-app-developers-make) (search summary)
- Solo developer: inventory-forecasting Shopify app reached $10k MRR selling only through the Shopify App Store (narrow pain + freemium + store discovery), then $15k MRR after adding a premium tier (podcast summary, unverified) — [The Indie Hacker Podcast (Apple Podcasts)](https://podcasts.apple.com/us/podcast/how-a-solo-dev-hit-10k-mrr-selling-only-on-the/id1896800838?i=1000778703163)
- TxtCart (SMS marketing for Shopify): bootstrapped to ~$1M ARR, team of 7, ~$30k startup cost, 80% gross margin (founder-reported) — [Starter Story](https://www.starterstory.com/ideas/shopify-app/success-stories)
- ByteStand (Amazon→Shopify inventory sync): ~$780k/yr, non-technical founder using contractors — [Starter Story](https://www.starterstory.com/ideas/shopify-app/success-stories)
- Locksmith (access control): bootstrapped 15+ years, 162,000+ installs, ~16,000 active subscribers — [Starter Story / search summary](https://www.starterstory.com/ideas/shopify-app/success-stories)
- Omnisend (email): ~$50M ARR without VC; "<1% of Shopify apps ever hit $50M ARR" — [Shopify 1% blog](https://www.shopify1percent.com/blog/how-a-bootstrapped-email-app-hit-50m-arr-and-what-shopify-brands-can-learn-from-it/)
- Counter-example: one developer's first-year report showed ~$735 total revenue across 587 merchants — [EZ Apps](https://ezapps.io/blogs/do-shopify-apps-make-money)
- India example: article titled "From Buxar to 30,000 Merchants: How This $6 Million Bootstrapped Indian Startup Breaks the Global SaaS Narrative" (Shopify app company serving 30,000 merchants; whether "$6M" is revenue or valuation is unclear from the snippet) — [The Tech Street Now](https://thetechstreetnow.com/from-buxar-to-30-000-merchants-how-this-6-million-bootstrapped-indian-startup-breaks-the-global-saas-narrative/)

### Inferences
- Target math (0% rev share): $5,700/month = ~290 merchants at $19.99/mo, ~190 at $29.99, or ~115 at $49. These are illustrative price points, not sourced Shopify medians. Locksmith's ~10% active-paid-to-lifetime-installs ratio suggests ~1,200–3,000 cumulative installs needed.
- Shopify fits an India-based founder well: B2B merchants pay in USD, there is no 15–30% store tax below $1M, there is no paid-acquisition requirement (store SEO + reviews drive installs), and many successful Shopify app companies are India-based (e.g., the Buxar startup).
- Likely underserved angles (inference, not sourced): vertical-specific apps (e.g., for a particular product type or regulatory need), AI-native replacements for older single-purpose apps, B2B/wholesale workflow, and post-June-2025 Shopify platform features (Functions/Checkout Extensibility migrations) where older apps lag.

### Gaps
- No sourced list of "underserved Shopify niches 2025–2026", and no average-revenue-per-app data.
- Top-earning categories by revenue (as opposed to app count/reviews) not found. Product options, translation, B2B/wholesale, AI descriptions and subscriptions categories were not individually verified.

## Q5. Chrome Web Store / browser extensions

### Takeaway
Chrome extensions get free distribution but have no native payments: Google shut down Chrome Web Store payments around 2020–2021. Developers bolt on Stripe via ExtensionPay-type tools. Very few extensions reach scale (only ~2.6% of listings have >10k users). Hard revenue data was thin within the search budget.

### Cited Findings
- Google shut down Chrome Web Store payments; ExtensionPay was built to fill the gap. Its creator says it has helped developers earn >$500k (self-reported, cumulative, from a Chromium-extensions mailing-list post roughly 1.7 years old) — [Chromium extensions group](https://groups.google.com/a/chromium.org/g/chromium-extensions/c/MK4KIe8Ywcc); [Konabayev 2026 stats](https://konabayev.com/blog/extension-monetization-statistics-2026/)
- ExtensionPay fees conflict across sources: 5% flat + Stripe fees, vs 0% on the first $1,500/month then 2% — [MicroGaps](https://www.microgaps.com/gaps/chrome-extension-monetization-sdk-gap); [TechHarry](https://www.techharry.com/2025/05/extensionpay-chrome-extension.html)
- Extensions with >10,000 users make up only 2.63% of listings — [Konabayev](https://konabayev.com/blog/extension-monetization-statistics-2026/)
- ExtensionPay publishes "8 Chrome Extensions with Impressive Revenue (by Indie Developers)" (contents not retrieved) — [ExtensionPay](https://extensionpay.com/articles/browser-extensions-make-money)
- Developer write-up: "Monetizing Chrome Extensions with Freemium — Real Numbers from 7 Paid Extensions" (contents not retrieved) — [DEV Community](https://dev.to/ktg0215/monetizing-chrome-extensions-with-freemium-real-numbers-from-7-paid-extensions-5cj)
- A guide claims a dev earns "$4,200/month from 8,000 paying users at $4.99". This is internally inconsistent (8,000 × $4.99 ≈ $39.9k), so it is unreliable and should not be used — [Fungies](https://fungies.io/monetize-chrome-extension-2026/)

### Inferences
- Target math: after ~5% ExtensionPay + ~3% payment processing, $5,700 net needs ~$6,200 gross ≈ ~1,250 subs at $4.99/mo or ~620 at $9.99/mo. Freemium extensions need a large free base, which is why B2B prospecting/sales (LinkedIn scraping, email finders) and power-user tools at $10–$50/mo are the usual monetizers. That last point is background, not sourced here.
- Policy risk is acute: Manifest V3, LinkedIn ToS enforcement against scrapers, and CWS review takedowns.

### Gaps
- No verified 2025–2026 revenue for named extensions (GMass, Closet Tools, LinkedIn prospecting tools, AI writing, YouTube tools). The search budget ran out before these queries.

## Q6. Other ecosystems (WordPress/WooCommerce, Atlassian, Google Workspace, Figma/Canva/Notion templates, HubSpot/Zoho, GoHighLevel, ChatGPT apps) and India reachability

### Takeaway
Not researched with citations. The shared web-search budget was exhausted, and external page fetches were blocked, before these queries could run. The leads below are unverified background knowledge for the report writer to check or omit.

### Cited Findings
- None obtained within budget. The only adjacent sourced item is the Shopify June-2025 rule change, which shows marketplace terms can tighten — [Stratrix](https://www.stratrix.com/flywheel/shopify-s-merchant-and-app-flywheel)

### Inferences
- From the pattern in Shopify/Chrome data: marketplaces where buyers are businesses paying monthly (Shopify, Atlassian, Workspace, HubSpot) give a better path to $5k/month for a solo developer than consumer mobile. About 100–300 B2B customers at $20–$50/month is enough, with no ad spend, compared with thousands of consumer subscribers plus paid UGC.

### Gaps (unverified leads, do not cite without checking)
- WordPress/WooCommerce: Freemius publishes WP plugin commerce reports and acts as merchant of record, which could help India-based sellers avoid Stripe-India friction. Unverified.
- Atlassian Marketplace: historically a strong market for small vendors in Jira/Confluence add-ons. Revenue-share terms for Forge vs Connect apps changed around 2025–2026. Exact percentages unverified.
- Google Workspace add-ons: YAMM (Yet Another Mail Merge) is a commonly cited bootstrapped multi-million-dollar example. Unverified.
- Figma/Canva/Notion templates, HubSpot/Zoho marketplaces, GoHighLevel SaaS mode, OpenAI Apps SDK (announced Oct 2025) monetization: no data gathered.
- Stripe availability for Indian businesses (believed invite-only for new Indian accounts since 2024), Shopify Partner payouts to India (PayPal/bank), and Paddle/Lemon Squeezy as merchant-of-record alternatives: all unverified and worth checking.

## Q7. Key risks and winning tactics

### Takeaway
The main risks are oversupply and concentration (14.7k new subscription apps a month; 2025+ apps get ~3% of revenue), platform rule changes (Shopify 2025, Chrome payments shutdown), high churn on weekly and AI apps, and dependence on paid creator distribution. What works: hard paywalls, longer trials, weekly-plus-annual plans with paywall A/B testing, localized pricing, narrow niches, and store SEO/reviews on B2B marketplaces.

### Cited Findings
- Supply surge: ~2,000 → 14,700+ new subscription apps per month (Jan 2022 → Jan 2026); 2025+ launches capture ~3% of revenue; top quartile grew 80% while bottom quartile fell 33% — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps); [arpubrothers](https://arpubrothers.com/blog/revenuecat-subscription-app-report-2026/)
- Share of new apps hitting $1k MRR fell (19% → 17%) and $10k MRR fell (5.3% → 4.6%), the "middle class is dying" — [9to5Mac](https://9to5mac.com/2026/03/04/new-report-looks-into-the-sustainability-of-the-subscription-app-market-for-2026/); [ppc.land (title)](https://ppc.land/the-app-middle-class-is-dying-and-revenuecats-data-shows-exactly-how-fast/)
- AI apps churn ~30% faster despite 41% higher revenue per payer — [ppc.land](https://ppc.land/ai-apps-earn-41-more-per-user-but-churn-30-faster-revenuecat-finds/)
- Weekly-plan year-one retention ~3.4% vs annual 44.1% and monthly 17.0% (cited by Trends.vc) — [Trends.vc](https://trends.vc/screen-time-blocking-apps-forced-versus-opt-in-the-licence-fence-lifetime-pricing/)
- Platform rule risk: Shopify moved from an annual to a lifetime $1M 0% cap (June 2025); Chrome Web Store payments discontinued — [Stratrix](https://www.stratrix.com/flywheel/shopify-s-merchant-and-app-flywheel); [MicroGaps](https://www.microgaps.com/gaps/chrome-extension-monetization-sdk-gap)
- Tactics: hard paywall ~5x download-to-paid vs freemium — [SaaStr](https://www.saastr.com/the-top-10-learnings-from-revenuecats-state-of-subscription-apps-how-115000-mobile-apps-deliver-16b-in-revenue-whats-working-whats-quietly-killing-growth/); 17+ day trials convert 42.5% vs 25.5% for ≤4 days — [RevenueCat blog](https://www.revenuecat.com/blog/growth/free-trial-length); weekly plan on main paywall +17% ARPU — [RevenueCat blog](https://www.revenuecat.com/blog/growth/paywall-tests-grow-app-revenue/); paywall/pricing experimentation doubled a solo app's revenue with flat installs — [Superwall](https://superwall.com/case-studies/how-an-indie-developer-switched-from-revenuecat-back-to-superwall)
- Distribution: fixed-fee creator networks (Cal AI ~250 influencers); optimize cost per paid subscriber; expect to test dozens of videos — [Latka](https://getlatka.com/companies/calai.app/interviews/cal-ai-zach-yadegari-2025); [Airbridge](https://www.airbridge.io/en/resources/playbook/ugc)
- Shopify: narrow merchant pain + freemium + store discovery; Product Reviews/SEO/Popups lead by review volume — [Apple Podcasts](https://podcasts.apple.com/us/podcast/how-a-solo-dev-hit-10k-mrr-selling-only-on-the/id1896800838?i=1000778703163); [Meetanshi](https://meetanshi.com/blog/shopify-app-store-statistics/)

### Inferences
- Weekly plans boost early revenue, but at ~3.4% year-one retention they need constant acquisition, so they fit apps with paid/UGC engines. Solo founders without ad budgets should push annual plans (44% retention) and lifetime tiers for compounding.
- Diversify: web checkout (Stripe/Paddle) alongside store billing where policy allows, an email list, and more than one channel.

### Gaps
- No quantified data on app rejection or takedown rates, or store SEO impact, within the budget.

## Q8. Translating to the ₹5 lakh/month (~US$5,700 net) target: units, prices, marketing spend

### Takeaway
Mobile consumer: about 670 active monthly subscribers at $9.99, or about 170 new annual subscribers a month at $39.99 on a cash basis, which needs roughly 10k US App Store installs a month at median monetization. That realistically means a UGC/creator engine costing several thousand dollars a month, or viral organic content. B2B marketplaces (Shopify at 0% rev share): about 115–290 paying merchants at $20–$50/month with near-zero paid acquisition, but 12–24 months to compound.

### Cited Findings (inputs)
- NA median prices $6.99/wk, $9.99/mo, $39.99/yr — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps)
- D60 RPI NA App Store $0.55; Google Play NA $0.26; India/SEA $0.11 (App Store) / $0.04 (Play) — [pricepush.app](https://pricepush.app/blog/revenuecat-sosa-2026-pricing-localization-insights)
- Download-to-paid NA 2.6–2.8%; India/SEA 1.4% — [pricepush.app](https://pricepush.app/blog/revenuecat-sosa-2026-pricing-localization-insights)
- Retention year-one: annual 44.1% / monthly 17.0% / weekly 3.4% — [Trends.vc](https://trends.vc/screen-time-blocking-apps-forced-versus-opt-in-the-licence-fence-lifetime-pricing/); annual-plan first-year retention 28% (all categories, other cut) — [Sahha.ai](https://sahha.ai/blog/health-fitness-app-market-2026/)
- TikTok CPI ~$0.50–$1.80; UGC $20 base to $75–$2,000 per video — [Business of Apps](https://businessofapps.com/marketplace/tiktok/research/tiktok-ads-cost); [Airbridge](https://www.airbridge.io/en/resources/playbook/ugc); [Hirevire](https://hirevire.com/blog/cost-to-hire-tiktok-creators)
- Shopify 0% on first $1M lifetime — [shopify.dev](https://shopify.dev/docs/apps/launch/distribution/revenue-share)

### Inferences (calculations; assume Apple/Google 15% small-business commission, which is background knowledge not verified in this search)
- Mobile gross needed ≈ $5,700 / 0.85 ≈ $6,700/month.
  - Monthly $9.99: ~670 active subs (net $8.49 each). At 2.6% download-to-paid and ~17% year-one retention, sustaining this needs a few hundred new payers a month, i.e. roughly 8k–15k US installs/month.
  - Annual $39.99 (cash basis): ~168 new annual subs/month (net $34). At 2.6% conversion that is ~6.5k installs/month; renewals (28–44%) add ~30–40% in year 2.
  - Weekly $6.99: ~225 active weekly subs ($25.7 net/month each), but 3.4% year-one retention means near-total monthly replacement. Suited only to apps with a scalable paid engine.
  - Install view: $5,700 / $0.55 D60 RPI ≈ 10.4k NA iOS installs/month; Google Play NA ≈ 22k; India/SEA iOS ≈ 52k; India/SEA Play ≈ 142k. (Whether RPI is gross or net of store fees is unconfirmed.)
  - Marketing: buying 10k US installs at $0.50–$1.80 CPI = $5k–$18k/month. Against a median $0.55 D60 RPI, paid ads only work for top-quartile monetizers, so organic/founder-made UGC (low cash cost, e.g. $20/video bases) is the realistic path for a bootstrapped India-based founder. Budget about $1–3k/month for creator tests at first, scaling only once cost per paid subscriber is below ~50–70% of 6-month LTV.
- Shopify: ~$5,700 gross ≈ net (0% share; payment and tax costs aside) → ~290 merchants at $19.99, ~190 at $29.99, ~115 at $49. Cumulative installs needed are ~1,200–3,000 if ~10% end up as active paid (Locksmith ratio).
- Chrome extension: ~$6,200 gross → ~1,250 subs at $4.99 or ~620 at $9.99; needs a large free base.

### Gaps
- No verified data on the store commission rate, Indian tax treatment (GST on export of services, TDS), or FX/payout costs. These affect net ₹ by a few percent.
