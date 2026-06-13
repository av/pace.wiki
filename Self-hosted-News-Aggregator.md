# Self-hosted news aggregator: one dashboard for the feeds you actually check

Most news aggregators solve the wrong problem for me.

They collect feeds. Fine. But then they leave me with the same pile, just moved into a different interface. Hacker News in one tab, GitHub releases in another, RSS in a reader, YouTube subscriptions somewhere else, arXiv in email, Product Hunt when I remember it exists.

pace is a self-hosted news aggregator for that mess. It is a small dashboard that pulls many sources into one view, then lets you filter, deduplicate, score, cluster, summarize, and lay them out before you read anything.

That distinction matters. Aggregation is easy. Attention management is the actual problem.

## What pace aggregates

pace ships with built-in adapters for:

- Hacker News
- Lobsters
- RSS and Atom feeds
- GitHub trending repositories
- GitHub releases
- YouTube channels and playlists
- arXiv papers
- Mastodon hashtags and accounts
- npm packages
- Wikipedia featured and most-read content
- Lemmy communities
- Product Hunt
- podcasts
- Stack Exchange
- DEV.to
- Reddit
- Twitter/X

Some public platforms are getting worse for unauthenticated access. Reddit, for example, may return 403 on public JSON endpoints now. pace keeps the adapter, but for a reliable no-credentials setup I would reach for Lemmy, RSS, Hacker News, Lobsters, GitHub, arXiv, YouTube feeds, and public podcast feeds first.

This is the boring answer, but it is the useful one. A dashboard that works every morning beats a theoretically complete source list.

## Why self-host it

Because your information diet is too personal to outsource completely.

The feeds you care about say a lot about your work, your interests, and whatever rabbit hole currently owns your weekend. A hosted reader can be fine, but I wanted something local and disposable:

- one Docker command
- one YAML config
- one SQLite database
- no account
- no hosted backend
- no client-side JavaScript

The default install starts on port `7453`:

```bash
docker run -d -p 7453:7453 -v pace-data:/app/data ghcr.io/av/pace:latest
```

Open http://localhost:7453 and you get a working dashboard. If you want a theme immediately, use a preset:

```bash
docker run -d -p 7453:7453 -v pace-data:/app/data ghcr.io/av/pace:latest --preset tech-news
```

## The useful part is the pipeline

pace is not just "fetch URL, print title".

Each source can have transforms:

- `latest` - keep the newest N items
- `filter` - keep items with matching keywords
- `exclude` - drop items with matching keywords
- `sort` - sort by score, date, title, or another field
- `dedupe` - remove duplicate URLs, domains, or similar titles
- `keyword-score` - score items by weighted keywords or regexes
- `time-decay` - mix engagement with recency
- `cluster` - group related stories
- `llm-summarize` - summarize items with an LLM
- `llm-filter` - keep items matching a natural-language criterion
- `llm-rank` - rank items by personal interests
- `llm-merge` - merge a batch into one summary item

You can apply transforms per adapter or create pipelines that merge multiple sources first.

That means Hacker News and Lobsters can be deduplicated together. GitHub releases can sit beside release blog RSS feeds. arXiv papers can be ranked by your actual interests instead of by whatever happened to land in a category that day.

## A small example

```yaml
adapters:
  - type: hackernews
    params:
      feed: top
      limit: 40
      min_score: 10
    transforms:
      - type: exclude
        keywords: [hiring, "is hiring", "who is hiring"]
        fields: [title]
      - type: latest
        count: 30

  - name: gh-releases
    type: github
    params:
      mode: releases
      repos:
        - oven-sh/bun
        - denoland/deno
        - rust-lang/rust
      limit: 10

layout:
  direction: row
  children:
    - panel: hackernews
      source: hackernews
      flex: 2
    - panel: releases
      source: gh-releases
      flex: 1
```

This is a dashboard, not an inbox. You define the screen you want to see.

## Who pace is for

pace makes sense if you:

- check the same tech feeds every day
- want a self-hosted RSS reader but also care about non-RSS sources
- follow GitHub releases, Hacker News, arXiv, YouTube, and blogs together
- want filtering and deduplication before reading
- want optional LLM summaries without giving up local ownership
- prefer config files over clicking around a settings UI

It probably does not make sense if you want a polished read-it-later app, mobile push notifications, social sharing, or a hosted syncing service. Those are valid products. pace is not trying to be them.

## Related guides

- [AI RSS reader with LLM summaries](AI-RSS-Reader-With-LLM-Summaries)
- [Docker RSS reader setup](Docker-RSS-Reader-Setup)
- [Personal tech news dashboard](Personal-Tech-News-Dashboard)
