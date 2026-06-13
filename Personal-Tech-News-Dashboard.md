# Personal tech news dashboard for Hacker News, GitHub, RSS, arXiv, and YouTube

My actual problem was never "I need another RSS reader".

It was this:

- Hacker News for the daily pulse
- GitHub releases for tools I use
- RSS feeds for people who still write properly
- arXiv for research
- YouTube channels for longer demos
- Product Hunt and Show HN for launches
- podcasts when I want background context

That is too many tabs. It is also too much context switching for something that should take a few minutes in the morning.

pace turns that into one personal tech news dashboard.

## Use the preset first

Start with the `tech-news` preset:

```bash
docker run -d -p 7453:7453 -v pace-data:/app/data ghcr.io/av/pace:latest --preset tech-news
```

This gives you a useful dashboard before you write any YAML. Then customize it.

There is also `ml-ai` if your daily reading is more research-heavy:

```bash
docker run -d -p 7453:7453 -v pace-data:/app/data ghcr.io/av/pace:latest --preset ml-ai
```

Presets are not sacred. They are starting points.

## A sane dashboard structure

For a tech news dashboard, I would split the screen by job:

- main feed: Hacker News, Lobsters, and selected engineering blogs
- releases: GitHub releases from repos you actually depend on
- research: arXiv categories or RSS feeds from labs
- launches: Product Hunt, Show HN, GitHub trending, npm
- media: YouTube channels and podcasts

pace layouts are recursive flexbox trees in YAML. Rows, columns, panels. Nothing magical.

```yaml
layout:
  direction: row
  children:
    - panel: main
      source: tech-feed
      flex: 2

    - direction: column
      flex: 1
      children:
        - panel: releases
          source: gh-releases
        - panel: papers
          source: arxiv

    - direction: column
      flex: 1
      children:
        - panel: launches
          source: producthunt
        - panel: videos
          source: youtube
```

On mobile, pace collapses the layout to a single column.

## Hacker News is useful after filtering

Hacker News is still one of the best public signals for technical work. It is also noisy.

I usually filter obvious recurring noise before it reaches the page:

```yaml
- type: hackernews
  params:
    feed: top
    limit: 50
    min_score: 10
  transforms:
    - type: exclude
      keywords: [hiring, "is hiring", "who is hiring"]
      fields: [title]
    - type: latest
      count: 30
```

This is the kind of simple transform that pays for itself immediately.

## GitHub releases belong next to news

Release tracking is usually treated as a separate product. For developers, it belongs on the same dashboard as the rest of the signal.

```yaml
- name: gh-releases
  type: github
  params:
    mode: releases
    repos:
      - oven-sh/bun
      - denoland/deno
      - rust-lang/rust
      - golang/go
    limit: 10
  refresh_interval: 60
```

If you hit GitHub API rate limits or private repos, add a token:

```yaml
token: ${GITHUB_TOKEN}
```

Do not track 200 repos. That recreates the problem. Track the ones where a release changes what you do next.

## RSS is still the backbone

RSS is boring in the best possible way.

```yaml
- type: rss
  params:
    urls:
      - https://simonwillison.net/atom/everything/
      - https://blog.pragmaticengineer.com/rss/
      - https://martinfowler.com/feed.atom
      - https://jvns.ca/atom.xml
    limit: 50
  refresh_interval: 30
```

RSS gives you direct writing without the feed games. pace treats RSS and Atom as first-class sources, then lets you rank or dedupe them together with everything else.

## arXiv needs ranking, not just categories

arXiv categories are broad. If you follow AI or software engineering papers, you need a second layer.

```yaml
- type: arxiv
  params:
    categories: [cs.AI, cs.SE]
    limit: 25
  transforms:
    - type: llm-rank
      interests:
        - agent evaluation
        - local LLM inference
        - software engineering tools
    - type: latest
      count: 10
```

This is where LLM ranking is actually useful. Not because it is magic, but because "relevant to my current work" is a fuzzy criterion.

## Related guides

- [GitHub release tracker dashboard](GitHub-Release-Tracker-Dashboard)
- [AI RSS reader with LLM summaries](AI-RSS-Reader-With-LLM-Summaries)
- [Docker RSS reader setup](Docker-RSS-Reader-Setup)
