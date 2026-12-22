# Maestro

[Maestro](https://maestrogtm.com/) runs LinkedIn and Meta campaigns for B2B companies. We build tools to answer questions that come up when we plan those campaigns.

## What are other companies advertising?

Search the [B2B Ad Library](https://maestrogtm.com/b2b-ad-library/) by company, phrase or image. Open an ad to see the creative and, when available, the landing page it led to.

To try the public API, this request returns up to three ads matching “payroll” in JSON.

```sh
curl -fsS 'https://library.maestrogtm.com/api/v1/search?q=payroll&limit=3'
```

The [connection guide](https://maestrogtm.com/b2b-ad-library/connect/) explains how to search the same library from Claude or ChatGPT. The [API reference](https://library.maestrogtm.com/openapi.json) lists the available filters.

## What changed since the last campaign review?

[Ad Watch](https://github.com/timkeeeeeen/maestro-ad-watch) compares two snapshots of an advertiser’s ads. It shows which ads appeared in one snapshot or both. Use the browser tool or export a CSV from Node.js.

## Will the artwork fit?

[Creative Check](https://github.com/timkeeeeeen/maestro-creative-check) checks a folder of ad images against placement size rules. To inspect a crop before sending the design for review, open the [Facebook and Instagram ad mockup tool](https://maestrogtm.com/facebook-ad-mockup/).

## Will the copy fit?

Use [Ad Copy Check](https://github.com/timkeeeeeen/maestro-ad-copy-check) to check a CSV of LinkedIn ad drafts for length and formatting issues. For a single ad, put the headline and image together in the [LinkedIn ad mockup](https://maestrogtm.com/linkedin-ad-mockup/).

## Which campaign costs less per qualified lead?

A campaign that spends $12,000 to get 400 leads costs $30 per lead. If sales qualifies 90, the cost per qualified lead is $133.33. Another campaign at the same spend could bring in 600 leads at $20 each but cost $200 per qualified lead if only 60 qualify.

1. For Meta campaigns, convert an ad-level Insights export with [Meta Import](https://github.com/timkeeeeeen/maestro-meta-import) and open the [reporting template](https://maestrogtm.com/facebook-ads-reporting-template/).
2. For LinkedIn campaigns, use [Lead Audit](https://github.com/timkeeeeeen/maestro-lead-audit) to spot missing or repeated form responses before comparing CRM totals.
3. Enter spend and lead counts in the [cost per lead calculator](https://maestrogtm.com/cost-per-lead-calculator/). Export both reports and run [CPL Compare](https://github.com/timkeeeeeen/maestro-cpl-compare) to see which campaign costs less at each stage.

## What happens after the click?

[Content OS](https://github.com/timkeeeeeen/content-os) turns approved source material into a landing page or a downloadable guide. For a paid offer, [Owned Funnel Builder](https://github.com/timkeeeeeen/owned-funnel-builder) includes checkout and file delivery. Use the [checkout test plan](https://maestrogtm.com/owned-funnel-builder/) before sending traffic.
