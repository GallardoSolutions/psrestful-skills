# PSRESTful API skill

`psrestful-api` teaches a coding agent to integrate with the [PSRESTful API](https://docs.psrestful.com), the REST API in front of PromoStandards suppliers. It covers products, stock, prices, images, purchase orders, order status and tracking.

## Install in Claude Code

```
/plugin marketplace add GallardoSolutions/psrestful-skills
/plugin install psrestful-api@psrestful-skills
```

Then ask for what you need, such as "sync this supplier's stock to a CSV file every night" or "show the tracking numbers of this purchase order". Claude Code loads the skill when it fits, or call it with `/psrestful-api:integration`.

## Other agents

For an agent that reads `SKILL.md` files, copy the `skills/integration` folder to its skills folder. The skill is plain Markdown and links to the live API reference for details.

## What you need

A PSRESTful account and an API key, in the environment variable `PSRESTFUL_API_KEY`. The Free plan has 10 calls a day, which isn't enough for an agent to build and test most integrations. New accounts start with a 14-day trial of 1,000 calls a day.

Building a Shopify theme with PromoSync data? That's a different skill: [promosync-skills](https://github.com/GallardoSolutions/promosync-skills).

Changes are in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
