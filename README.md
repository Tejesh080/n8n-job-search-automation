# JobAI

A job hunting bot I built in n8n. It runs once a night, searches two job boards, scores every job against my resume using an LLM, saves the lot to a Google Sheet, and sends me a short list on Telegram.

I built it because I was checking job boards every morning and reading the same ads over and over. Half the roles were too senior, half I had already seen the day before, and the ones worth applying to were buried. So I made something to do the boring part.

![Architecture](docs/architecture.svg)

<!-- Once you add docs/screenshots/workflow-canvas.png, uncomment this:
![The workflow in n8n](docs/screenshots/workflow-canvas.png)
-->

## What it does

Every night at 9pm Adelaide time:

1. Picks two search terms for the day. One is an analyst role, one is an AI role.
2. Searches Adzuna and Jooble for each term, once pinned to Adelaide and once across all of Australia.
3. Drops anything it has already seen before, and anything too senior.
4. Scores what is left and keeps the best 25.
5. Sends each of those to DeepSeek along with my resume. Gets back a match score out of 100, the skills I am missing, and an apply / maybe / skip call.
6. Writes everything to a Google Sheet.
7. Sends me the top 10 on Telegram.

Then I can reply to that Telegram message with something like `skills 3` or `resume 3`, and a second workflow scrapes that specific job ad and answers questions about it.

## Why it is built this way

Most of the design came from problems I hit while running it, not from planning up front.

**Two tracks running side by side.** I am aiming at analyst roles now and AI engineering roles later. If I just merged both into one search, the analyst jobs won every time because they matched my resume better, and I would never see the AI ones. So each track gets its own search terms, its own share of the 25 job budget, and reserved slots in the Telegram message.

**AI roles are scored differently.** My resume is analytics heavy, so an AI engineer ad scored against it honestly comes back as "skip" every single time. That is useless. For AI track jobs the model is told I am changing careers on purpose, and asked how reachable the role is with a few months of study instead. The missing skills list becomes a study plan rather than a rejection.

**Two layers of dedupe.** One removes the same job appearing on both boards, matched on company plus title plus city because the two boards use different ids. The other checks the Google Sheet so a job I saw last Tuesday does not come back and cost me another API call.

**Adelaide first.** Adelaide is a small market. If I search all of Australia and sort by newest, I get a wall of Sydney and Melbourne. So every search runs twice, once locked to Adelaide and once nationally, and local roles get a scoring bonus on top.

**It runs at 9pm for a reason.** DeepSeek charges double during peak hours, which are 01:00 to 04:00 and 06:00 to 10:00 UTC on weekdays. 9pm in Adelaide falls outside both, so the whole run is billed at the cheaper rate.

**It tells me when it breaks.** A shared error workflow is wired up, so if any node fails I get a Telegram message with the workflow name, the node, the error and a link to the failed run. The digest also warns me if one of the job boards returned nothing, because a dead API key otherwise just looks like a quiet day.

## The stack

- **n8n** (cloud) for the orchestration
- **Adzuna** and **Jooble** APIs for the job listings
- **DeepSeek** (`deepseek-v4-flash`) for the resume matching
- **Google Sheets** as the database
- **Telegram** for the digest and the follow up questions
- **Firecrawl** to scrape a job ad on demand when I ask about one

## The rest of the system

All four workflows are in this repo, in `workflows/`:

- **`jobai-daily-job-matcher.json`.** The one described above. Runs nightly.
- **`jobai-telegram-reply-bot.json`.** Answers `skills N`, `projects N`, `resume N`, `cover N`, `prep N`, `company N` and `applied N` about any job in the latest digest. It checks the incoming chat id against your own before doing anything, so a stranger who finds the bot's username can't get it to hand back your resume or spend your DeepSeek credit — it just gets silence. `applied N` writes straight back to the sheet instead of calling the LLM. The other six scrape the actual job ad with Firecrawl (the sheet only holds the short snippet the job board gave it) and fall back to that snippet if the scrape fails, and long answers are split across a few Telegram messages rather than getting cut off.
- **`jobai-weekly-skills-gap-report.json`.** Every Monday morning it tallies the `missing_skills` column from the last 30 days, split by track, and asks DeepSeek for three short paragraphs on what to study. It sends the tallies even if the DeepSeek call fails, and sends a different message instead of nothing if there isn't enough data yet.
- **`jobai-error-alerts.json`.** The shared handler the other three point at. One node reads whatever the Error Trigger hands it — the shape is different depending on whether a node failed mid-run or a trigger failed to fire — and sends the workflow name, the failing node, the error and a link to the run.

## Running it yourself

You will need free accounts for Adzuna and Jooble, a DeepSeek API key, a Telegram bot, a Google account, and (for the reply bot) a Firecrawl API key.

1. Import all four files in `workflows/` into n8n.
2. Create credentials in n8n for DeepSeek, Telegram, Google Sheets and Firecrawl, then attach them to the nodes that ask for them. The reply bot and the weekly report both point at the error workflow via `settings.errorWorkflow` — after importing, open each and set it to the imported Error Alerts workflow (n8n doesn't carry that link across an import automatically).
3. Replace the placeholders in every file. Search each workflow for `YOUR_` and you will find all of them: the Adzuna app id and key, the Jooble key, your Telegram chat id, your Google Sheet id, and your resume text.
4. In the daily matcher: paste your resume into **Add Resume**, edit the search terms in **Pick Search Query**, and change the location in **Pick Search Query** and the scoring bonus in **Score & Filter Jobs** from Adelaide to wherever you are.
5. In the reply bot: paste the same resume into its own **Add Resume** node, and set `ALLOWED_CHAT_ID` at the top of **Parse Command** to your Telegram chat id — this is the check that keeps the bot from answering strangers.
6. Set the daily matcher's schedule to a time that suits you. If you care about the DeepSeek discount, avoid 01:00 to 04:00 and 06:00 to 10:00 UTC on weekdays.

The sheet builds its own columns on the first run, so you only need an empty spreadsheet to start. All four workflows read and write the same sheet, so point them at the same Google Sheet id.

## What it costs

Almost nothing, which was the point.

The job board APIs are free at this volume. The real cost is DeepSeek, and it is capped by design at 25 jobs a day no matter how many the searches return. Each job sends the resume plus the ad, so roughly 2,000 to 2,500 tokens in and a few hundred out. At off peak rates that lands somewhere around 50 cents a month. The resume sits at the front of every prompt, so a lot of that input hits the prompt cache and gets billed at a fraction of the normal rate.

Firecrawl only runs when I actually ask about a job, so it is a couple of scrapes a day at most.

## Screenshots

Coming once I grab them. See `docs/screenshots/` for what goes here.

<!-- Uncomment each line as you add the file:
![Telegram digest](docs/screenshots/telegram-digest.png)
![The results sheet](docs/screenshots/results-sheet.png)
![Asking the bot about a job](docs/screenshots/telegram-reply.png)
-->

## Things I would still fix

- The API keys live in the node parameters rather than in n8n credentials. Adzuna needs two query parameters and the built in query auth credential only carries one, so it needs a workaround I have not done yet.
- One resume for both tracks. An AI specific version would give much better feedback on those roles.
- The scoring is keyword matching. It works, but it misses jobs that describe the same role in different words.
- No tracking of what I actually applied to beyond a flag in the sheet.

## License

MIT. Take it and change it.
