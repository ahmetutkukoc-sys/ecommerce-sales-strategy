---
name: ecommerce-sales-strategy
description: Use when planning growth, promotions or conversion for any online store or lead-generation site, when auditing existing campaigns ("which campaign is too much or missing"), when designing discounts, coupons, subscriptions, loyalty points, bundles, prize wheels or a campaign calendar, when planning a sales funnel, ads and measurement, when structuring a home page or product page, when building or launching a store, or when applying consumer psychology (Cialdini, Kahneman, Hormozi) to a site. Also covers legal guardrails for selling in Türkiye (KVKK, İYS, distance selling, 30-day lowest price, prize draws, pre-ticked options, fake urgency).
---

# E-commerce sales strategy

For answering "what would increase sales?" about a site or an offer with evidence and within the law, and for building a new site around sales from the start.

| File | Contents |
|---|---|
| `references/sources.md` | Books, papers, case figures and links |
| `references/idea-library.md` | Ideas for any sector, rotating mechanics, campaign calendar for Türkiye |
| `references/site-setup.md` | For a new site: scoping questions, page-by-page content, SEO, speed, measurement, legal pages, launch checklist |

This skill is brand-neutral. Client-specific information (prices, campaign settings, decisions, pending approvals) is never written here; it belongs in the project's own notes or files. If such notes exist, read them before starting.

## First, identify the type of business

The same mechanic does not suit every business. Place the business in one or more of these types:

| Type | Examples | Main growth lever | Mechanics that stand out | Watch out |
|---|---|---|---|---|
| Repeat-purchase product | Pet food, coffee, cosmetics, supplements, cleaning | Repeat order rate, customer lifetime value | Subscription, run-out reminder, points, bundles, calculator | A first-order discount eats margin fast |
| One-off, high-priced product | Furniture, electronics, jewellery | Trust and ease of decision | Instalments, comparison, expert advice, return guarantee, guides | Long decision time; retarget for 30–90 days |
| Gift and seasonal product | Flowers, chocolate, gift boxes | The calendar | Special-day campaign, gift note, order-by date | Announce the shipping cut-off honestly |
| Service or lead generation | Architecture, clinic, agency, education | Conversion of forms, calls and WhatsApp | Case studies, quote form, appointments, the expert's face | Cart mechanics do not fit; ask scoping questions instead of showing prices |
| Manufacturer or brand store | A brand that also sells through marketplaces and dealers | Channel balance | Value only the direct channel offers: subscription, sets, early access, personalisation | Do not start a price war with dealers; interfering with dealer prices is a competition law matter |

## Working order

1. **Read what already exists.** Check the site or code for mechanics already in place: coupons, subscription, points, bundles, reminders, cancellation flow, calculator, default options. Do not present an existing feature as a new idea; propose the missing part. For example, instead of "personalisation" say "profiles exist, but the category page does not use them".
2. **Understand the business.** Answer these questions; if you do not know an answer, write that you do not know:
   - Which type in the table above is it?
   - Which country does it sell in? This decides the law, the calendar and the payment habits.
   - Is the seller the manufacturer or a dealer? Is there a marketplace or dealer conflict?
   - What are the average order value and gross margin?
   - Scale: how many orders a month, how many active customers?
   - Is measurement (pixel, GA4, server-side conversions) installed?
3. **If a new site is being built,** follow `references/site-setup.md` in order. Move on to campaign ideas only once measurement and the core pages are ready.
4. **Tie every idea to a principle.** Use the table below. Write four things for each idea:
   - what it is;
   - why it should work (principle and evidence);
   - **effort:** Ready / Small build / New build;
   - **who decides:** done in code / client decision / operations / legal.
5. **Check the economics.** Think like an accountant and calculate the worst-case cart (see below).
6. **Run the legal and ethical filter.** Remove an idea that fails it, or mark it "lawyer first".
7. **Prioritise.** Make a table of at most 5 items and write a "why first" for each.
8. **Write what you do not recommend.** List ideas from the sources that do not suit this business, with the reason. Example: paid membership only works at large scale.

