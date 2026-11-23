PROMTP 1
```markdown
TASK: Replace my brittle keyword-based question routing with a measured hybrid router. The code in this repo may differ a lot from what I remember, so assume nothing about layout, file names, frameworks, schema or which earlier suggestions were applied.

GOAL
- Route each incoming chat question to the right data path before retrieval (for example: SQL only, vector search only, SQL then vector search, vector search then SQL, LLM aggregation/summary). Use the route labels found in my QnA file, not ones you invent.
- Hybrid design:
  - Layer 1: only the existing rules that prove high-precision on my QnA cases. They short-circuit.
  - Layer 2: a small sklearn model (TF-IDF or embedding + logistic regression), trained on my QnA file and saved with joblib.
  - Layer 3: below a confidence threshold, or on any error, fall back to the current default behavior.
- No paid APIs, no hosted decision models, no PyTorch, no LangChain/LlamaIndex, and no LLM in the routing path.

RULES
- Work in phases. Stop after each phase, report, and wait for my go-ahead.
- Read the code to verify the current state. Never assume something was already applied.
- Show edits to existing files as git diffs. Show brand-new files as plain code blocks.
- The LLM must never write SQL, count, rank or decide. All numbers, rows, tables and chart data come from existing deterministic DB functions.
- Do not invent fields, columns, labels or patterns. If something needed does not exist, stop and tell me.
- If a download or install fails (corporate SSL inspection is possible), report the error. Do not work around it by disabling certificate verification.
- Only load pickle files that this project trained itself.

PHASE 0A - PATTERN INVENTORY (read-only, FIRST OUTPUT, nothing else yet)
- Find every place the current code decides a route or intent from the question text: keyword lists, stopword lists, regexes, phrase lists, if/elif chains, dicts, config files, prompts.
- Treat multi-word patterns as phrases, because they are how intent is identified. Do not split phrases into single words.
- Output ONE table with a row per pattern, with these columns:
  - pattern (exact text or regex, verbatim)
  - kind (keyword, phrase, stopword, regex, other)
  - role (trigger, exclusion/negation, stopword/ignored, modifier)
  - route or intent it selects (SQL, vector search, LLM aggregation, other)
  - precedence (order evaluated, or rule number, and whether it short-circuits)
  - file and line
- After the table, list:
  - the full evaluation order as a numbered sequence
  - the stopwords and the exact point where they are stripped
  - patterns that overlap or conflict (the same question matching rules for different routes) and which one wins
  - patterns that can never fire (shadowed by an earlier rule)
  - questions with no match and where they land by default
  - any pattern whose behavior depends on the first words of the question (for example "what ..." vs "show me ...")
- STOP after this output and wait for me.

PHASE 0B - DISCOVERY (read-only)
- Map the repo: entry point, chat handler, DB layer, embedder, LLM call, config, dependency file, package manager.
- Find my QnA test file (markdown with a table). Identify the routing column from the headers. List its distinct values with counts, and list rows with no route.
- Report which embedder and vector dimension are live, how metadata is stored (columns vs JSONB), and where filterable fields live.
- Find where an account identifier lives (own column, JSONB, labels, or description text only), or report that it does not exist.
- Report which deterministic DB functions exist (counts, filters, top-N, group-by).
- Write nothing in this phase.

PHASE 1 - DATASET
- Parse the QnA table into JSONL: question, expected_answer, route.
- Report class balance. Do not guess missing labels. Give me the unlabeled rows to label myself.

PHASE 2 - BASELINE AND BENCHMARK
- Run the EXISTING keyword router on every labeled question. Report accuracy, a per-class confusion matrix, and the list of misrouted questions, each with the pattern that caused it.
- Report precision per existing rule, so I can see which rules are safe to keep as Layer 1.
- Compare against TF-IDF (word n-grams of 1 to 3, so leading phrases like "what ..." vs "show me ..." are learned automatically) + logistic regression, and against embedding + logistic regression (reuse the existing embedder).
- Use stratified cross-validation (leave-one-out for classes with fewer than 5 examples). Hold out about 20% for a final check and do not tune on it.
- Report accuracy, confusion matrices and calibration (stated confidence vs actual accuracy) for each candidate.
- Recommend a confidence threshold from the calibration results, and a final Layer 1 rule set (only rules above a precision I approve).

PHASE 3 - TRAIN AND SAVE
- Add a standalone, re-runnable training script that fits the winning pipeline on all labeled rows. A sketch for the TF-IDF case:

    pipe = make_pipeline(
        TfidfVectorizer(ngram_range=(1, 3)),
        LogisticRegression(max_iter=1000, class_weight="balanced"),
    )
    pipe.fit(questions, routes)      # no epochs or batches; fit() is the whole training step
    joblib.dump(pipe, MODEL_PATH)

- If embeddings win, replace the vectorizer with a step that calls the existing embedder.
- Also save a metadata JSON next to the model: label list, chosen threshold, feature type, sklearn version, and the embedding model name and dimension if used.
- Make both paths configurable. Report where the files were written.

PHASE 4 - INTEGRATION
- Add a router module that applies the layers in order:
  - Layer 1: the approved high-precision rules, with their existing precedence.
  - Layer 2: the sklearn pipeline, loaded once at startup, returning (route, confidence) from predict_proba.
  - Layer 3: fallback to the current default behavior below the threshold or on any error.
- Fail loudly at startup if the metadata does not match the live embedder or sklearn version.
- Extract parameters in plain code (identifiers, filters, time windows) and validate them against the DB. If a value does not exist, return a deterministic "not found" instead of asking the LLM.
- Keep the old keyword router reachable behind a config flag, and add a flag to turn the new router off.
- Log route, which layer decided, confidence, and whether fallback was used for every request.

PHASE 5 - OUTPUT RULES
- Build tables and chart data in code from DB rows. The LLM may add a short caption or a summary only.
- Summaries must cite record IDs for every claim and state nothing absent from the evidence passed in.
- Retrieved vector chunks are a partial sample, never a source for counts or rankings.

PHASE 6 - EVAL
- Run all QnA cases through the chatbot. Report routing accuracy and answer match versus the old keyword baseline, and flag regressions.
- List the questions that fell back and why.
```

