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
