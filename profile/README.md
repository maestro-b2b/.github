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
