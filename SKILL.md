---
name: minidb
description: Lightweight Python database (minidb) with exact and semantic caching for LLM calls. Use when a Python project needs a small local data store, or when repeated or similar LLM prompts should be served from a cache instead of calling the model again.
---

# MiniDB

<!-- DRAFT: every TODO must be filled in from the real source before upload. -->

## When to use

| Need | Module |
| --- | --- |
| Store and query data locally without a database server | `minidb.py` |
| Reuse the answer for an identical LLM request | `llm_cache.py` |
| Reuse the answer for a differently worded but similar prompt | `semantic_cache.py` |

Do not use this skill when the project needs TODO (for example: many
concurrent writers, data larger than memory, or a networked database).

## Setup

1. Create a folder named `minidb_skill/` in the user's project.
2. Save `minidb.py`, `semantic_cache.py`, `llm_cache.py` and
   `requirements-demos.txt` from this skill into that folder, unchanged and
   side by side. Do not overwrite existing files without asking the user.
3. Install dependencies (TODO: confirm which modules need them):

```bash
python -m pip install -r minidb_skill/requirements-demos.txt
```

- Python version: TODO
- Environment variables: TODO (name each one; never write key values into files)
- Network access: TODO (which module calls which service)
- Files written: TODO (paths and formats)

## minidb.py

```python
# TODO: import, open/create, insert, read, update, delete, close
```

Command line: TODO (or remove this line if there is no CLI)

## llm_cache.py

```python
# TODO: create the cache, look up a prompt, call the model on a miss, store it
```

- Cache key: TODO (prompt only, or prompt + model + parameters)
- Expiry and invalidation: TODO

## semantic_cache.py

```python
# TODO: create the cache, store a prompt/answer pair, query with a paraphrase,
# show the matched prompt
```

- Similarity method and default threshold: TODO
- Always check the matched prompt before trusting a hit. A similar prompt can
  still ask for a different answer (dates, numbers, negations).

## Rules for the agent

- Tell the user before installing packages or sending prompts to an outside service.
- Do not cache prompts or answers that contain passwords, API keys or personal data.
- If an import fails, check that the three `.py` files are in the same folder.