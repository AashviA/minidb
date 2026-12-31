---
name: minidb
description: In-memory Python key-value store with TTL and JSON persistence, plus exact and semantic caching of Groq LLM responses. Use when a Python project needs a small local key-value or list store without a database server, or when repeated or similar prompts should be answered from a cache.
summary: Python key-value store with TTL, JSON save/load, and exact and semantic LLM response caching.
version: 1.0.1
tags: [python, key-value-store, caching, llm, semantic-cache, groq]
---

# MiniDB

## When to use

| Need | Use | Dependencies |
| --- | --- | --- |
| Local string/list storage with TTL | `minidb.py` | standard library only |
| Reuse the answer to an identical prompt | `llm_cache.py` | `requests`, `python-dotenv` |
| Reuse the answer to a similar prompt | `semantic_cache.py` | all of `requirements-demos.txt` |

Do not use it for relational queries, several processes writing one file,
data larger than memory, or durability between explicit saves.

## Setup

Requires Python 3.9 or later.

1. Create `minidb_skill/` in the user's project.
2. Save `minidb.py`, `llm_cache.py`, `semantic_cache.py` and
   `requirements-demos.txt` from this skill into it, unchanged and side by side.
   Ask before overwriting anything.
3. Only for the two caches, ask the user, then install:

```bash
python -m pip install -r minidb_skill/requirements-demos.txt
```

4. Only for calls to Groq, the user puts their own key in the project's `.env`
   (and keeps `.env` out of version control):

```
GROQ_API_KEY=your_key_here
GROQ_MODEL=openai/gpt-oss-20b
```

`GROQ_MODEL` is optional. Never print, log or hardcode the key.

The examples below are scripts to save and run from the project root.

## What it accesses

- **Network:** `llm_cache.call_llm` sends the prompt and the API key to
  `https://api.groq.com/openai/v1/chat/completions`. On first use,
  `semantic_cache` downloads `sentence-transformers/all-MiniLM-L6-v2`
  (about 90 MB) from Hugging Face; embeddings are then computed locally.
- **Environment:** reads `GROQ_API_KEY` and `GROQ_MODEL`; importing
  `llm_cache` loads a `.env` file.
- **Files:** `Database.save(path)` replaces whatever file is at `path`.
  Saved JSON holds keys, values and cached prompts in plain text.

## minidb.py

```python
import sys
sys.path.insert(0, "minidb_skill")
from minidb import Database, KeyTypeError

db = Database()
db.set("user:1", "Asha")
db.setex("session:1", 60, "token-placeholder")   # expires in 60 seconds
print(db.get("user:1"))          # Asha
print(db.exists("session:1"))    # True

db.lpush("jobs", "first")
db.lpush("jobs", "second")
print(db.lpop("jobs"))           # second

print(db.keys(), db.size())
db.delete("user:1")
print(db.save("minidb_data.json"))

fresh = Database()
print(fresh.restore("minidb_data.json"))   # replace; load() merges instead
```

- `get` returns `None` for a missing or expired key.
- `save`, `load` and `restore` return a message and do not raise on file errors.
  Check whether it starts with `ERROR:`.
- `lpush` and `lpop` raise `KeyTypeError` on a string key.
- TTLs pause while the data is only on disk: a key saved with 10 seconds left
  still has 10 seconds when loaded later.

Interactive shell: `python minidb_skill/minidb.py` (type `HELP`). Non-interactive:

```bash
printf 'SET greeting hello world\nGET greeting\nEXIT\n' | python minidb_skill/minidb.py
```

## llm_cache.py (Groq only)

`cached_llm_call(db, prompt, ttl_seconds=300)` returns `(response, was_hit)`.

```python
import sys
sys.path.insert(0, "minidb_skill")
from minidb import Database
from llm_cache import cached_llm_call

db = Database()
db.load("llm_cache.json")        # returns an ERROR message on the first run
answer, hit = cached_llm_call(db, "What is the capital of France?", ttl_seconds=3600)
print(hit, answer)
db.save("llm_cache.json")
```

- The key is a SHA-256 of the model name and prompt, so changing `GROQ_MODEL`
  causes a miss. Other request settings are not part of the key.
- Responses are capped at 600 completion tokens. Failures raise
  `RuntimeError`; network errors raise `requests` exceptions.

## semantic_cache.py

`SemanticCache(db, threshold=0.85, ttl=86400)`:

- `ask(prompt)` returns `(response, status)` and calls Groq on a miss.
- `lookup(prompt)` returns `(response, status)` or `None`.
- `store(prompt, response)` saves a pair from any source.

```python
import sys
sys.path.insert(0, "minidb_skill")
from minidb import Database
from semantic_cache import SemanticCache

db = Database()
db.load("semantic_cache.json")
cache = SemanticCache(db, threshold=0.85)

for prompt in ["What is the capital of France?", "What's France's capital?"]:
    response, status = cache.ask(prompt)
    print(status, response)      # a semantic hit names the matched prompt

db.save("semantic_cache.json")
```

To use a model other than Groq, call `lookup`, and on `None` call your model
and pass the result to `store`.

- Read the matched prompt in `status` before trusting a semantic hit. Similar
  wording can need a different answer (names, numbers, dates, negation).
- A higher threshold means fewer wrong hits and more misses.
- Entries are tagged with `GROQ_MODEL` (or its default), and only matching
  entries are returned. The tag does not detect other providers: use one cache
  file per model for answers you `store` yourself.

## Rules for the agent

- Tell the user before sending their prompts to Groq.
- Do not cache passwords, API keys or personal data.
- Pass `save` only a path meant for cache data, never a source or config file.
