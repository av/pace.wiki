# Docker RSS reader setup: run pace in one container

pace is a Docker-friendly RSS reader and news dashboard.

That sentence sounds boring. Good. Feed tools should be boring to run.

The whole app runs in one container, stores data in SQLite, and serves server-rendered HTML on port `7453`. No database service. No browser-side app bundle. No account.

## Run the default dashboard

```bash
docker run -d -p 7453:7453 -v pace-data:/app/data ghcr.io/av/pace:latest
```

Open:

```text
http://localhost:7453
```

The default config includes Hacker News, Lobsters, GitHub trending/releases, engineering blogs, and DEV.to.

## Run with a preset

Presets are bundled configs for common setups:

- `tech-news`
- `ml-ai`
- `daily-brief`
- `product-launches`
- `release-tracker`
- `academic-papers`
- `video-podcast`
- `example`

Use one with `--preset`:

```bash
docker run -d -p 7453:7453 -v pace-data:/app/data ghcr.io/av/pace:latest --preset tech-news
```

This is the fastest path to a useful dashboard.

## Use your own config

Download the example config:

```bash
curl -O https://raw.githubusercontent.com/av/pace/main/config.example.yaml
mv config.example.yaml config.yaml
```

Edit `config.yaml`, then mount it read-only:

```bash
docker run -d -p 7453:7453 \
  -v pace-data:/app/data \
  -v ./config.yaml:/app/config.yaml:ro \
  ghcr.io/av/pace:latest
```

The volume `pace-data` keeps the SQLite database across restarts.

## Validate config before restarting

Most bad dashboard setups are YAML mistakes, typos in adapter names, or wrong parameter shapes.

Use the config checker:

```bash
docker run --rm \
  -v "$PWD/config.yaml:/app/config.yaml:ro" \
  ghcr.io/av/pace:latest \
  pace config check /app/config.yaml
```

If something is wrong, pace prints a `config:` error instead of starting a broken server.

## Minimal RSS-only config

If you only want RSS and Atom feeds:

```yaml
adapters:
  - type: rss
    params:
      urls:
        - https://simonwillison.net/atom/everything/
        - https://jvns.ca/atom.xml
        - https://martinfowler.com/feed.atom
      limit: 50
    refresh_interval: 30
    transforms:
      - type: dedupe
        strategy: url
      - type: latest
        count: 40

layout:
  direction: column
  children:
    - panel: reading
      source: rss
      limit: 40
```

That is a self-hosted RSS reader in the smallest useful shape.

## Add Hacker News and GitHub

The more interesting version is RSS plus the other places you already check:

```yaml
adapters:
  - type: hackernews
    params:
      feed: top
      limit: 30
      min_score: 10

  - type: rss
    params:
      urls:
        - https://simonwillison.net/atom/everything/
        - https://jvns.ca/atom.xml
      limit: 30

  - name: gh-releases
    type: github
    params:
      mode: releases
      repos: [oven-sh/bun, denoland/deno, rust-lang/rust]
      limit: 10

layout:
  direction: row
  children:
    - panel: hackernews
      source: hackernews
      flex: 2
    - panel: blogs
      source: rss
      flex: 2
    - panel: releases
      source: gh-releases
      flex: 1
```

Now it is no longer just a feed reader. It is a personal operations panel for technical attention.

## Refresh immediately

Adapters refresh on their configured interval. If you want to pull a panel immediately:

```bash
curl -X POST http://localhost:7453/refresh/hackernews
```

Replace `hackernews` with the panel id.

## Common setup mistakes

- No `config.yaml`: either use a preset or mount a config file.
- Wrong adapter name: run `pace adapters list`.
- Wrong transform name: run `pace transforms list`.
- Panels show but content is empty: wait for refresh or POST to `/refresh/<panel-id>`.
- LLM transforms do nothing: add a valid `llm` block or use non-LLM transforms.
- GitHub rate limits: add `GITHUB_TOKEN` for release tracking.

## Related guides

- [Self-hosted news aggregator](Self-hosted-News-Aggregator)
- [Personal tech news dashboard](Personal-Tech-News-Dashboard)
- [AI RSS reader with LLM summaries](AI-RSS-Reader-With-LLM-Summaries)
