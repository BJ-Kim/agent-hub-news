# Agent Hub news

The news list shown in the status bar of Agent Hub: new engine versions, new models, official announcements, and AI stories from Hacker News and GeekNews.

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
      "at": 1797399000,
      "title": { "en": "…", "ko": "…" },
      "also": [{ "source": "geeknews", "url": "https://news.hada.io/topic?id=1" }]
    }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `kind` | `engine` (new version of a coding agent), `model` (new model), `official` (announcement), `story` (Hacker News, GeekNews) |
| `source` | `github` `openrouter` `openai` `anthropic` `google` `hn` `geeknews` |
| `at` | When it appeared (Unix seconds) |
| `engine`, `release` | Only for `engine`: `claude` `codex` `pi` `agy`, and the version |
| `also` | Other places that cover the same story |

Do not edit `news.json` by hand: the next update overwrites it.