If expert roles are requested (marketer, business developer, accountant), ask each role's question separately:
- **Marketer:** Does this campaign win customers, or does it cheapen the brand?
- **Business developer:** Does it grow repeat orders and the channel?
- **Accountant:** Does it leave a profit? Does it create a liability?

## Principles and how they appear on a site

| Principle | Source | On the site | Watch out |
|---|---|---|---|
| Social proof | Cialdini | Real reviews and stars, customer videos, "X people this week" only with real data | No invented reviews or counters |
| Authority | Cialdini | Certificates, manufacturer details, a printable product page for the expert (vet, dermatologist, engineer) | Claims such as "expert approved" need documents |
| Scarcity | Cialdini | A genuinely limited batch or series, a real end time | Fake stock levels and countdowns are illegal in many markets, including Türkiye |
| Reciprocity | Cialdini | An unannounced gift with the first order, a handwritten note | An unexpected gift is stronger than an advertised one |
| Consistency | Cialdini | A small first step: trial size, filling in a profile, a free discovery call | |
| Unity | Cialdini 2021 | Local identity, a donation partnership, community | |
| Anchoring | Kahneman | Show the large pack or expensive plan first; unit price | |
| Loss aversion | Kahneman, Tversky 1979 | Describe the missed gain: "the extra shipping you pay every month" | Do not create guilt or fear |
| Peak–end rule | Kahneman | Unboxing, thank-you page, one-tap feedback after delivery | |
| Default option | Thaler, Sunstein | Place the recommended option first and make it visible | Türkiye: extra charges cannot be collected through a pre-ticked option |
| Mental accounting | Thaler 1985 | "Free shipping", "the 6th one is on us", bundle price | Calculate the total effective discount |
| Pennies a day | Gourville 1998 | "90 cents a day": turn a large price into a cost per day or per use | Base the calculation on real usage |
| Decoy option | Huber, Payne, Puto 1982 | A table of three bundles or plans | |
| Choice overload | Iyengar, Lepper 2000 | "2 suggestions for you" instead of 40 products | A 2010 meta-analysis found an average effect near zero; test it |
| The word "free" | Ariely | Free trial, shipping, sample, discovery call | One of Ariely's studies was retracted in 2021; use him as a source of ideas |
| Habit loop | Eyal, Hooked | Trigger (running-out message) → action (one tap) → reward → investment (profile, diary) | Variable rewards can introduce an element of chance |
| Sharing | Berger, STEPPS | Practical tools (calculator), a visible product (name label), emotion, story | |
| Perceived value | Sutherland, Alchemy | Small changes in perception: message, order, packaging | |
| Extended self | Belk 1988 | The name of the customer (or their child, pet or home) instead of the product; a personal page | |
| Endowed progress | Nunes, Drèze 2006 | The first stamp on a loyalty card is already filled; a profile starts at "40% complete" | Completion rose from 19% to 34% when 2 stamps were pre-filled |
| Fresh start | Dai, Milkman, Riis 2014 | A message at a new month, a birthday or a change of life stage | |
| Risk reversal | Hormozi, $100M Offers | "If you don't like it, we'll exchange it"; the trial fee becomes a coupon | Does not replace the legal right of withdrawal |
| Reach and availability | Sharp, How Brands Grow | Continuous advertising to a broad audience, being visible in brand searches | Do not invest in loyalty alone |
| Story structure | Miller, StoryBrand | Home page: problem → plan → call to action; the customer is the hero, the brand is the guide | |

## Campaign economics

Run these checks before every recommendation:

