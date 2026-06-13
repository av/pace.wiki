# FreshRSS and Miniflux alternative: when you want a dashboard, not an inbox

FreshRSS and Miniflux are good tools.

If you want a traditional RSS reader, use a traditional RSS reader. There is no need to pretend every project replaces every other project.

pace is different. It is a FreshRSS or Miniflux alternative only if your real problem is not "manage unread RSS items". If your real problem is "I check too many sources every morning and want one programmable dashboard", then pace is in the right category.

## RSS inbox vs feed dashboard

A classic RSS reader thinks in feeds and unread items.

pace thinks in sources, transforms, pipelines, and panels.

That sounds more technical because it is. The trade is intentional:

- FreshRSS and Miniflux are better if you want subscriptions, unread counts, folders, and reading flow.
- pace is better if you want Hacker News, GitHub releases, RSS, arXiv, YouTube, podcasts, Product Hunt, and other sources arranged on one screen.
- FreshRSS and Miniflux are readers.
- pace is a dashboard.

Both are useful. They just optimize for different mornings.

## Where pace is stronger

pace gives you a few things that are awkward in a normal RSS inbox.

### Cross-source dashboards

You can put Hacker News, GitHub releases, engineering blogs, arXiv papers, and YouTube channels together without forcing everything to look like an article subscription.

### Transform pipelines

You can filter, exclude, deduplicate, score, sort, cluster, summarize, and rank items before display.

That means the dashboard can remove duplicate stories across Hacker News and Lobsters, hide hiring posts, score engineering blogs by topic, or rank papers by your interests.

### YAML layout

The layout is a recursive flexbox tree:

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
```

This is not a folder list. It is a screen you design.

### Optional LLM ranking

pace can use an LLM to rank, filter, summarize, or merge items. It can also work without one.

The useful part is not "AI summaries everywhere". The useful part is saying:

```yaml
interests:
  - local LLM inference
  - self-hosting
  - software engineering tools
```

Then letting a panel sort by that lens.

## Where pace is weaker

Use FreshRSS, Miniflux, NewsBlur, Feedbin, or another dedicated reader if you want:

- a polished feed subscription workflow
- unread counts as the main model
- full article reading mode
- mobile apps
- hosted sync
- sharing and read-it-later features
- non-technical configuration

pace is intentionally config-heavy. It is built for people who are comfortable editing YAML to get exactly the dashboard they want.

## Can you use both?

Yes.

One reasonable setup:

- FreshRSS or Miniflux for long-term subscriptions and reading
- pace for the morning dashboard and high-signal panels

RSS is a protocol, not a religion. Use the tool shape that matches the job.

## When pace is the better choice

Choose pace if these searches describe what you are trying to build:

- self-hosted news aggregator
- personal news dashboard
- RSS reader with Hacker News and GitHub
- AI RSS reader with local LLM summaries
- GitHub release tracker dashboard
- Docker RSS reader
- open source feed dashboard

That is the actual lane.

## Related guides

- [Self-hosted news aggregator](Self-hosted-News-Aggregator)
- [AI RSS reader with LLM summaries](AI-RSS-Reader-With-LLM-Summaries)
- [Docker RSS reader setup](Docker-RSS-Reader-Setup)
