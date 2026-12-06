# Revenue-verified indie / micro-SaaS businesses ($5k–$100k+/mo, 1–3 people): which categories make money, why small SaaS fails, and which validation predicts payment

> Research date: 2026-12-06. Status: COMPLETE, with limits.
> **How this was researched (read first):** WebFetch was blocked for every non-allowlisted host in this session (trustmrr.com, rdjarbeng.com, crawlora.net and bigideasdb.com all failed DNS), so no page could be opened directly. All findings come from WebSearch result summaries. The shared web-search budget ran out after ~27 searches, so the planned searches on validation tactics, Acquire.com/Microns/Flippa listings, and invoice/PDF/SEO-tool examples never ran (see Gaps). Figures below are second-hand summaries: re-check the live page before quoting a number. To pull the TrustMRR leaderboard directly, trustmrr.com has to be added to the session's allowed network hosts.
> **Verification labels:** [STRIPE-VERIFIED] = shown on TrustMRR, which reads revenue through a read-only payment-provider connection; [SELF-REPORTED] = the founder's own X posts, X bio, blog or interviews; [ESTIMATE] = a third-party estimate (Latka, blogs); [WEAK] = content-marketing or SEO blog with no visible method.
> **Target reader benchmark:** ₹5 lakh/month ≈ US$5,700/month ≈ US$68K ARR.

## Key Question 1: What do verified-revenue leaderboards (TrustMRR, IndieHackers, Starter Story, Microns, Acquire, Flippa) show at $5k–$100k MRR with 1–3 people, and which categories cluster at the top?

### Takeaway
TrustMRR, the largest Stripe-verified dataset, is very long-tailed. In a February 2026 snapshot of 986 startups, median MRR was only $445 and just 13% had passed $5K MRR. B2B median MRR is about 2x B2C. Marketing and e-commerce tools are over-represented among top earners. Productivity and developer tools are under-represented. "AI" is the most crowded tag but averages low, and within AI, sales/lead-gen tools out-earn image/photo tools by about 4.7x. Hitting US$5.7K/month puts a product roughly in the top 13–15% of listings.

