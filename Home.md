# pace wiki

pace is a self-hosted news aggregator and personal content dashboard.

It pulls Hacker News, RSS/Atom feeds, GitHub, Lobsters, YouTube, arXiv, Mastodon, npm, Product Hunt, podcasts, Wikipedia, Lemmy, Stack Exchange, DEV.to, and more into one dashboard you control with YAML. It can also filter, deduplicate, score, cluster, summarize, and rank items before they hit the page.

No account. One Docker container. SQLite for storage. No client-side JavaScript.

## Start here

- [Self-hosted news aggregator](Self-hosted-News-Aggregator) - what pace is, what problem it solves, and when it makes sense
- [AI RSS reader with LLM summaries](AI-RSS-Reader-With-LLM-Summaries) - how optional LLM ranking and summaries work without turning the whole app into "AI magic"
- [Personal tech news dashboard](Personal-Tech-News-Dashboard) - a practical setup for Hacker News, GitHub releases, RSS, arXiv, YouTube, and product launches
- [Docker RSS reader setup](Docker-RSS-Reader-Setup) - run pace with Docker, pick a preset, mount your own config, and validate it
- [FreshRSS and Miniflux alternative](FreshRSS-Miniflux-Alternative) - when a dashboard is a better fit than a traditional RSS inbox
- [GitHub release tracker dashboard](GitHub-Release-Tracker-Dashboard) - track releases, trending repos, and related sources in one view

## Quick install

```bash
docker run -d -p 7453:7453 -v pace-data:/app/data ghcr.io/av/pace:latest
```

Open http://localhost:7453.

Use a preset if you want a useful dashboard immediately:

```bash
docker run -d -p 7453:7453 -v pace-data:/app/data ghcr.io/av/pace:latest --preset tech-news
```

## Good search terms for this project

These are the phrases pace should show up for, because they match the product instead of forcing it into the wrong category:

- self-hosted news aggregator
- self-hosted RSS reader
- personal news dashboard
- AI RSS reader
- RSS reader with LLM summaries
- Hacker News dashboard
- GitHub release tracker
- Docker RSS reader
- open source feed dashboard
- FreshRSS alternative
- Miniflux alternative

The important caveat: pace is not trying to be a mail-style RSS inbox. It is closer to a programmable dashboard for your information diet.
