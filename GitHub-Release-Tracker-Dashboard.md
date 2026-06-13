# GitHub release tracker dashboard for repos you actually care about

Release notes are one of the highest-signal feeds developers ignore.

Not because they are useless. Because they are scattered.

Some projects announce releases on GitHub. Some write blog posts. Some only publish npm packages. Some get discussed on Hacker News after the interesting part already happened. If you care about a tool, you usually need more than one source.

pace can act as a GitHub release tracker dashboard and put that signal next to the rest of your technical feed.

## Track releases from specific repos

Use the GitHub adapter in `releases` mode:

```yaml
adapters:
  - name: gh-releases
    type: github
    params:
      mode: releases
      repos:
        - oven-sh/bun
        - denoland/deno
        - golang/go
        - rust-lang/rust
      limit: 10
    refresh_interval: 60
```

Then put it in the layout:

```yaml
layout:
  direction: row
  children:
    - panel: releases
      source: gh-releases
      flex: 1
```

That is the minimal version.

## Use a token when needed

Public GitHub requests work in many cases, but anonymous API access can hit rate limits. For private repos or more reliable release tracking, use a token:

```yaml
params:
  mode: releases
  repos: [owner/repo]
  token: ${GITHUB_TOKEN}
```

Keep the token in your environment, not in the config file you commit.

## Track trending repos too

Release tracking answers "what changed in projects I know".

Trending answers "what is suddenly getting attention".

```yaml
- name: gh-trending
  type: github
  params:
    mode: trending
    language: typescript
    since: weekly
    limit: 15
  refresh_interval: 60
```

For a general tech dashboard, I like keeping releases and trending separate. They have different jobs.

## Add npm when packages matter

If your work depends on JavaScript packages, GitHub releases are not always enough. Add npm:

```yaml
- type: npm
  params:
    packages:
      - hono
      - typescript
      - vite
      - react
    limit: 20
  refresh_interval: 60
```

Now you have repo-level releases and package-level movement in the same dashboard.

## Merge release context with other sources

The more interesting setup is a pipeline:

```yaml
pipelines:
  - name: release-intel
    sources: [gh-releases, gh-trending, npm, rss]
    transforms:
      - type: dedupe
        strategy: domain-normalized
        keep: highest-score
      - type: keyword-score
        keywords:
          - term: "breaking|migration|security|CVE"
            weight: 8
            regex: true
          - term: "performance|latency|memory"
            weight: 5
            regex: true
      - type: latest
        count: 30
```

This catches releases, related blog posts, package movement, and security-heavy updates without making you open four different tools.

## When to use LLM summaries

Release notes are a good place for LLM summaries, but only selectively.

I would use summaries for:

- long release notes
- dependency-heavy upgrade notes
- security releases
- changelogs from projects with noisy formatting

I would not summarize every patch release from every repo. That is token confetti.

Example:

```yaml
transforms:
  - type: keyword-score
    keywords:
      - term: "breaking|migration|security|CVE"
        weight: 10
        regex: true
  - type: llm-summarize
    fetch_content: true
  - type: latest
    count: 15
```

Use the model where it saves reading time.

## A practical release dashboard

For most developers, I would start with four panels:

- releases from tools you depend on
- trending repos in your language
- security or migration-heavy blog posts
- Hacker News or Lobsters for discussion

That gives you enough signal without turning the dashboard into a second job.

## Related guides

- [Personal tech news dashboard](Personal-Tech-News-Dashboard)
- [Self-hosted news aggregator](Self-hosted-News-Aggregator)
- [Docker RSS reader setup](Docker-RSS-Reader-Setup)
