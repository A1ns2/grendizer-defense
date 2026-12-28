# Grendizer Defense

An n8n workflow that posts a daily report of new critical vulnerabilities to Discord, with short summaries written by a local AI model.

Every morning it asks the [NVD API](https://nvd.nist.gov/developers/vulnerabilities) for CVEs published in the last 24 hours with a critical CVSS v3 score (9.0 or higher). It takes the 10 with the highest scores, has a model in [Ollama](https://ollama.com) summarise each one in plain language, and posts them in one message. The model runs on your own computer, so it needs no API key or paid service.

![The workflow in n8n](workflow.png)

The start of a real report in Discord, from 28 December 2026:

![A Discord message listing new critical CVEs with their scores, AI summaries, fixed versions and links](discord-report.png)

## How it works

| Node | What it does |
| --- | --- |
| Every day at 09:00 / Run manually | Starts the workflow on a schedule or by hand |
| Get critical CVEs | Calls the NVD API, with up to three attempts |
| Select highest scores | Sorts by score and keeps the top 10 |
| Any critical CVEs? | Skips the AI step on days without critical CVEs |
| One item per CVE | Splits the list, so each CVE gets its own request |
| Explain with Ollama | Asks the local model for a one-sentence summary |
| Build report | Checks the summaries, finds fixed versions and builds the Discord message |
| Build failure notice | Builds a warning if the CVE data cannot be fetched or read |
| Send to Discord | Posts the message through a webhook |

The message is red when there are critical CVEs, green when there are none, and orange when the check failed. That way a quiet day never looks the same as a broken workflow.

If Ollama is not running, the report is still sent, with the original NVD text instead of the summaries.

## Keeping the AI in check

During testing, the model told readers to "update immediately" for products with no known fix. It also named a weakness that was not in the CVE text. So the model now only writes the summary, and code handles or checks the rest:

- **Scores, IDs and links** always come from NVD.
- **Fixed versions** are found in the NVD text with fixed rules, not by the model.
- **A summary is thrown out** if it contains a link, a version number that is not in the NVD text, or a common weakness name that the NVD text does not use. The original text is shown instead.
- **Prompt injection:** CVE text comes from outside and could contain instructions aimed at the model. The model is told to treat it as data, has no tools, and sees one CVE at a time. This limits the damage but does not rule out a misleading summary.
- **Markdown** in CVE text and model output is escaped before it reaches Discord.

## Setup

You need [Ollama](https://ollama.com) and a Discord server you manage. Download the model first with `ollama pull qwen3.5:9b` (about 6.6 GB). To use another one, change the model name in **Explain with Ollama**.

### 1. Start n8n

**With Docker.** Tested on Windows with Docker Desktop.

1. Put `docker-compose.yml` in a folder and open a terminal there.
2. Create a `.env` file with a random secret. The two containers use it to talk to each other. On Windows:

   ```
   powershell -Command "'N8N_RUNNERS_AUTH_TOKEN=' + [guid]::NewGuid().ToString('N') + [guid]::NewGuid().ToString('N') | Set-Content -Encoding ascii .env"
   ```

   On macOS or Linux:

   ```
   echo "N8N_RUNNERS_AUTH_TOKEN=$(openssl rand -hex 32)" > .env
   ```

3. Run `docker compose up -d`.

n8n is only reachable from your own computer, and code from Code nodes runs in a separate container. Your data is kept in the `n8n_data` volume. `docker compose down` keeps it, but `docker compose down -v` deletes it. On Linux without Docker Desktop, `host.docker.internal` needs extra setup before n8n can reach Ollama.

**Without Docker.** Install [Node.js](https://nodejs.org) 24 and run `npx n8n@2.50.20`. On Windows, this version failed to install with Node.js 26.

### 2. Import the workflow

1. Open <http://localhost:5678> and create an account.
2. Create a new workflow and choose **Import from File** in the menu. Pick `workflow-docker.json` if you use Docker, or `workflow.json` if you don't. Only the address of Ollama is different.
3. In Discord, open **Channel settings > Integrations > Webhooks**, create a webhook and copy its URL.
4. In n8n, open **Send to Discord**, create a Discord Webhook credential and paste the URL there.
5. Run the workflow once by hand. To get the daily report, publish it and keep n8n and Ollama running.

The schedule uses the Europe/Amsterdam time zone. You can change it in the workflow settings.

The webhook URL is stored as an n8n credential, so it is not in the workflow files. Keep it private, because anyone with that URL can post in the channel. Keep `.env` out of Git too.

## Limitations

- AI summaries can still be wrong or leave out details, such as some of the affected versions. Check the NVD page before acting.
- "Fixed in" only shows versions that the NVD text states in a common way, such as "before 1.6.4" or "upgrading to version 1.10.6".
- If n8n is not running at 09:00, that day's report is skipped.
- A CVE that only gets its critical score more than 24 hours after publication is missed.
- CVEs scored only with CVSS v4 are not included.

This product uses the NVD API but is not endorsed or certified by the NVD.
