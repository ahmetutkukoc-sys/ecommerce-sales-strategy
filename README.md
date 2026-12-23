# ecommerce-sales-strategy

[Türkçe](README.tr.md)

A skill that makes your AI agent work on an online store's sales like a strategist: it reads what the site already has, ties every idea to a principle and its evidence, calculates whether the campaign makes money, and filters out what is legally risky. For online stores and service sites in any sector.

## What it does

- **Audits campaigns:** which discounts overlap, what is missing, what the worst-case cart costs you
- **Suggests ideas with reasons:** each one comes with its principle, the effort it takes and who has to decide
- **Checks the economics:** contribution margin, break-even ROAS, coupon stacking, points liability
- **Plans the funnel:** channels, automated flows, events to track, a starting budget split
- **Guides a new store:** scoping questions, page-by-page content, SEO, speed, legal pages, launch checklist
- **Says no:** it lists the ideas that do not suit your business, and why

## Install

**Claude Code**, as a plugin:

```
/plugin marketplace add ahmetutkukoc-sys/ecommerce-sales-strategy
/plugin install ecommerce-sales-strategy@ecommerce-sales-strategy
```

There is also a Turkish edition, `ecommerce-sales-strategy-tr`. Install one of the two, not both: they do the same job.

**Claude Code**, by hand: copy `skills/ecommerce-sales-strategy` into `~/.claude/skills/`.

**Other agents** that support the [Agent Skills](https://agentskills.io) format: copy the same folder into that agent's skills folder.

## Use

Ask in any language:

> Look at our store and tell me which campaigns are too much and which are missing.

> Design a subscription offer for our coffee shop and check that it leaves a profit.

> We are building a furniture store from scratch. What should each page have?

## What is inside

| File | Contents |
|---|---|
| [`SKILL.md`](skills/ecommerce-sales-strategy/SKILL.md) | Working order, business types, principle table, campaign economics, funnel and measurement, legal and ethical filter |
| [`sources.md`](skills/ecommerce-sales-strategy/references/sources.md) | Books, papers, case figures and links |
| [`idea-library.md`](skills/ecommerce-sales-strategy/references/idea-library.md) | Ideas for any sector, what is not recommended, rotating mechanics, campaign calendar |
| [`site-setup.md`](skills/ecommerce-sales-strategy/references/site-setup.md) | Scoping questions, page contents, SEO, speed, measurement, launch checklist |

## Limits

- **The legal rules and the calendar are for Türkiye.** For other markets the skill tells the agent to look up the local rules instead of applying the Turkish ones.
- The legal notes are general reminders, not legal advice. Have a lawyer check campaign and contract texts.
- The case figures were collected in December 2026. Check them before presenting them to anyone.

## Contributing

Issues and pull requests are welcome, especially legal guardrails and campaign calendars for other countries, and corrections to figures. Add a source link for every figure, and leave out client names and private data.

## License

[MIT](LICENSE)
