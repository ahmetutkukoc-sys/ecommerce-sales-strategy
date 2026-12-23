# Building a site around sales

A list to follow in order when building a new store or service site from scratch, or when renewing an existing one. Do not close a section before the previous one is finished; measurement and legal pages come before campaigns.

Items marked **(Türkiye)** apply to sellers in Türkiye. For another market, find the local equivalent.

## 1. Scoping questions

Find these out before starting. Write anything without an answer as an "open question"; do not fill it in with a guess.

- **Business:** type of business (table in SKILL.md), target customer, the 5 best-selling products or services, average order value, gross margin.
- **Catalogue:** number of products, variants (size, colour, flavour), state of the images, where product descriptions come from.
- **Operations:** where stock is managed (ERP, accounting software, marketplace panel), shipping company, warehouse, returns process.
- **Payment and invoicing:** payment provider or bank gateway, instalments, invoicing system; e-Arşiv and e-Fatura (electronic invoice) integrator (Türkiye).
- **Channels:** marketplaces, dealers, physical shop; how prices compare across channels.
- **Existing site:** current traffic, ranking pages, list of old URLs (for redirects), where the domain and email are hosted.
- **Marketing:** ad accounts, whether the pixel and GA4 are installed, email list and proof of consent, social media; İYS (message consent system) registration (Türkiye).
- **Legal identity:** company name, address, tax details, company registration; MERSİS number, ETBİS registration and KEP address (Türkiye).
- **Claims:** documents for everything the client wants to say, such as "official", "manufacturer", certificates or awards.

## 2. Choosing the platform

| Option | When | Watch out |
|---|---|---|
| Hosted e-commerce platform (SaaS) | Standard catalogue and payment, fast launch, small team | Subscription, points and custom campaign logic run into plug-ins or platform limits; monthly fee and commission |
| Custom build | Subscription, points, bundles or a custom flow are at the centre of the business; speed and design should stand out | The agency or the client is responsible for maintenance, security and the server; who looks after it must be in writing before handover |
| Hybrid | The store runs on a hosted platform, campaign and content pages are custom | Keeping measurement and sessions consistent between two systems |

Three questions for the decision: Does the campaign setup fit the platform? Will the client be able to update content themselves? Who will do the maintenance?

## 3. Pages and what each one needs

### Home page
- On the first screen: what is sold, to whom, and why from this site. One sentence and one main button. Basis: StoryBrand, Pre-Suasion.
- Directly below it a trust strip: shipping, returns, secure payment, delivery time. Only real terms.
- Category entries, best sellers, one offer section (bundle, subscription or welcome offer).
- Real social proof: reviews, customer photos, press. If there is none, do not leave the section empty; remove it.
- A short brand story; FAQ; newsletter sign-up with marketing consent.
- No two sections that do the same job. The more sections there are, the weaker each one becomes.

### Category page
- Filters that suit the business (type, size, price, feature), sorting, unit price, stock status.
- A "which one is right for you?" shortcut: a short quiz or 2 suggestions.
- Original category text at the top or bottom of the page (SEO).
- Empty results: why it is empty and what the visitor can do.

### Product page
- Title, price, unit price; if there is a discount, the old price is the lowest of the last 30 days.
- Variant selection, stock status, estimated delivery date.
- On mobile, "Add to cart" fixed at the bottom of the screen.
- Subscription or bundle options side by side; none of them pre-ticked.
- Trust elements: returns, shipping, payment, manufacturer or warranty details.
- Contents, technical details, usage; a calculator and daily cost where relevant.
- Real reviews and questions; a short vertical video.
- At most one row of related products or bundles.
- Structured data: Product, Offer and, if real, AggregateRating.

### Cart
- The amount left to reach the free shipping threshold.
- The coupon field as an unobtrusive link (an open coupon box sends people off "looking for a coupon").
- At most 1–2 cross-sell products.
- Subtotal, discounts, shipping and total shown clearly, tax included where the market expects it (VAT is included in Türkiye and the EU).

### Checkout
- Checkout without an account; an account is offered in one tap after the order.
- Few steps, address autocomplete, personal or company invoice.
- 3D Secure, instalment table where instalments are common; card details are entered on the payment provider's page or frame and never stored on the site.
- Consent to the terms the law requires; the box starts unticked. In Türkiye: the pre-contract information form and the distance sales contract.
- An error message that says what happened and what to do; the cart is not lost.

### Thank-you page and order emails
- Order summary, shipping details, when it will arrive.
- Account offer, refer a friend, usage guide. Basis: peak–end rule.
- Emails: order received, shipped, delivered, review request, return received. All in the brand's tone and readable on mobile.

### My account
- Orders and tracking, return requests, addresses, invoices.
- Subscription management: skip, postpone, send now, frequency, pause and a visible cancel option.
- Points, level, referral link; profile details (for the calculator and personalisation).
- Managing communication consents (email, SMS).

### On service sites
- One problem, one solution and one call to action per service page.
- Case studies: before, after, duration, the client's words (real, with permission).
- A short quote form (at most 5 fields), WhatsApp and phone; an appointment calendar.
- "What determines the price" and scoping questions instead of a price.