PROMPT 2:
```markdown
- Run the check: open https://servicedesk.jsm.mycorp.com/rest/api/2/serverInfo in your logged-in browser.
"deploymentType": "Server" means Data Center.
"deploymentType": "Cloud" means Cloud.

- If it errors or returns 401/403: the endpoint may be blocked for end users, or the API may sit on a different host. Try /rest/servicedeskapi/info, which returns the platform and version.
```

### SCRIPT TO INGEST THE DATA

```python
"""jira_pull.py: daily read-only pull of Jira/JSM Data Center issues into raw JSONL."""
import json
import os
from datetime import datetime, timezone
from pathlib import Path

import requests

BASE = os.environ["JIRA_BASE_URL"].rstrip("/")  # e.g. https://servicedesk.jsm.mycorp.com
TOKEN = os.environ["JIRA_PAT"]                  # read-only Personal Access Token
PROJECTS = [p.strip() for p in os.getenv("JIRA_PROJECTS", "ABC,DEF").split(",")]
OUT = Path(os.getenv("RAW_DIR", "raw"))
STATE = OUT / "state.json"
PAGE = 100

S = requests.Session()
S.headers.update({"Authorization": f"Bearer {TOKEN}", "Accept": "application/json"})


def pull(project: str, since: str | None) -> list[dict]:
    jql = f'project = "{project}"'
    if since:
        jql += f' AND updated >= "{since}"'
    jql += " ORDER BY updated ASC"
    issues, start = [], 0
    while True:
        r = S.post(
            f"{BASE}/rest/api/2/search",
            json={"jql": jql, "startAt": start, "maxResults": PAGE, "fields": ["*all"]},
            timeout=60,
        )
        r.raise_for_status()
        data = r.json()
        batch = data["issues"]
        issues += batch
        start += len(batch)
        if not batch or start >= data["total"]:
            return issues


def main() -> None:
    OUT.mkdir(exist_ok=True)
    state = json.loads(STATE.read_text()) if STATE.exists() else {}
    now = datetime.now(timezone.utc)
    with open(OUT / f"{now:%Y-%m-%d}.jsonl", "a", encoding="utf-8") as f:
        for p in PROJECTS:
            issues = pull(p, state.get(p))
            for i in issues:
                f.write(json.dumps({"fetched_at": now.isoformat(), "issue": i}) + "\n")
            if issues:
                # watermark = newest `updated`, minute precision; >= re-pulls it, so upsert by key
                newest = max(i["fields"]["updated"] for i in issues)
                state[p] = newest[:16].replace("T", " ")
                STATE.write_text(json.dumps(state, indent=2))
            print(f"{p}: {len(issues)} issues")


if __name__ == "__main__":
    main()
```