- **Contribution margin.** What is left per order = discounted price − product cost − shipping − payment fee − packaging. If a campaign pushes this below zero, it may only be opened as a deliberate investment in acquiring customers.
- **Break-even ROAS.** 1 ÷ contribution margin rate. At a 40% contribution margin, advertising breaks even at a ROAS of 2.5; the target must be higher.
- **Acquisition cost and lifetime value.** Lifetime contribution ÷ customer acquisition cost should be at least 3. A loss on the first order can be acceptable for a repeat-purchase product, but not for a one-off product.
- **Stacking order and the worst cart.** Line discount, then coupon, then points. Calculate the most expensive cart in this order.
  - Example: a 15% prepaid plan discount followed by a 20% welcome coupon adds up to 32%.
- **Coupon cap.** Every percentage coupon needs a maximum amount in money. On lines that are already discounted, such as prepaid plans, bundles and sets, the coupon should be invalid or limited.
- **Free shipping threshold.** "Free on every order" loses money on small carts. Set the threshold slightly above the average order value. Always free for subscriptions and threshold-based for one-off orders is the safer setup.
- **"Every Nth order free".** Calculate the effective discount:
  - a 10% subscription discount plus every 6th product free comes to about 25% in total;
  - give a low-cost reward (sample, accessory) or points instead of a full product.
- **Points liability.** The cash value of issued points is a liability. Set an expiry date and make a provision in the accounts.
- **Cost of chance games.** Calculate the expected daily value of a prize wheel. If the value is low, the wheel is only a distraction.
- **Prepaid plan risk.** With an annual prepaid sale, the seller carries the price-increase and stock risk. Prepayment and refund terms must be legally clear.
- **Measure of success.** When each campaign ends, look at three figures:
  - the number of new subscribers or new customers;
  - the discount cost as a share of the extra revenue the campaign brought in;
  - whether sales drop as soon as the campaign ends. If they do, the campaign only pulled sales forward.

## Campaign rotation rules

1. One main campaign and one small campaign a month. At most two campaigns open at the same time.
2. Discounts are the last resort. Try points, gifts, trial sizes and badges first. A big discount twice a year.
3. No fake urgency. A countdown appears only for a real end time, and a stock warning only for real stock.
4. The old price shown next to a discounted price is the lowest price of the last 30 days.
5. If there is an element of chance, a lawyer looks at it first.
6. Measure every campaign with the three figures above.

## Funnel and measurement

- **Four stages:**
  - **Discovery:** Reels and TikTok, customer videos, creators. Measure: views, new visitors.
  - **Consideration:** brand and category search, retargeting, calculator, guides. Measure: product views, add to cart.
  - **Purchase:** Google Shopping and Performance Max, Meta catalogue, abandoned cart, first-order offer. Measure: ROAS, cost per customer.
  - **Repeat:** run-out reminder, automatic order, WhatsApp, review request. Measure: 90-day repeat purchase rate, customer lifetime value.
- **Automated flows:**
  - welcome;
  - abandoned cart (after 1 hour, 24 hours and 72 hours);
  - post-purchase usage guide and review request;
  - "running out": 5 days before the estimated end;
  - back in stock;
  - win-back for customers with no order in 90 days.
- **Service sites** need different flows: reply within 5 minutes of a form submission, remind 2 and 7 days after a quote, send a new case study 90 days after a lost quote.
- **Retargeting windows:** added to cart 7 days, viewed a product 30 days, purchased 180 days. Extend the windows for high-priced products.
- **Events to set up:** product view, add to cart, checkout start, purchase, sign-up, newsletter sign-up, back-in-stock request, WhatsApp click, form submission, calculator use.
- **Infrastructure:**
  - Install Meta Pixel and the Conversions API, GA4, Tag Manager, a Merchant Center product feed and a cookie consent panel.
  - Put UTM parameters on every link: `utm_source / utm_medium / utm_campaign / utm_content`.
- **Starting budget split** (a starting point for e-commerce, not a rule): Google 40%, Meta 40%, TikTok 10%, creators 10%. For service sites, start with a focus on search. Shift the split using the first 30 days of data.
- **Rule:** Do not set numeric targets without data. Do not say "we will increase sales by X%"; say "after 30 days you will see where every order came from".
- **Creative rules:**
  - Show the product or the result in the first 3 seconds.
  - Put one offer in each ad: price, free shipping, speed, authenticity or guarantee.
  - Language and tone follow the brand guidelines. Without guidelines, use plain language, few exclamation marks and buttons in the customer's language.