### Company and legal pages
- About us, contact (company name, address, phone, email, registration number).
- Privacy notice, explicit consent text if needed, cookie policy and cookie consent panel. In Türkiye these follow KVKK.
- Privacy policy, membership agreement.
- Terms of sale, pre-contract information, return and withdrawal terms, shipping and delivery.
- A campaign terms page: duration, limits and stacking rule of every campaign.
- A lawyer checks the texts; template texts are not published as they are.

## 4. Technical SEO

- If an existing site is being renewed, a **301 redirect map from old URL to new URL**. A missing map is the most common reason for losing traffic in a redesign.
- Clean and permanent URLs, canonical tag, XML sitemap, robots.txt.
- One H1 per page, original title and description; alt text on images.
- Structured data: Product and Offer, BreadcrumbList, Organization. Only with information that is real and visible on the page.
- Merchant Center product feed (price, stock, GTIN, image) and Search Console verification.
- Plan for category texts, guides and blog: it comes from the questions customers ask.
- The preview environment is closed to search engines (noindex or password); this block is removed at launch.

## 5. Speed

The "good" thresholds of Core Web Vitals, for 75% of real mobile users:

| Metric | Target |
|---|---|
| LCP (largest content becomes visible) | 2.5 seconds or less |
| INP (response to interaction) | 200 milliseconds or less |
| CLS (layout shift) | 0.1 or less |

- Images in AVIF or WebP, sized with `srcset`, with `width` and `height` on every image.
- `fetchpriority="high"` on the first-screen image, `loading="lazy"` on the others.
- Fonts hosted on the site, at most 2 files preloaded, `font-display: swap`.
- Chat, pixels and similar third-party code load late and through Tag Manager.
- Compression (Brotli or gzip), cache headers and a CDN if needed.
- The lab score in PageSpeed and real user data are different things; show them to the client separately.

## 6. Mobile and accessibility

- Design at 375 pixels wide first; no horizontal scrolling.
- Touch targets of at least 44 pixels; the main button within thumb reach.
- Usable by keyboard with visible focus; visible labels and the right input types (email, phone) in forms.
- Text contrast of at least 4.5:1; respect the reduced-motion preference.

## 7. Measurement setup

- GA4 e-commerce events: `view_item`, `add_to_cart`, `begin_checkout`, `add_payment_info`, `purchase`. With value, currency and item list.
- Meta Pixel and the Conversions API; if the same event is sent both ways, deduplicate with `event_id`.
- Google Ads conversion and enhanced conversions.
- Cookie consent panel and Consent Mode; no marketing cookie loads before consent.
- On service sites, form submissions, WhatsApp clicks and phone clicks as conversions.
- Verify the setup with a test order: events must appear in GA4 DebugView and in Meta's event testing tool.

## 8. Operations and integrations

- Payment provider or bank gateway, refund and partial refund flow.
- Shipping integration: label, tracking number, delivery notification.
- Invoicing integration; e-Arşiv and e-Fatura (Türkiye).
- Stock sync if there is a marketplace; the same product must not sell in two places and push stock below zero.
- Email and SMS provider, consent records (İYS integration in Türkiye), WhatsApp Business.
- Admin panel roles: separate permissions for orders, content and settings.

## 9. Security

- HTTPS and HSTS; security headers.
- Two-step verification and an attempt limit on the admin login.
- Passwords stored with a strong algorithm; CSRF protection on forms.
- Card data is not kept on the site.
- Up-to-date dependencies; regular backups and a restore that has been tested at least once.

## 10. Pre-launch check

- A test order with a real card, followed by a refund.
- All emails and SMS messages triggered and checked.
- The main flow on mobile and desktop: home → category → product → cart → checkout → thank you.
- 404 page, redirect map, sitemap, robots; the preview noindex removed.
- Measurement events verified; the cookie panel works.
- Legal texts in place and current; prices shown with tax as the market requires; contact details correct.
- Campaign terms, coupon limits and the stacking rule tested (the worst cart was tried).
- Sample content, reviews labelled "Sample" and test images removed.

## 11. The first 30 days after launch

- Every day in the first week: payment errors, server errors, 404s, missing redirects.
- Search Console coverage and indexing reports; sitemap submitted.
- Funnel breakdown: how many people leave at which step.
- Heat map or session recording, with cookie consent; first customer feedback.
- Report on day 30: traffic sources, conversion rate, average order value, best sellers, first campaign proposal. Numeric targets are set only after this data.

## 12. Preview and demo rules

- Sample reviews, figures and images in a preview shown to the client are labelled "Sample".
- A preview has no real payment or card field; every page says that it is a demo.
- A claim the client has not confirmed is not used, even in a preview.
- The preview is closed to search engines.

## 13. Scope and proposal

Divide the proposal into phases, each with its own output and approval point:

1. Discovery and preliminary analysis (competitors, existing site, state of measurement).
2. Information architecture and design.
3. Development and integrations.
4. Content: product texts, images, sending the legal texts to a lawyer.
5. Testing and launch.
6. Maintenance and growth: monthly updates, security, campaigns and reporting.

The main factors that determine the price: number of products and data quality, custom campaign logic (subscription, points, bundles), number of integrations (payment, shipping, invoicing, marketplace, ERP), content production and number of languages. The proposal must state who does the maintenance and how many hours it includes.