**Usage**
- Set `JIRA_BASE_URL` and `JIRA_PAT`. `JIRA_PROJECTS` defaults to `ABC,DEF`.
- Run once a day with cron or Task Scheduler.

**Behavior**
- The first run pulls everything in each project, which is your backfill.
- Later runs pull only issues updated since the stored watermark, kept per project in `raw/state.json`.
- Output is one JSONL file per day with the unmodified Jira JSON, so the ingest step can replay from it.
- Re-pulled issues repeat across files, so dedupe by `key` plus `updated` at ingest.

**Assumptions and caveats**
- It assumes Data Center, `/rest/api/2/search`, and a PAT sent as a Bearer token.
- The `"ABC"` and `"DEF"` values are project keys, so it pulls every issue in those projects.
- Deleted issues are not detected by this pull.
- If a corporate SSL proxy breaks the TLS check, set `REQUESTS_CA_BUNDLE` to the company CA file. Don't disable verification.
- The JQL `updated` comparison uses the Jira user's timezone. The watermark reuses Jira's own timestamp, so there's no clock mismatch.


**Single table is fine at your scale.** It is not bad for this use case.

- **Pros:** one query does filter plus vector search with no join, and there is one place to maintain.
- **Cons:**
  - Issue-level fields repeat on every chunk.
  - Counts need `COUNT(DISTINCT issue_key)`.
  - Top-N per issue needs `DISTINCT ON`.
  - Updates must touch every chunk of the issue.
- **Middle path:** keep one table and add a view for the SQL routes:
  `CREATE VIEW issues AS SELECT DISTINCT ON (issue_key) ... FROM jira_chunks ORDER BY issue_key, ingested_at DESC;`
- That gives you a clean per-issue surface without a schema split. Split into two tables only if the duplication starts to hurt.

**A) DDL alone isn't enough. Run these too (psql):**

```sql
-- 1. exact schema
\d+ jira_chunks

-- 2. indexes
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'jira_chunks';

-- 3. size
SELECT count(*) AS chunks, count(DISTINCT issue_key) AS issues FROM jira_chunks;

-- 4. one sample row, without the embedding
SELECT id, issue_key, left(chunk_text, 300) AS chunk_preview, metadata
FROM jira_chunks LIMIT 1;

-- 5. which JSONB keys exist and how often
SELECT k, count(*) FROM jira_chunks, jsonb_object_keys(metadata) k
GROUP BY k ORDER BY 2 DESC;

-- 6. cardinality of key columns (swap in your column names)
SELECT 'priority' AS col, priority AS val, count(*) FROM jira_chunks GROUP BY 2 ORDER BY 3 DESC LIMIT 10;
```

- Row 5 matters most, because it shows what is still buried in JSONB.
- Redact any account IDs or names from the sample before sharing.

**B) ripgrep on the code:**

```bash
rg -n "CREATE TABLE|ALTER TABLE|CREATE INDEX" --glob '!*.lock'
rg -n "INSERT INTO|ON CONFLICT|UPDATE .* SET" --glob '*.py'
rg -n "metadata\s*->>?|metadata\s*@>" --glob '*.py'
rg -n "<=>|vector\(|hnsw|ivfflat" --glob '*.py'
rg -n "def (route|classify|detect|intent)|stopwords?|keywords?" --glob '*.py'
rg -n "COUNT\(|GROUP BY|ORDER BY .* LIMIT" --glob '*.py'
rg -n "EMBED_|chunk_size|CHUNK" --glob '*.py'
```

**How to share**
- Paste the outputs of A and B. Omit the embedding column and any real names.
- If something is confidential, send the structure only: column names, types, counts and the shape of a row.
