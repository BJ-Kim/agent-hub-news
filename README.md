# Agent Hub news

The news list shown in the status bar of Agent Hub: new engine versions, new models, new model evaluations from [Artificial Analysis](https://artificialanalysis.ai/), official announcements, and AI stories from Hacker News and GeekNews. It also lists GitHub repositories that are gaining stars fast.

- The current list: https://github.com/BJ-Kim/agent-hub-news/releases/download/live/news.json
- It is updated automatically, usually within a few minutes of something new appearing.
- It contains headlines, one-line summaries written by a language model, and links to the originals. Summaries can be wrong; the linked page is the source.

## Format

```json
{
  "version": 1,
  "updatedAt": 1797400000,
  "items": [
    {
      "id": "hn:50912948",
      "kind": "story",
      "source": "hn",
      "url": "https://example.com/post",
      "page": "https://news.ycombinator.com/item?id=50912948",
      "at": 1797399000,
      "title": { "en": "…", "ko": "…" },
      "also": [{ "source": "geeknews", "url": "https://news.hada.io/topic?id=1" }],
      "hot": true
    }
  ],
  "trending": {
    "rising": [{ "repo": "owner/name", "url": "https://github.com/owner/name", "description": "…", "language": "Rust", "stars": 1200, "created": 1797000000, "gain": 800, "hours": 24 }],
    "weekly": [{ "repo": "owner/name", "url": "https://github.com/owner/name", "description": "…", "stars": 5000, "created": 1797300000 }]
  }
}
```

| Field | Meaning |
| --- | --- |
| `kind` | `engine` (new version of a coding agent), `model` (new model), `eval` (a model newly scored by Artificial Analysis), `official` (announcement), `story` (Hacker News, GeekNews) |
| `source` | `github` `openrouter` `openai` `anthropic` `google` `hn` `geeknews` `aa` (Artificial Analysis) |
| `at` | When it appeared (Unix seconds) |
| `engine`, `release` | Only for `engine`: `claude` `codex` `pi` `agy`, and the version |
| `page` | Only for Hacker News: the discussion (`url` is the article) |
| `also` | Other places that cover the same story |
| `hot` | Many people are reading it: high points or many comments on Hacker News, or covered in three or more places |
| `trending.rising` | Repositories created in the last 30 days with the most new stars in the last `hours` hours (`gain`) |
| `trending.weekly` | Repositories created in the last 7 days with the most stars |

Model evaluations come from the free [Artificial Analysis](https://artificialanalysis.ai/) Data API: only the model name and its Intelligence Index, with a link to the model's page there. GitHub trends are counted with the GitHub search API, so they can differ from github.com/trending.

Do not edit `news.json` by hand: the next update overwrites it.
