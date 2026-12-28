# Grendizer Defense

An n8n workflow that posts a daily report of new critical vulnerabilities to Discord.

Every morning it asks the [NVD API](https://nvd.nist.gov/developers/vulnerabilities) for CVEs published in the last 24 hours with a critical CVSS v3 score (9.0 or higher), then posts the 10 with the highest scores in one message.

![The workflow in n8n](workflow.png)

The start of a real report in Discord, from 28 December 2026:

![A Discord message listing new critical CVEs with their scores, descriptions and links](discord-report.png)

## How it works

| Node | What it does |
| --- | --- |
| Every day at 09:00 / Run manually | Starts the workflow on a schedule or by hand |
| Get critical CVEs | Calls the NVD API, with up to three attempts |
| Build report | Sorts by score, shortens the descriptions and builds the Discord message |
| Build failure notice | Builds a warning if the request or the report step fails |
| Send to Discord | Posts the message through a webhook |

The message is red when there are critical CVEs, green when there are none, and orange when the check failed. That way a quiet day never looks the same as a broken workflow.

## Setup

You need [Node.js](https://nodejs.org) 24 and a Discord server you manage. On Windows, n8n 2.50.20 failed to install with Node.js 26.

1. Start n8n with `npx n8n@2.50.20`, then open <http://localhost:5678>.
2. Create a new workflow and choose **Import from File** in the menu. Pick `workflow.json`.
3. In Discord, open **Channel settings > Integrations > Webhooks**, create a webhook and copy its URL.
4. In n8n, open **Send to Discord**, create a Discord Webhook credential and paste the URL there.
5. Run the workflow once by hand. To get the daily report, publish it and keep n8n running.

The schedule uses the Europe/Amsterdam time zone. You can change it in the workflow settings.

## Security choices

- The webhook URL is stored as an n8n credential, so it is not in `workflow.json`. Anyone with that URL can post in the channel.
- CVE descriptions are outside text, so Markdown characters are escaped before they reach Discord.
- The NVD request needs no API key.

## Limitations

- If n8n is not running at 09:00, that day's report is skipped.
- A CVE that only gets its critical score more than 24 hours after publication is missed.
- CVEs scored only with CVSS v4 are not included.

This product uses the NVD API but is not endorsed or certified by the NVD.
