# AI RSS reader with LLM summaries, without the AI circus

"AI RSS reader" can mean two very different things.

The bad version is a normal feed reader with a chat bubble stapled to it. It asks a model to summarize everything, burns tokens, and still gives you a pile of tabs to open.

The useful version is more boring: let the model help decide what deserves attention, then explain why. That is what pace is built for.

pace is a self-hosted RSS reader and news dashboard with optional LLM transforms. It works normally without a model. If you configure one, it can summarize, filter, rank, or merge items based on your interests.

## What the LLM does

pace has four LLM-focused transforms:

- `llm-summarize` - adds a short summary to each item
- `llm-filter` - keeps only items matching a natural-language criterion
- `llm-rank` - scores items by relevance to your interests
- `llm-merge` - turns a batch of related items into one synthesized item

This is not a chatbot interface. The model sits inside the ingest pipeline.

That is the right place for it. By the time you open the dashboard, the noise should already be lower.

## It is optional by design

pace does not require an LLM provider. The dashboard still works with normal transforms:

- keyword filters
- excludes
- deduplication
- time decay
- sorting
- clustering
- latest-N trimming

This matters because a feed reader should not break because an API key expired or a local model server is down. LLMs are useful, but they should degrade gracefully.

The boring transforms also do a lot of work. For example, excluding hiring posts from Hacker News does not need a model:

```yaml
transforms:
  - type: exclude
    keywords: [hiring, "is hiring", "who is hiring"]
    fields: [title]
```

Use the model where language understanding actually helps.

## Basic LLM config

pace connects through `pi-ai`, so it can use OpenAI, Anthropic, Google, Groq, Mistral, or an OpenAI-compatible endpoint.

```yaml
llm:
  provider: openai
  model: gpt-4o-mini
  api_key: ${OPENAI_API_KEY}
  interests:
    - systems programming
    - self-hosting
    - security
    - local LLMs
```

For a local model, point it at your OpenAI-compatible server:

```yaml
llm:
  provider: openai
  model: llama3
  base_url: http://localhost:11434/v1
  interests:
    - distributed systems
    - compilers
    - open source infrastructure
```

The exact model is less important than using it on the right problem. A small local model can be fine for rough filtering. Long-form summarization from full fetched content may need a stronger one.

## Ranking by your interests

This is the most useful path.

Instead of asking the LLM to summarize every item, rank items first:

```yaml
pipelines:
  - name: ai-research
    sources: [hackernews, arxiv, rss]
    transforms:
      - type: dedupe
        strategy: url
      - type: llm-rank
        interests:
          - local LLM inference
          - evaluation benchmarks
          - agent tooling
          - open-weight models
      - type: latest
        count: 25
```

The result is a feed that roughly matches how you think, not just what got the most upvotes.

This is also where pace differs from a traditional RSS reader. The goal is not to archive every unread item. The goal is to build a morning screen that is worth looking at.

## Summaries should earn their tokens

Summaries are tempting. They can also become expensive slop.

I would use `llm-summarize` for sources where the title is not enough:

- arXiv papers
- long blog posts
- podcast episodes
- release notes
- dense technical articles

I would not summarize everything from Hacker News just because the knob exists. Most HN titles are already short. Ranking and filtering usually give more value there.

Example:

```yaml
adapters:
  - type: arxiv
    params:
      categories: [cs.AI, cs.SE]
      limit: 20
    transforms:
      - type: llm-rank
        interests: [agent systems, software engineering, local models]
      - type: llm-summarize
        fetch_content: true
      - type: latest
        count: 10
```

## Privacy and failure modes

Self-hosting does not automatically mean private if you send every article to a hosted model API.

The practical options are:

- use only non-LLM transforms
- use a local OpenAI-compatible model server
- use hosted LLMs only for sources you are comfortable sending out
- summarize only selected panels

pace is intentionally explicit here. The YAML says what is being processed and where the model sits in the pipeline.

No mystery personalization layer. No feed algorithm you cannot inspect. No "trust us" ranking.

## Related guides

- [Self-hosted news aggregator](Self-hosted-News-Aggregator)
- [Personal tech news dashboard](Personal-Tech-News-Dashboard)
- [Docker RSS reader setup](Docker-RSS-Reader-Setup)