### Cited Findings
**How TrustMRR works and how far to trust it**
- TrustMRR checks revenue through read-only connections to payment providers (Stripe, RevenueCat, Superwall, App Store, Creem) and refreshes it about hourly. Some listings are founder-stated rather than verified, so check each listing's label. Some rankings mix MRR with all-time revenue. — [ExitBid TrustMRR review 2026](https://exitbid.io/blog/trustmrr-review-2026); [TrustMRR](https://trustmrr.com/)
- Marc Lou built TrustMRR solo in about a day in October 2025. It reached about $25K MRR within days and is now his biggest product, at about $40K in a recent 30-day window in 2026 [SELF-REPORTED]. — [stealwhatworks: Which Marc Lou products still make money](https://stealwhatworks.com/blogs/news/marc-lou-still-making-money); [IndieMakerList: Marc Lou](https://indiemakerlist.com/p/marc-lou/)

**Top of the board (mostly not indie-sized) [STRIPE-VERIFIED, snapshots from different dates]**
- #1 is Stan (creator storefront) at about $3.5–3.6M MRR. Postiz (open-source social media scheduler, founder Nevo David) was #2 at about $515K MRR, growing 36% month on month, in an older snapshot. GojiberryAI (AI lead generation) was about $424K. A later snapshot shows Chatbase (AI chatbot for websites) at about $864K and an anonymous mobile app at about $774K. The January 2026 top 8 also included Rezi (AI resume builder), Followr (social media management), Cometly (ad attribution), 1Capture, DM Champ (DM automation) and Editee.com. — [ExitBid](https://exitbid.io/blog/trustmrr-review-2026); [1Capture TrustMRR review](https://www.1capture.io/blog/trustmrr-review); [One Million Goal](https://www.onemilliongoal.com/p/what-986-solo-startups-actually-look)

**Distribution statistics**
- February 2026 snapshot, 986 startups: median MRR $445, and only 13% above $5,000 MRR. The 103 startups above about $16.4K MRR have a median of $37K. For-sale listings have a median of $727, versus $319 for those not for sale. — [One Million Goal: What 986 Solo Startups Actually Look Like](https://www.onemilliongoal.com/p/what-986-solo-startups-actually-look)
- Same 986 set: B2B median MRR is $999 versus $548 for B2C. E-commerce tools average $58K MRR (66 startups sharing $3.8M, so outliers skew this). "AI" is the most crowded tag (296 startups) but averages only $8.3K. — [agrahri.com: What 986 Startups With Verified MRR Tell You](https://agrahri.com/guides/startup-revenue-analysis)
- Across 11,630 TrustMRR listings, 5,596 (48%) earn anything and 105 make $50K+/month. Mobile Apps, Marketplace and Entertainment reach their first $1K fastest (median 1 month); Real Estate is slowest (7 months). The spread inside "AI" is larger than the spread between most categories, and sales/lead-gen AI earns 4.7x what image/photo AI earns. — [DEV: I pulled verified revenue for 5,596 startups](https://dev.to/rudratosh/i-pulled-verified-revenue-for-5596-startups-heres-exactly-what-to-build-in-2026-11-benchmarks-4eij)
- Larger pulls show even lower medians. BigIdeasDB (8,000+ startups): overall median MRR $145; Marketing median $231 with a p90 of $10,627; Productivity median $40. — [BigIdeasDB TrustMRR](https://bigideasdb.com/trustmrr); [BigIdeasDB docs](https://bigideasdb.com/docs/trustmrr-overview)
- Scoutr (TrustMRR-derived): 21% of 454 Mobile Apps startups earn $1K+/month, as do 20% of Social Media and 16% of Health & Fitness startups. Productivity is lowest at 5.0%. — [Scoutr: 127 ideas backed by verified revenue](https://www.scoutr.dev/startup-ideas)
- Top 200 by revenue versus the whole board (vendor-written post, so treat with caution): Marketing's share rises from 5.4% to 10% and E-commerce from 2.4% to 6%. Productivity falls from 6.5% to 2% and Developer Tools from 7.2% to 4%. The common stack is Next.js/React/Tailwind. — [webscraperapi: OpenClaw analysis of TrustMRR top 200](https://www.webscraperapi.ai/blog/i-used-openclaw-to-analyze-trustmrrs-top-200-startups)
- An X thread analysing 1,509 profitable TrustMRR startups claims a 66.8% average profit margin (unverified). One micro-SaaS dataset says Games (83.6%) and Mobile Apps (78.2%) have the highest profit margins. — [borja on X](https://x.com/borjafat/status/2026660588558942223); [DEV 5,596 analysis](https://dev.to/rudratosh/i-pulled-verified-revenue-for-5596-startups-heres-exactly-what-to-build-in-2026-11-benchmarks-4eij)
- Fad warning: TrustMRR's "OpenClaw" (AI-agent wrapper) category lists 184 startups earning only about $160,789 combined in the last 30 days (roughly $870 each on average). Third-party summaries say the segment peaked in Q1 2026 and has fallen sharply since. — [TrustMRR OpenClaw category](https://trustmrr.com/special-category/openclaw); [vcbacked](https://www.vcbacked.co/blog/openclaw-startup-ecosystem)

**Solo or tiny products in the $5K–$50K band (TrustMRR-derived lists)**
- Notionlytics (analytics for Notion pages): about $43K MRR. POST BRIDGE (social cross-posting and scheduling): about $35K. Hack2hire (interview prep): about $36,361. Frontproxy: about $9,861. These come from a list of 3,478 "verified" startups that I could not check independently. — [BigIdeasDB: 20 solo-developer SaaS examples](https://bigideasdb.com/solo-developer-saas-monthly-revenue-examples)
- ScreenshotOne (screenshot API, solo founder): about $25K MRR and 800+ paying customers. — [webscraperapi top-200](https://www.webscraperapi.ai/blog/i-used-openclaw-to-analyze-trustmrrs-top-200-startups)
- Valuation context: one calculator lists SaaS at 4–15x revenue and AI vertical SaaS at 10–40x [WEAK]. — [ideaproof valuation](https://ideaproof.io/calculators/valuation)

### Inferences
- ₹5 lakh/month (about $5.7K) is roughly top-13% territory on TrustMRR. It is achievable, but most listed products never get there. Selling to businesses roughly doubles the median.
- Categories that pay more often: marketing and growth tools (lead gen, ad attribution, social scheduling, DM automation), e-commerce tools, and B2B APIs. Categories that pay less often: productivity apps, generic dev tools, and consumer AI image apps.
- Mobile apps reach their first $1K fastest and have a high share of $1K+ earners. They are worth considering for B2C, but App Store fees and ad spend matter.
- Survivorship bias: TrustMRR listings are self-selected, since founders choose to connect their accounts, and for-sale listings are over-represented.

### Gaps
- trustmrr.com could not be opened, so there is no fresh per-category table, no team-size or founder-country breakdown (for example, a count of India-based founders), and no direct check of individual listings.
- Microns.io, Acquire.com and Flippa listing data could not be searched before the budget ran out: no listing examples, multiples or category mix from them.
- Starter Story's category-level revenue data was not retrieved, only individual stories.

## Key Question 2: What do well-known build-in-public founders report for 2025–2026?

### Takeaway
The famous solo founders still make $20K–$150K/month per flagship product, but their 2026 figures are mostly self-reported and several are falling. Photo AI dropped from about $132–138K MRR to $68–105K/month, and ShipFast fell to about $2.3K/month after its launch peak. Their success leans heavily on 5–10-year X audiences. The parts an unknown founder can copy are the boring ones: developer APIs (Bannerbear, ScreenshotOne) and SEO- or integration-led B2B tools. The one well-documented Indian solo founder, Bhanu Teja (SiteGPT), reached $10K MRR in month 1 by riding the ChatGPT launch wave and then lost about half his customers to churn.

### Cited Findings
| Founder / product | What it does, who pays | Price model | Reported revenue (date, label) | Team, location | Distribution | Time to revenue | Can a solo dev copy it without an audience? |
|---|---|---|---|---|---|---|---|
| Pieter Levels / Photo AI | AI photo and avatar generator; consumers | Subscription | Peak about $132–138K MRR around month 18 (2024); about $105K/month revenue and $80K profit (Mar 2026); X-bio readings $86K/month (19 Oct 2026) and $68K/month (Nov 2026), which conflict [SELF-REPORTED]. Whole portfolio about $200–250K/month at about 94.5% margin (Sep 2026). | Solo | 10+ year X audience, build in public | Launched Feb 2023; $100K MRR by about Sep 2024 | LOW (depends on fame; consumer AI image tools are crowded) |
| Marc Lou / ShipFast, CodeFast, DataFast, TrustMRR | Next.js boilerplate and coding course (developers); revenue-attributed web analytics (indie SaaS); verified-revenue marketplace | One-time payments (ShipFast, CodeFast); subscriptions (DataFast); listing fees (TrustMRR) | 2025 portfolio about $1.032M, down about 20% from 2024. Lifetime: ShipFast about $1.27M, CodeFast about $823K, TrustMRR about $301K, DataFast about $259K. ShipFast about $2.3K per 30 days in late 2025 (-89%). DataFast about $20.5–27.7K/month. Portfolio snapshots $65.6K–$107.4K/month (Aug 2026) [SELF-REPORTED] | Solo, France | Large X audience, Product Hunt | TrustMRR: $25K MRR within days (Oct 2025) | Boilerplates LOW (audience-driven, decay fast); analytics MEDIUM |
| Tony Dinh / TypingMind | Better chat interface for LLMs with bring-your-own API key; individuals plus a B2B Team plan | One-time licence plus Team subscription | $1M revenue within about 1 year (2023–24); $130–160K/month by late 2025, with >50% recurring B2B; a tracker says a Dec 2025 peak above $210K/month; $137K/month on his site (Mar 2026) [SELF-REPORTED]. Latka estimate about $817K/yr (Oct 2024) conflicts. | Solo/tiny, Vietnam | Existing X audience from DevUtils and Black Magic | Under a year to $1M | MEDIUM-LOW (the idea copies easily; the audience does not) |
| Danny Postma / HeadshotPro | AI professional headshots; consumers plus B2B team headshots | One-time packs | Widely repeated about $300K/month and about $3.6M/yr portfolio (Postcrafts); secondary sources only, no primary 2025 figure. Latka $96K/yr (Nov 2023) conflicts [ESTIMATE] | Solo, Dutch, based in Bali | SEO plus existing audience | About a year to the claimed $300K/month | LOW-MEDIUM (crowded category) |
| Jon Yongfook / Bannerbear | Image and video generation API for marketing automation; B2B developers and marketers | Subscription with tiers | About $1K → $6K → $10K → $22K → $50K MRR over about 3 years (IH milestones); about $50K/month average (Starter Story, May 2024); over $50K MRR, with three products above $1M ARR combined (Aug 2025). Later took his public dashboard down [SELF-REPORTED] | Solo then tiny, Singapore | Integrations (Zapier etc.), SEO, build in public | About 3 years to $50K | MEDIUM-HIGH (no fame needed, but slow) |
| **Bhanu Teja P / SiteGPT [INDIAN]** | AI chatbot trained on a company's website; SMBs | Subscription | Over $10K MRR in month 1 (Mar 2023); about 50% churned after month 1, dropping it to about $5K; about $13–15K MRR and about 1,000 subscribers by mid-2023; cumulative about $300–500K (sources differ). A 2026 "$100K/month" claim is uncorroborated. | Solo, Nellore, Andhra Pradesh | Build in public on X; launch timed to the ChatGPT wave | Weekend build to $10K MRR in 1 month | MEDIUM (pattern copyable; category now crowded, see Q5) |

Sources by row:
- Photo AI: [andrew.ooo](https://andrew.ooo/posts/pieter-levels-photo-ai-solo-founder/); [MRR Ledger](https://mrrledger.com/b/photo-ai/); [IndieMakerList](https://indiemakerlist.com/p/pieter-levels/); [stealwhatworks](https://stealwhatworks.com/blogs/news/pieter-levels-still-making-money)
- Marc Lou: [stealwhatworks](https://stealwhatworks.com/blogs/news/marc-lou-still-making-money); [tycoon.us](https://tycoon.us/one-person-company/marc-louvion); [opc.how](https://opc.how/en/builders/marc-lou/)
- TypingMind: [indieai 2026 playbook](https://indieai.pages.dev/blog/tony-dinh-2026-typingmind-devutils-indie-playbook); [arr.club](https://www.arr.club/signal/typingmind-hit-137k-in-monthly-revenue); [Starter Story](https://starterstory.com/typingmind-breakdown); [Latka](https://getlatka.com/companies/typingmind)
- HeadshotPro: [Starter Story](https://www.starterstory.com/stories/headshotpro-breakdown); [supabird](https://supabird.io/articles/danny-postma-how-a-solo-hacker-built-an-ai-empire-from-bali); [Latka](https://getlatka.com/companies/headshotpro)
- Bannerbear: [Bannerbear blog](https://www.bannerbear.com/blog/7-lessons-growing-a-bootstrapped-saas-to-50k-mrr); [Starter Story](https://www.starterstory.com/stories/bannerbear-breakdown); [Supabird Aug 2025](https://supabird.io/articles/jon-yongfook-s-wild-ride-from-corporate-burnout-to-75k-mrr); [superframeworks](https://superframeworks.com/blog/bannerbear)
- SiteGPT: [Mixergy](https://mixergy.com/interviews/sitegpt-with-bhanu-teja-p/); [Starter Story](https://www.starterstory.com/stories/sitegpt); [superframeworks](https://superframeworks.com/case-study/sitegpt); [IH AMA](https://www.indiehackers.com/post/i-reached-10k-mrr-with-my-ai-saas-product-in-1-month-ama-b9006cc5ca); [Purshology (unverified 2026 claim)](https://www.purshology.com/2026/04/from-0-to-100k-mrr-how-bhanu-teja-built-sitegpt-as-a-solo-indian-developer-2026-case-study/)

Other findings:
- Bhanu Teja earlier sold Feather (a Notion-to-blog tool) for about $250K. — [IndieMakerList SaaS founders](https://indiemakerlist.com/categories/saas/); [superframeworks](https://superframeworks.com/blog/sitegpt)
- **Other Indian founders** in IndieMakerList's 2026 directory:
  - Upendra Varma (Hyderabad) says he bootstrapped ComplyJet (SOC 2 and compliance automation, B2B) to $10M ARR. This is self-reported, unverified and not micro-scale.
  - Shadab Alam sold CursorClip and is now building TraceSig. No MRR is given.
  - — [IndieMakerList SaaS founders](https://indiemakerlist.com/categories/saas/)
- The search found no clear, sourced case of an Indian solo founder reaching $10K MRR in 2025–2026. — [IndieMakerList SaaS](https://indiemakerlist.com/categories/saas/)

### Inferences
- Even the famous founders' flagship revenue swings 30–90% in 1–2 years. Hype-category consumer AI (image tools, boilerplates) decays fastest. B2B team plans (TypingMind) and APIs (Bannerbear) hold up better.
- What an India-based founder can copy without fame: Bannerbear-style APIs and integrations, ScreenshotOne-style developer utilities, and DataFast-style niche analytics. Photo AI, HeadshotPro and ShipFast depend on audience and launch timing.

### Gaps
- No primary 2025–2026 figures for HeadshotPro or Bannerbear.
- Formbricks was not researched before the search budget ran out. From background knowledge, not verified here: it is a Berlin-based, VC-backed open-source survey company, not an Indian solo micro-SaaS, so it probably does not fit this catalogue.
- No sourced 2025–2026 MRR for other Indian indie founders, such as those on Peerlist or other Indian X build-in-public accounts.

## Key Question 3: Which product categories repeatedly produce $5K+/month for small teams?

### Takeaway
Categories with several sourced $5K–$50K+/month small-team examples:
1. Marketing and social tools (schedulers, lead gen, DM automation, ad attribution).
2. B2B developer APIs (screenshot and image generation).
3. Analytics for a niche platform (Notion, indie SaaS revenue).
4. AI chat or website chatbots (strong early, high churn).
5. Niche job boards and marketplaces.
6. Shopify and e-commerce apps (the app store supplies distribution).
7. Career and interview-prep tools.

Chrome extensions can reach $10K/month, but the median is close to zero. Consumer AI image tools and boilerplates make big money only for founders who already have an audience. I found no sourced small-team examples for invoice/PDF tools or SEO tools.

### Cited Findings
#### Category catalogue
| Category | Examples (revenue, date, label) | Team | Who pays | Main channel | Evidence strength | Copyable for an unknown India-based solo dev? |
|---|---|---|---|---|---|---|
| Social media scheduling and cross-posting | Postiz about $515K MRR (open source, older snapshot) [STRIPE-VERIFIED]; POST BRIDGE about $35K MRR; Followr in the TrustMRR top 8 | Postiz is a small team; POST BRIDGE is solo | B2B/prosumer creators, SMBs | Open source/GitHub, X | Medium | MEDIUM (crowded, but leaders show strong demand) |
| Marketing, lead gen, ads, DM automation | GojiberryAI about $424K; Cometly and DM Champ in the top 8 [STRIPE-VERIFIED]; sales/lead-gen AI earns 4.7x image AI; Marketing share doubles in the top 200 | Mostly teams at the top | B2B | Outbound, ads | Medium-high (aggregate data) | MEDIUM-HIGH for narrow niches |
| Website AI chatbot / support bot | Chatbase about $864K [STRIPE-VERIFIED]; SiteGPT about $13–15K MRR (2023) [SELF-REPORTED] | Chatbase is a team; SiteGPT is solo (Indian) | B2B SMBs | X, launch hype | Medium | LOW-MEDIUM now (described as flooded, see Q5) |
| LLM chat interface / AI wrapper | TypingMind $130–160K/month (late 2025) [SELF-REPORTED] | Solo/tiny | Prosumers plus B2B teams | Audience | Medium | LOW-MEDIUM |
| AI image, photo and headshot (B2C) | Photo AI $68–105K/month (2026); HeadshotPro about $300K/month (claimed, 2023–24) | Solo | Consumers | Audience, SEO | Medium (self-reported) | LOW (crowded; 4.7x below lead-gen AI) |
| Developer APIs | ScreenshotOne about $25K MRR, 800+ customers; Bannerbear over $50K MRR (2024–25) | Solo/tiny | B2B developers | SEO, integrations, docs | Medium | HIGH (slow: about 3 years for Bannerbear) |
| Analytics for a niche | Notionlytics about $43K MRR; DataFast about $20.5–27.7K/month | Solo | Prosumers, indie SaaS | Audience, platform | Medium | MEDIUM-HIGH |
| Boilerplates and dev courses | ShipFast $1.27M lifetime but about $2.3K per 30 days by late 2025; CodeFast about $823K lifetime | Solo | Developers | Audience | Medium | LOW (audience-dependent, decays) |
| Interview prep and career | Hack2hire about $36K MRR; Rezi (AI resume) in the TrustMRR top 8 | Small | B2C job seekers | SEO | Low-medium | MEDIUM (resume tools also called "wrapper-risk") |
| Niche job boards and marketplaces | RemoteOK about $25–39K/month (solo, estimate); TokyoDev-like Japan dev board $62,197 in a single month (2 people, about 3 years); Remote Rocketship $6K+/month; Work With Indies about $5K/month; MoAIJobs about $2.3K/month at about 99% margin; TrustMRR about $40K/month | Solo/2 | B2B employers pay per listing | SEO, community | Medium (estimates) | HIGH, but $0 for 6–12 months |
| Shopify / e-commerce apps | Solo founder at $125K MRR with about 1/3 of signups from the Shopify App Store (2026); an app grown to $6.5K MRR sold for $250K; an acquired app grown to $3.5K MRR; e-commerce tools average $58K MRR on TrustMRR (outlier-skewed) | Solo to small | B2B merchants | App store search | Medium | HIGH (app store provides distribution; first $1M lifetime revenue share-free) |
| Chrome extensions | GoFullPage about $10K/month (4M users at $1/month); CSS Scan over $100K lifetime ($69 one-time); an Amazon-seller extension at about $10K/month net sold for multi-six figures | Solo | Mixed | Chrome Web Store, Product Hunt | Low (blog sources) | MEDIUM (90%+ make $0) |
| Mobile apps | Fastest to first $1K (median 1 month); 21% of 454 earn $1K+/month; an anonymous app at about $774K MRR [STRIPE-VERIFIED] | Varies | B2C | App stores, ads | Medium (aggregate) | MEDIUM |
| Creator commerce | Stan about $3.5M MRR [STRIPE-VERIFIED] | Team | Creators | Influencers | High | LOW (not micro) |
| B2B compliance | ComplyJet $10M ARR claimed (Hyderabad founder) [SELF-REPORTED] | Team | B2B startups | Sales | Low | MEDIUM in narrow niches |

Sources by row:
- Social scheduling: [ExitBid](https://exitbid.io/blog/trustmrr-review-2026); [BigIdeasDB examples](https://bigideasdb.com/solo-developer-saas-monthly-revenue-examples); [1Capture](https://www.1capture.io/blog/trustmrr-review)
- Marketing and lead gen: [ExitBid](https://exitbid.io/blog/trustmrr-review-2026); [DEV 5,596](https://dev.to/rudratosh/i-pulled-verified-revenue-for-5596-startups-heres-exactly-what-to-build-in-2026-11-benchmarks-4eij); [webscraperapi](https://www.webscraperapi.ai/blog/i-used-openclaw-to-analyze-trustmrrs-top-200-startups)
- Website chatbots: [ExitBid](https://exitbid.io/blog/trustmrr-review-2026); [Mixergy](https://mixergy.com/interviews/sitegpt-with-bhanu-teja-p/)
- LLM chat interface: [indieai](https://indieai.pages.dev/blog/tony-dinh-2026-typingmind-devutils-indie-playbook)
- AI image: [MRR Ledger](https://mrrledger.com/b/photo-ai/); [Starter Story HeadshotPro](https://www.starterstory.com/stories/headshotpro-breakdown)
- Developer APIs: [webscraperapi](https://www.webscraperapi.ai/blog/i-used-openclaw-to-analyze-trustmrrs-top-200-startups); [Supabird](https://supabird.io/articles/jon-yongfook-s-wild-ride-from-corporate-burnout-to-75k-mrr)
- Niche analytics: [BigIdeasDB](https://bigideasdb.com/solo-developer-saas-monthly-revenue-examples); [stealwhatworks](https://stealwhatworks.com/blogs/news/marc-lou-still-making-money)
- Boilerplates and courses: [stealwhatworks](https://stealwhatworks.com/blogs/news/marc-lou-still-making-money)
- Interview prep and career: [BigIdeasDB](https://bigideasdb.com/solo-developer-saas-monthly-revenue-examples); [1Capture](https://www.1capture.io/blog/trustmrr-review)
- Job boards and marketplaces: [Zack Liu: niche job board](https://zackliu.substack.com/p/start-niche-job-board); [ideaproof job board](https://ideaproof.io/business-ideas/job-board); [cavuno](https://cavuno.com/blog/job-board-business-models)
- Shopify and e-commerce: [IH $125K MRR](https://www.indiehackers.com/post/tech/hitting-125k-mrr-as-a-solo-founder-by-doubling-down-on-the-right-segment-c4o2Tfs6mjdpip5yZhaO); [IH Shopify portfolio](https://www.indiehackers.com/post/getting-out-of-the-freelancing-game-by-building-a-100k-mrr-shopify-app-portfolio-qdReVAgLjz6EpW4OrJSI?commentId=P9FWwoV9CE6MUJQFWMK7); [indieniche](https://indieniche.substack.com/p/he-acquired-the-app-then-grew-it); [agrahri](https://agrahri.com/guides/startup-revenue-analysis)
- Chrome extensions: [Sopenu 2026](https://blog.sopenu.com/en/posts/2026-07-24-chrome-extension-monetization/); [nichecheck](https://nichecheck.com/blog/chrome-extension-revenue); [chromegoldmine](https://chromegoldmine.com/blog/chrome-extension-monetization/)
- Mobile apps: [DEV 5,596](https://dev.to/rudratosh/i-pulled-verified-revenue-for-5596-startups-heres-exactly-what-to-build-in-2026-11-benchmarks-4eij); [Scoutr](https://www.scoutr.dev/startup-ideas); [One Million Goal](https://www.onemilliongoal.com/p/what-986-solo-startups-actually-look)
- Creator commerce: [ExitBid](https://exitbid.io/blog/trustmrr-review-2026)
- B2B compliance: [IndieMakerList](https://indiemakerlist.com/categories/saas/)

#### Supporting detail
- **Chrome extension base rates [WEAK, blog-sourced]:** 90%+ of extensions make $0, 87% have fewer than 1,000 installs, median first-year revenue is about $300–800/month, and $10K/month typically takes 18–24 months. — [nichecheck](https://nichecheck.com/blog/chrome-extension-revenue); [jakeinsight](https://jakeinsight.com/side-income/2026-03-03-build-and-sell-a-chrome-extension-as-a-developer/)
- **Shopify revenue share:** developers keep 100% of their first $1M lifetime gross app revenue, a one-time exemption counted from 1 Jan 2025, and pay 15% above that. This comes from a calculator site and was not checked against Shopify's docs. Vendor benchmarks put the "solid middle" at $2K–$20K MRR [WEAK]. Remember that MRR is not profit. — [weekonelabs](https://weekonelabs.com/tools/shopify-app-revenue-calculator); [adsx](https://adsx.com/blog/how-much-shopify-app-developers-make)
- **Job board timelines:**
  - Solo boards typically earn $2K–$10K/month at maturity.
  - Expect $0 in months 1–6 and $500–2K/month in months 6–12.
  - One founder reported $3–3.5K/month (Feb 2025), rising to $4,976 (Jun 2025).
  - — [Zack Liu](https://zackliu.substack.com/p/start-niche-job-board); [ideaproof](https://ideaproof.io/business-ideas/job-board)
- **Typical solo SaaS range:**
  - Blog guidance says successful micro-SaaS typically earns $1K–$20K MRR.
  - Early median MRR for productivity and dev-tool micro-SaaS is about $48–70/month [WEAK].
  - — [BigIdeasDB micro-SaaS guide](https://bigideasdb.com/help/micro-saas-ideas-guide); [BigIdeasDB examples](https://bigideasdb.com/solo-developer-saas-monthly-revenue-examples)

### Inferences
- The categories that keep producing $5K+/month without fame share one trait: **distribution comes with the product**. Examples: app-store search (Shopify, mobile), SEO on job listings, developer docs and integrations (APIs), and open-source GitHub stars (Postiz).
- The best match for an India-based solo dev targeting about $5.7K/month on evidence quality and copyability:
  1. A Shopify or e-commerce app for an underserved merchant workflow.
  2. A narrow B2B API or developer utility.
  3. A niche job board or marketplace (slow but very high margin).
  4. A narrow marketing or lead-gen tool for one industry.
- At $29–49/month, $5.7K MRR takes roughly 120–200 paying customers. ScreenshotOne's 800+ customers at about $25K implies about $30 ARPU, which supports this estimate.

### Gaps
- No sourced small-team revenue examples for **invoice/PDF tools, SEO tools, appointment schedulers, or web-to-PDF/forms**; the planned search never ran because the search budget ran out.
- Team size and founder location are missing for Notionlytics, POST BRIDGE, Hack2hire and Frontproxy.
- Starter Story's own category rankings were not retrieved.

## Key Question 4: Which notable indie products went from $0 to $10K+ MRR within 6–12 months, and how?

### Takeaway
Credible fast ramps (founder-reported) cluster in two patterns. The first is riding a new platform or AI wave with an existing audience or a well-timed X launch: SiteGPT ($10K MRR in month 1, 2023), TrustMRR ($25K MRR in days, Oct 2025), TypingMind ($1M in about a year). The second is serial rapid shipping until one product sticks: Setter AI found its product in month 3 of a "12 startups in 12 months" challenge and reached $10K/month about a year later. No-audience ramps are rarer, and AI-hype ramps often lose 30–50% to churn afterwards.

### Cited Findings
- **TrustMRR (Marc Lou):** built in about 1 day in October 2025; about $25K MRR within days; distribution through his X audience and the novelty of a verified leaderboard [SELF-REPORTED]. — [stealwhatworks](https://stealwhatworks.com/blogs/news/marc-lou-still-making-money)
- **Sleek (Mattia Pomelli):** a mobile AI design tool built in 3 weeks; $10K MRR within 6 weeks with no paid marketing [SELF-REPORTED]. — [IH: $10K MRR in six weeks](https://www.indiehackers.com/post/tech/hitting-10k-mrr-in-six-weeks-with-an-ai-design-tool-pEvmU5qkWS6ny0AR9SUv)
- **Setter AI (Josef Büttgen):**
  - He was running out of runway and started a 12-startups-in-12-months challenge.
  - The winning product came in month 3 and reached about $10K/month around a year later.
  - — [IH: From desperation to $10K MRR](https://www.indiehackers.com/post/tech/from-desperation-and-dwindling-runway-to-10k-mrr-VRQprGga5zF3UFDqiCqw)
- **Anonymous solo AI SaaS:** over $10K MRR within 3 months. — [IH: $10K MRR in 3 months](https://www.indiehackers.com/post/how-i-made-10k-mrr-in-3-months-for-my-last-ai-saas-solo-eeadd1c071)
- **Solo dev selling only on LinkedIn:** reached $10K MRR (podcast episode; details unverified). — [Podimo: Indie Hacker Podcast](https://podimo.com/en/shows/the-indie-hacker-podcast-with-fexingo-solo/episode/8259b94c-b310-5423-b992-22f2ea55c11a)
- **SiteGPT ([INDIAN] solo):** a weekend build in March 2023; over $10K MRR in month 1; then about 50% churn, recovering to $13–15K by mid-2023. — [IH AMA](https://www.indiehackers.com/post/i-reached-10k-mrr-with-my-ai-saas-product-in-1-month-ama-b9006cc5ca); [superframeworks](https://superframeworks.com/case-study/sitegpt)
- **TypingMind:** about $1M revenue in about a year of launch (2023–24). — [Starter Story](https://starterstory.com/typingmind-breakdown)
- **Photo AI:** launched Feb 2023; about $132K MRR by month 18. — [andrew.ooo](https://andrew.ooo/posts/pieter-levels-photo-ai-solo-founder/)
- **Design agency (service, not SaaS):** $0 to $10K MRR in 12 months through frequent posting and, above all, commenting on X; average client stays 10 months. — [IH: $0 to $10K MRR in 12 months](https://www.indiehackers.com/post/0-to-10k-mrr-in-12-months-3-things-that-actually-moved-the-needle-for-my-design-agency-7a98c3577f)
- **Low-reliability "case studies" to discount:**
  - "FormFlow AI": first $1K from cold DMs to Shopify store owners, then a free calculator for SEO, then prices raised to $99/$249.
  - Calmops timelines of 6/9/12 months.
  - Unbuiltlab's claim that "11–15% of indie hackers reach $10K MRR" over "14–20 months".
  - These read as illustrative or unsourced. — [unbuiltlab](https://unbuiltlab.com/blog/indie-hacker-10k-mrr-case-study); [Calmops](https://calmops.com/indie-hackers/side-project-to-10k-mrr-playbook/); [rethinklab 2026 playbook](https://rethinklab.co/blog/from-0-to-10k-mrr-a-2026-indie-hacker-playbook)
- **Time to first $1K (verified data):** Mobile Apps, Marketplace and Entertainment have a median of 1 month; Real Estate 7 months. — [DEV 5,596](https://dev.to/rudratosh/i-pulled-verified-revenue-for-5596-startups-heres-exactly-what-to-build-in-2026-11-benchmarks-4eij)

### Inferences
- For a founder without an audience, the reproducible version is:
  1. Ship small and often (the Setter AI pattern).
  2. Pick a category whose channel exists from day one: an app store, LinkedIn or cold outreach to a defined B2B list.
  3. Expect 6–18 months, not weeks.
- The 1-month ramps nearly all relied on hype timing or audience.

### Gaps
- No Stripe-verified list of 2025–2026 products that went from $0 to $10K in 6–12 months was found. TrustMRR's growth filters could not be opened.
- No sourced 2025–2026 Indian-founder fast-ramp case was found.

## Key Question 5: Why do small SaaS products fail, which categories are saturated in 2025–2026, and which validation methods best predict payment?

### Takeaway
Failure in small SaaS is mostly a distribution and demand problem, not a building problem:
- 79% of 423 indie post-mortems name no marketing channel at all.
- CB Insights' latest analysis puts poor product-market fit at 43% of shutdowns, with running out of cash (70%) as the final symptom.
- MicroConf's 2024 data shows about 60% of independent SaaS growing only 1–4% a month or flat/shrinking. Low prices ($1–9 entry plans) add about 3.4x less new MRR than $1,000+ entry plans. Free plans churn about 2x more than card-required trials.

Generic AI chatbots, AI image generators, AI writers, resume tools and agent wrappers (the OpenClaw boom and bust) are widely called saturated.

Direct evidence comparing validation methods is thin in this research. The best-supported signals are paid pre-commitment, higher entry pricing, a defined outreach channel before building, and serial cheap experiments.

### Cited Findings
**Failure data**
- **CB Insights, newer analysis** (431 VC-backed shutdowns since 2023; reason identified for 385): capital ran out 70% (the final event); poor PMF 43%; bad timing 29%; unsustainable unit economics 19%. Shutdowns could cite several causes. — [CB Insights](https://cbinsights.com/research/startup-failure-reasons-top)
- **CB Insights, older list** (101 post-mortems): no market need 42%; ran out of cash 29%. Commentators note that cash running out is a symptom, not a cause. — [Fortune 2014](https://fortune.com/2014/09/25/why-startups-fail-according-to-their-founders/); [Entrepreneur](https://entrepreneur.com/article/238088)
- **MicroConf State of Independent SaaS 2024 (growth and pricing):**
  - About 30% of respondents grow only 1–4% month on month, and about 30% are flat or shrinking.
  - $1,000+/month entry plans add about $1,073 in new MRR per month, versus about $316 for $1–9 entry plans.
  - Full-time founders grow 2.2x faster than part-time ones, and developer-led teams grow 1.7x faster.
  - — [MicroConf $10K–100K ARR](https://microconf.com/founders/10k-100k-arr); [MicroConf $100K–1M ARR](https://microconf.com/founders/100k-1m-arr)
- **MicroConf 2024 (churn, via podcast):** average monthly churn is about 11% for products with a free plan, versus about 5.5% for card-required free trials. No-card trials had about 2x the LTV despite higher churn. — [Startups For the Rest of Us ep. 721](https://www.startupsfortherestofus.com/episodes/episode-721-7-key-takeaways-from-the-2024-state-of-independent-saas-report)
- **MicroConf survey (836 respondents, per a blog):** about 38% sit in the $0–10K annual revenue band. Another source says 28% are under $1K MRR. — [Linked.Codes](https://lnks.work/blog/how-much-saas-founders-earn); [IncomeWiki](https://incomewiki.com/wiki/saas)
- **Sample size discrepancy:** MicroConf pages cite 469 founders (data from late 2023) in one place and about 700 in another. — [MicroConf 0–10K ARR](https://microconf.com/founders/0-10k-arr); [MicroConf saas-this-year](https://microconf.com/saas-this-year)
- **No 2025 MicroConf findings:** no published summary of the 2025 report was found. Freemius's "2025 State of Micro-SaaS" draws on MicroConf's roughly 700-founder survey (ads/marketing findings; the snippet was truncated). — [Freemius](https://freemius.com/blog/state-of-micro-saas-2025/)
- **Indie post-mortems (423):** 334 (79%) name no marketing or distribution channel. Among those that do, Reddit, SEO and LinkedIn are most common. Second-hand figure: 54% of 937 Stripe-verified IH products earn exactly $0. — [shubhq: Why most indie SaaS fails](https://shubhq.com/saas/research/saas-failure-postmortem/)
- **IH founder accounts:**
  - One founder spent 4 months building and had 0 paying customers at launch; "distribution was the real problem".
  - "SaaS is Dead?": AI coding made building trivial, so taste, distribution and retention decide outcomes.
  - One founder's free site earned more than 2x what his SaaS did.
  - One regretted skipping validation, not the building.
  - — [IH 0 customers](https://www.indiehackers.com/post/i-built-a-saas-that-got-0-paying-customers-at-launch-distribution-was-the-real-problem-all-along-4b4ff41e74); [IH SaaS is Dead?](https://www.indiehackers.com/post/saas-is-dead-ab916b1394); [IH free site](https://indiehackers.com/post/numbers/a-founder-says-his-free-site-netted-him-over-twice-what-his-saas-did-h7URZ0SJ2aIh2UZ5AZ47); [IH 48 hours after posting failed SaaS](https://www.indiehackers.com/post/48-hours-after-posting-my-failed-saas-what-i-learned-about-selling-code-92Y8hiDjejMdqnJCrlff); [Tech Startups Apr 2025](https://techstartups.com/2025/04/03/dear-founders-stop-building-saas-without-an-audience-and-distribution/)
- **Churn after a hype launch:** about 50% of SiteGPT customers churned after month 1. ShipFast revenue fell about 89% from its peak. — [superframeworks](https://superframeworks.com/case-study/sitegpt); [stealwhatworks](https://stealwhatworks.com/blogs/news/marc-lou-still-making-money)

**Saturated categories (2025–2026)**
- Content-marketing posts consistently list generic chatbot builders, image generators, AI writers and resume tools as zero-moat "wrapper-risk" categories. AI chatbot wrappers and AI image generators are called "completely flooded". The search summary did not say which of these pages made which claim, and all are content-marketing sources [WEAK]. — [groovyweb](https://www.groovyweb.co/blog/best-ai-saas-product-ideas-2026); [buildmvpfast](https://www.buildmvpfast.com/blog/ai-built-micro-saas-vs-traditional-saas-2026); [startupa.ge](https://startupa.ge/blog/micro-saas-ideas-2026); [preuve.ai](https://preuve.ai/blog/are-micro-saas-ideas-still-profitable-2026)
- Thin AI wrappers reportedly run 25–35% gross margins, against 70–85% for traditional SaaS (vendor blog) [WEAK]. — [preuve.ai](https://preuve.ai/blog/are-micro-saas-ideas-still-profitable-2026)
- Suggested open spaces are narrow vertical workflows: a specific insurance workflow, freight documents, property-management processes, manufacturing inspection [WEAK]. — [startupa.ge](https://startupa.ge/blog/micro-saas-ideas-2026); [buildmvpfast](https://www.buildmvpfast.com/blog/ai-built-micro-saas-vs-traditional-saas-2026)
- Verified-data signals of crowding:
  - The "AI" tag is the most crowded on TrustMRR (296 of 986) with a low average.
  - The OpenClaw agent-wrapper category averages about $870/month and fell after its Q1 2026 peak.
  - Productivity has the lowest share of $1K+ earners (5%) and a median MRR of $40.
  - Boilerplates decay fast (ShipFast).
  - — [agrahri](https://agrahri.com/guides/startup-revenue-analysis); [TrustMRR OpenClaw](https://trustmrr.com/special-category/openclaw); [Scoutr](https://www.scoutr.dev/startup-ideas); [BigIdeasDB](https://bigideasdb.com/trustmrr)

**Validation signals found**
- Post-mortem authors recommend picking one narrow customer type, doing distribution work before or alongside building, and treating buyer intent as the validation signal. — [shubhq](https://shubhq.com/saas/research/saas-failure-postmortem/)
- Job-board validation frameworks exist (a 5-signal scorecard). — [cavuno: validate a job board niche](https://cavuno.com/blog/validate-job-board-niche)
- Serial cheap experiments (12 in 12 months) found a $10K/month product in month 3. — [IH Setter AI](https://www.indiehackers.com/post/tech/from-desperation-and-dwindling-runway-to-10k-mrr-VRQprGga5zF3UFDqiCqw)

### Inferences
- For an India-based founder, the data point to:
  - B2B pricing ($29–99+/month), not ₹-priced consumer apps.
  - Card-required trials.
  - A named distribution channel chosen before writing code: an app store, SEO keyword volume, or a list of 50+ reachable prospects.
- Avoid generic AI chatbots, image tools and wrappers.
- Cloning a proven product for an underserved niche or geography fits the evidence: categories like social scheduling, website chatbots and job boards keep producing winners at different scales, and Shopify apps and job boards have been sold for $250K-level exits. This is inferred; no source here tested geography cloning directly.

### Gaps
- **Validation method effectiveness:** the dedicated searches on pre-sales, cold outreach to 50 prospects and concierge MVPs could not run (search budget exhausted). I found no sourced data comparing which validation method best predicts payment.
- **2025 State of Independent SaaS:** findings were not found. Check stateofindiesaas.com directly.
- **Saturation claims:** they come mainly from content-marketing blogs. Apart from the TrustMRR "AI" tag and OpenClaw figures, no rigorous 2025–2026 data on category saturation was found.
- **Acquire.com, Microns and Flippa:** data on which categories sell, and at what multiples for under-$100K-ARR listings, was not retrieved.
