# nightly-sync config

Fill in the values below before the first run. The skill reads this file at the start of every run and never hardcodes ids or names.

## Repo

| Key | Value | Notes |
|---|---|---|
| `KNOWLEDGE_REPO_PATH` | `<absolute path to your knowledge repo>` | Local checkout the skill writes into |
| `GIT_REMOTE` | `origin` | Remote to push to |
| `GIT_BRANCH` | `main` | Branch to pull and push |

## Docs sources

One row per page or database. `Kind` decides how change is detected, so set it correctly.

| Name | Tool | Kind (`page` or `database`) | Id | Raw destination | Tags |
|---|---|---|---|---|---|
| `<Meeting Notes>` | notion | database | `<32 char id>` | `raw/notion/meetings/` | `meeting-notes, product` |
| `<Roadmap>` | notion | page | `<32 char id>` | `raw/notion/strategy/` | `roadmap, product` |
| | | | | | |

## Chat sources

Coverage comes from discovery: every conversation the user is a member of that had messages in the sync window. These lists only shape it. Leave a list empty if it does not apply.

### Known channels (`CHAT_KNOWN_CHANNELS`)

Context for attribution and the fallback read when discovery fails.

| Name | Tool | Channel id | Why |
|---|---|---|---|
| `<engineering>` | slack | `<C0123456789>` | `<team coordination>` |

### Bot feeds (`CHAT_BOT_FEEDS`)

Excluded from discovery and read by id every run. Extract only what the notes say.

| Name | Tool | Channel id | Extract |
|---|---|---|---|
| `<deployments>` | slack | `<C0123456789>` | `<new deploys and build numbers>` |

### Ignore (`CHAT_IGNORE`)

Never read. Use it for channels that would loop the repo's own output back in, such as a channel where your agents post briefs built from this repo: `<agent-briefs C0123456789>`

### Sensitive (`CHAT_SENSITIVE`)

Excluded in the discovery query so their text never enters a run: `<management>, <finance>, <hiring>`

### DM capture rules

Applied to every DM, group DM, and unclassified private or shared channel: work decisions, action items, commitments, blockers and links only. Never capture compensation, hiring, performance, personal, medical, legal or credentials, or anything marked confidential.

## People registry

| Key | Value | Notes |
|---|---|---|
| `PEOPLE_REGISTRY_PATH` | `people/_registry.md` | Used to resolve names found in meetings and chat. Blank to disable |

## Wiki layout

| Key | Value | Notes |
|---|---|---|
| `WIKI_DOMAIN_FOLDERS` | `wiki/product, wiki/engineering, wiki/business` | Folders pages may live in. Used to verify paths before edits |
| `LESSONS_DIR` | `lessons` | Blank if you do not keep lessons |
| `DECISION_LEDGER_PATH` | `decisions/OPEN-QUESTIONS.md` | Blank if you do not keep one |
| `LINKING_CONTRACT` | `no` | Set `yes` if the repo is a linked wiki (Obsidian or similar) requiring tags and wikilinks |
| `MIN_TAGS` | `3` | Only used when `LINKING_CONTRACT` is `yes` |

## Style

| Key | Value | Notes |
|---|---|---|
| `STYLE_RULES` | | Optional punctuation or tone rules for text the skill writes. Example: `no em dashes, no semicolons` |

## Schedule

| Key | Value | Notes |
|---|---|---|
| `RUN_TIME_LOCAL` | `19:00` | Run after `claude-daily-sync` so they never write the same files at once |

## Governance files

Paths relative to the knowledge repo root. See [docs/governance.md](../../docs/governance.md).

| Key | Value | Notes |
|---|---|---|
| `CONSTITUTION_PATH` | `CONSTITUTION.md` | How the agent operates in this repo, plus current priorities |
| `WIKI_SCHEMA_PATH` | `WIKI-SCHEMA.md` | Conventions, page types, operations |
| `CONNECTIVITY_PATH` | `CONNECTIVITY.md` | Tag and WikiLink contract. Applies to every file the skill creates or edits |
| `SYNC_STATE_PATH` | `SYNC-STATE.md` | Pipeline sync state per source |