## Legal and ethical filter

Do not give legal verdicts. Mark a risky point "check with your lawyer".

**Match the rules to the market first.** The details under "In Türkiye" are for Türkiye only. For any other market, the legal part of your answer is this table, one row per risky mechanic:

| Mechanic | Topic to check | Rule found | Source |
|---|---|---|---|
| Prize wheel | Prize draws and games of chance | What the opened page says | Link to the page you opened in this session |
| Countdown timer | Urgency claims | Not verified, ask a local lawyer | None opened |

Fill "Rule found" only from a page you opened in this session. Without one, the row reads like the second example: "Not verified, ask a local lawyer", and the answer names no law, regulator or year for it. Rules get replaced and struck down, so memory is not a source. Example: the US FTC's 2024 "click-to-cancel" amendments to its Negative Option Rule are still widely quoted, but [a court vacated them in July 2025](https://www.wilmerhale.com/en/insights/client-alerts/20250801-eighth-circuit-vacates-the-ftcs-click-to-cancel-rule-but-federal-and-state-regulators-likely-to-remain-active).

Topics that usually need checking: reference prices for discounts, reviews and urgency claims, prize draws, pre-ticked options, cancelling subscriptions, right of withdrawal, marketing consent, cookies and personal data.

**In every market:**

- **No fake urgency, fake stock or fake social proof.** It destroys trust and is commonly treated as an unfair commercial practice.
- **No invented reviews, results or references.** Sample content in a preview is labelled "Sample". AI-generated images are labelled "AI-generated, sample".
- **Claims** ("official store", "from the manufacturer", "long expiry date", certificates, "expert approved") are not used until the client has confirmed them with documents.
- **Guarantee campaigns** ("if you don't like it, we'll exchange it") come on top of the legal right of withdrawal and do not replace it.

**In Türkiye:**

- **Discount advertising:** the old price used for comparison is the lowest price applied in the last 30 days.
- **Claims such as "cheapest", "best" or "number 1"** must be provable; comparative advertising has its own rules.
- **Prize draws and rewards based on chance** (including prize wheels) may require a permit from the National Lottery Administration (Milli Piyango İdaresi).
  - Safer: a contest judged by a jury, a vote with a certain outcome, or a box whose contents are a surprise but whose value is known.
- **Extra charges cannot be collected through a pre-ticked option** (Distance Contracts Regulation, Mesafeli Sözleşmeler Yönetmeliği). Cancelling a subscription must be easy and visible. The cancellation screen may offer "skip, postpone, pause", but must not hide the cancellation.
- **Distance selling:** the pre-contract information form and the distance sales contract are shown before the order, the consent box starts unticked, and the right of withdrawal and return terms are written clearly. The seller must be registered with ETBİS, the national e-commerce registry.
- **Commercial email and SMS** require consent and registration with İYS, the national message consent system. Cookie consent and the privacy notice fall under KVKK, the personal data protection law.
- **Interfering with a dealer's selling price** (resale price maintenance) is sensitive under the Competition Act. Do not make recommendations on it.

## Output format

- Write in the user's language, addressing the reader directly, in short sentences.
- Group ideas by function: price perception, risk, personalisation, loyalty, product or manufacturer advantage, ease of decision, content.
- End each idea with its basis and an **effort / decision owner** label.
- Finish with a priority table and a "what I don't recommend" section.
- If something needs to be implemented, make the last paragraph a confirmation question that says in plain words what will be done and where.
- If you are preparing a document for a client, say in the first line who it is written for.
- When you learn something new and general (a source, a case figure, an idea that worked), suggest that the user add it to the `references/` files of their own copy or contribute it to the repository. Never add client-specific information.
