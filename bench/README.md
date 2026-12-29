# The benchmark runner

This folder runs hotmemory on LongMemEval-S, a benchmark of 500 questions over long chat
histories, and on BEAM, a benchmark of long conversations in many domains. It is not part
of the hotmemory package. [docs/benchmarks.md](../docs/benchmarks.md)
reports the numbers, and each number names the result file that it comes from.

## Before a run

1. Copy `.env.template` to `.env` at the root of the repository, and set `OPENAI_API_KEY`.
2. Start the local stack with `make local-up`.
3. Run the commands from the root of the repository. The first run downloads the data
   file to `bench/data/` and checks its SHA-256. Run this command to download it:

```sh
uv run --group bench python -c "from bench.data import download; print(download())"
```

The embedder keeps each vector in `bench/cache/`, so a second run calls no model. Git
ignores `bench/data/` and `bench/cache/`.

## The retrieval score

This command writes one episode for each session of each scored question, searches with
the question, and scores the ranked sessions:

```sh
uv run --group bench --env-file .env python -m bench.retrieval
```

The options are these:

| Option | Values | Default |
|---|---|---|
| `--driver` | `hotdata` or `memory` | `hotdata` |
| `--mode` | `isolated` (one question at a time in the tables) or `shared` (every question in the tables) | `isolated` |
| `--ranking` | `fused`, `vector`, or `both` | `both` |
| `--location` | `local` or `cloud` | `local` |
| `--url` | the address of the local engine | `http://localhost:3000` |
| `--limit` | the first N scored questions | every scored question |
| `--data` | `s` for LongMemEval-S, or `m` for LongMemEval-M, about 500 sessions for each question. The M file is 2.74 GB. The runner reads it one question at a time and keeps only the user turns. | `s` |
| `--ablate` | also rank with the fused query less one arm at a time: `bm25-content`, `content-cue`, and `bm25`; needs `--driver hotdata` | off |

With `--location cloud`, the runner reads the connection from `HOTDATA_API_KEY`,
`HOTDATA_WORKSPACE`, and `HOTDATA_API_URL`, so set them in `.env` first. It ignores `--url`.

Each run writes one JSON file into `bench/results/`. The file holds the configuration, the
mean metrics over every question and over each question type, the timings, and the ranked
sessions of each question. Git ignores `bench/results/`, and
[docs/benchmarks.md](../docs/benchmarks.md) records the reported numbers.

## The end-to-end score

This command runs three arms on a sample of 54 questions, 9 of each question type. With
`--sample all`, it runs every question of the data file:

```sh
uv run --group bench --env-file .env python -m bench.e2e
```

Without `--run` or `--replay`, it prints the cost estimate of each arm and calls no model.
With `--run`, it stops if the estimate is over 50 dollars, and else it calls the models.
Set `OPENAI_MODEL_KEY` in `.env` first. With `--replay`, it takes every reply from the
cache, and it stops at the first reply that the cache does not hold. The estimate does not
subtract the cached replies, so the stop at 50 dollars applies to a replay too.

| Arm | What the reader gets |
|---|---|
| `full` | Every session of the question. |
| `retrieval` | The 10 sessions that the search ranks first. |
| `memory` | The block of `recall`, after `capture` ran on each session in date order. |

The reader and the judge are `gpt-4o-2024-08-06` at temperature 0, with the prompts of
the reference code. The baseline extractor of the memory arm is `gpt-4o-mini-2024-07-18`.
Each reply is kept in `bench/cache/`, so a second run with the same prompts calls no model.

There are two samples. Sample A is `bench/sample.json`, drawn with the seed `20261010`.
Each phase iterates on sample A. Sample B is `bench/sample-b.json`, drawn with the seed
`20261013` from the questions that are not in sample A. A phase runs sample B once, at its
end.

The options are these:

| Option | Values | Default |
|---|---|---|
| `--sample` | `a`, `b`, or `all` for every question of the data file | `a` |
| `--arms` | a comma-separated list of `full`, `retrieval`, and `memory` | every arm |
| `--retrieval-ranking` | `vector` or `fused`, the ranking of the retrieval arm | `vector` |
| `--memory-ranking` | `vector` or `fused`, the ranking of `capture`, and of `recall` without `--recall-ranking` | `vector` |
| `--recall-ranking` | `vector` or `fused`, the ranking of `recall` if it differs from `--memory-ranking`. With `--reuse`, a run recalls from the kept memory of a `--memory-ranking` run with another ranking. | the `--memory-ranking` |
| `--recall-k` | the `k` of the memory recall | `30` |
| `--recall-budget` | the `budget` of the memory recall, in characters | `8000` |
| `--extractor` | a variant name in `VARIANTS` of `bench/prompts.py`: `baseline`, `detail`, or `detail-cues`, which is `detail` with one to three cues for each fact | `baseline` |
| `--no-fact-sources` | write the facts with no session source, as phases 5 and 6 did | off |
| `--session-episodes` | capture each session as an episode, with the facts citing it | off |
| `--chunk-chars` | store each session as chunks of at most this many characters, with each fact citing every chunk; needs `--session-episodes` | off |
| `--episodes` | `none`, `cited`, or `search`, the `episodes` of the memory recall; a value other than `none` needs `--session-episodes` | `none` |
| `--replay` | call no model, and stop at the first reply that the cache does not hold | off |
| `--workers` | the number of processes that run the questions | `1` |
| `--keep` | keep the memory of each question in a local database of its own; needs `--arms memory` | off |
| `--reuse` | recall from the kept memory, and skip `capture`; needs `--arms memory` | off |
| `--smoke` | run the 18 questions of the smoke sample on `MemoryStore`, one store in each worker | off |
| `--background` | a local database that `python -m bench.scale --prefill` filled: run every question in it, and recall over the namespace of the question and `background/lme_s`; needs `--arms memory` | off |
| `--resume` | run only the questions that the rows file of an earlier run does not hold | off |
| `--tag` | a suffix for the name of the result file | none |
| `--limit` | the first N questions of the sample | every question |

Each worker gets the questions in turn. Without `--keep` or `--reuse`, it runs them over a
new local database of its own, and empties the namespaces of each question after it. Each
table then holds one question at a time, as in a run with one worker. With
`--memory-ranking fused`, the BM25 scores can depend on every row of the table, so the
rows of a second question in a table can change the ranking. This was not measured. An extractor variant names a prompt and a model. Each fact carries
the source `session:<hash>`, where the hash is the first 12 hex digits of the SHA-256 of
the session id. The block shows the sources to the reader, and the id of an evidence
session holds `answer`, so the source does not show the id. If an extractor reply reaches
its limit of 4,000 output tokens, the session writes no facts. The cache keeps that reply,
so a replay skips the same session. The result file counts these sessions in
`sessions_at_limit`.

With `--session-episodes`, `capture` stores each session as an episode under the key
`session-<hash>`, with the same hash. Each fact then cites that episode, and carries no
`session:<hash>` source. The block shows the source as `session-<hash>@1`. With `--chunk-chars` as well, `capture`
stores the session as chunks under `session-<hash>-<n>`, each fact cites every chunk, and
the block shows the sources as one range, `session-<hash>-0001…<last>@1`. The source
holds no run id, so a second run with another `--episodes` or `--recall-budget` replays
`capture` from the cache. The result file lists the episode keys of each block in
`episodes_in_block`, and the SHA-256 of each block in `block_sha256`. The result file is
`bench/results/e2e-sample-<a, b, or all>[-<tag>].json`, or `bench/results/e2e-smoke[-<tag>].json`
for a smoke run, and it records each option.

## Faster runs

The episodes value, the budget, and `k` act in `recall`, after `capture`. So a run that
changes only these values, or the reader, can use the memory of an earlier run. The
memory arm captures the memory once with `--keep`, and a later run with `--reuse` skips
`capture`:

```sh
uv run --group bench --env-file .env python -m bench.e2e --run --arms memory --extractor detail --session-episodes --episodes search --recall-budget 64000 --workers 4 --keep
uv run --group bench --env-file .env python -m bench.e2e --run --arms memory --extractor detail --session-episodes --episodes cited --recall-budget 32000 --workers 4 --reuse
```

With `--keep`, each question runs over a new local database of its own, and the database
stays after the run. One database holds one question. With `--memory-ranking fused`, the
BM25 scores can depend on every row of the table, so the memory of a second question can
change the block. This was not measured. The
name of the database is `hotmemory-kept-<sample>-<extractor><digest>-<cites>-<ranking>-<commit>-<question id>`:

| Part | What it holds |
|---|---|
| `<extractor><digest>` | The variant name, and 6 hex digits of the SHA-256 of its model and prompt. |
| `<cites>` | `episodes` with `--session-episodes`, `chunks<size>` with `--chunk-chars` as well, `sources` with fact sources, or `plain`. |
| `<ranking>` | The `--memory-ranking`. |
| `<commit>` | The last commit that changed `src/hotmemory`. |

The runner refuses `--keep` if `src/hotmemory` holds a change that is not committed, or if
a kept database of the run exists. If a question fails, its database is deleted. With
`--reuse`, the runner computes the same names, and refuses to run if a database does not
exist. It never deletes a kept database. A reused row has `null` for `facts_written` and
`sessions_at_limit`, because `capture` did not run. The result file records the name in
`memory.kept`. The cost estimate of a run with `--reuse` still counts the extraction, so it
is too high. If a commit changes `src/hotmemory`, no later run can use the kept databases.
Delete them by hand.

A smoke run checks that a change runs and that the block looks right:

```sh
uv run --group bench --env-file .env python -m bench.e2e --run --smoke --arms memory --extractor detail --session-episodes --episodes search --recall-budget 64000
```

It runs the 18 questions of `bench/sample-smoke.json`, 3 of each type drawn from sample A
with the seed `20261016`. Each worker runs its questions over a `MemoryStore` of its own,
in its own process, and empties the memory of each question after it. It decides no gain: 18
questions can be off by about 23 points. `MemoryStore` ranks by vector only, as
`HotdataStore` does by default. With `--memory-ranking fused`, the ranking differs, so
`capture` shows the extractor another list of known facts than a run on the local engine.
The first smoke run of a configuration pays for the extraction that the cache does not
hold, and a later one replays it from the cache. Pass `--workers 4` to make the first run
faster. `--smoke` refuses `--keep`, `--reuse`, and `--sample`.

Each run writes the file `bench/results/<name>.rows.jsonl` as it goes, where `<name>` is
the name of its result file. The first line holds the arms, the configuration, the sample,
the limit, and the kept name. Each later line holds the row of one finished question. If a
call to a model or to the engine fails, the question fails, and the next question runs. If
the runner then cannot empty the namespaces of that question, the worker stops. A
`CacheMiss` of `--replay` still stops the run. If a question failed, or the run stopped,
the runner writes no result file. Run the same command again with `--resume`: it skips the
questions that the rows file holds. It refuses a rows file of another configuration, and a
run without `--resume` refuses to start over a rows file. When every question has
finished, the runner writes the result file and deletes the rows file.

## BEAM

BEAM (arXiv 2510.27246) holds conversations of about 100,000 to 1 million tokens, each
with 20 probing questions, 2 for each of 10 abilities. `bench/beam.py` reads the splits
`100K` and `1M` of the Hugging Face dataset `Mohammadta/BEAM` at a pinned revision, and
checks the SHA-256 of each file. The data license is CC BY-SA 4.0, so the files stay in
`bench/data/`, which git ignores. This command downloads a split and prints its counts:

```sh
uv run --group bench python -m bench.beam --split 1M
```

The loader cuts each batch of a conversation into windows of whole turn pairs, at most
10,000 characters each, with the date of the batch. A turn pair longer than that is cut
at blank lines. It strips the index markers, such as `->-> 1,1`, from the user turns.
Samples A and B are 5 conversations each of the `100K` split, from 5 different domains,
in `bench/sample-beam-a.json` and `bench/sample-beam-b.json`. The smoke sample is the
conversation of sample A with the fewest windows.

The `1M` split has two fixed sets, and each of its 35 conversations is in exactly one of
them:

- `--split 1M --sample tuning` selects 10 conversations from 10 different domains, drawn
  with the seed `20261223`. They are in `bench/sample-beam-1m.json`.
- `--split 1M --sample held-out` selects the other 25 conversations. They have no file of
  their own.

For each set, the result file records the name of the set, the file, the seed, and the ids
of its conversations. With `--samples`, the command above also prints the ids of each
sample of the split.

This command prints the cost estimate and the expected time of a run, and calls no model:

```sh
uv run --group bench --env-file .env python -m bench.beam_e2e --split 100K --sample a --workers 5
```

Add `--run` to run it. The options are these:

| Option | Values | Default |
|---|---|---|
| `--split` | `100K` or `1M` | `100K` |
| `--sample` | `smoke`, `a`, or `b` of the `100K` split, `tuning` or `held-out` of the `1M` split, or `all` | `smoke` |
| `--arms` | `memory`, `chunks`, or both, comma-separated | both |
| `--readers` | `mini` (`gpt-4.1-mini`), the one reader | `mini` |
| `--workers` | conversations at a time, each in its own process | 1 |
| `--reuse` | read from the kept databases, with no `capture` | off |
| `--kept` | the commit of the kept databases to read, as their names give it; needs `--reuse` | the last commit that changed `src/hotmemory` |
| `--resume` | go on from the rows file of an earlier run | off |
| `--replay` | call no model, and fail a conversation at a reply that the cache does not hold | off |
| `--extract-rate`, `--window-seconds` | the rates of the estimate | $0.0005 and 8.3 s |
| `--block-seconds` | the worker time to build one block, for the estimate | 10 s |
| `--limit`, `--tag`, `--url` | as for `bench.e2e` | |

The expected time counts `--block-seconds` for each probe and arm, with and without
`--reuse`. The default is a constant fitted to one observation. It is not a measured recall
rate, because a result file holds no timing of the read phase. The read phase of the full
`1M` split took about 30 to 45 minutes with 8 workers, and the estimate without this rate
was 4 minutes. The derivation is:

- The busiest of 8 workers takes 5 of the 35 conversations. With 20 probes each and 2
  arms, it builds 200 blocks.
- The middle of the observed range is 37.5 minutes. Less the 4 minutes, 33.5 minutes are
  left for 200 blocks, which is about 10 seconds for each block.

Each conversation runs over one local database, named
`hotmemory-kept-beam-<split>-<extractor><digest>-chunks1000-vector-<commit>-<conversation id>`.
The database keeps the memory after the run, and the runner never deletes it. A worker
takes the conversation with the most windows first. It captures each window in order with
the `detail` extractor, as chunks of 1,000 characters. Then, for each probe, it builds one
block of at most 16,000 characters for each arm:

- `memory` calls `recall` with `k` 30 and `episodes="search"`.
- `chunks` searches the chunks alone by vector, `k` 30, as the RAG baseline.

Each reader answers from each block with the official RAG answer prompt of BEAM. The
scoring follows the official code at commit `b2da22e`: one `gpt-4.1-mini` judge call for
each nugget of the rubric, and for event ordering, the line match and Kendall tau-b. The
official judge prompt does not see the question (upstream issue
mohammadtavakoli78/BEAM#15). The prompts are copied in `bench/beam_prompts/` under their
MIT license. The score of a split is the mean over the 10 abilities.

With `--reuse`, the runner reads the databases of the last commit that changed
`src/hotmemory`, and refuses to run if `src/hotmemory` holds a change that is not
committed. With `--kept <commit>` as well, it reads the databases of that commit, and
`src/hotmemory` can hold a change that is not committed. So a change to `recall` can read an
older capture. A change to the tables, columns or indexes cannot: the library refuses a
database whose layout differs from the one that it expects. For example:

```sh
uv run --group bench --env-file .env python -m bench.beam_e2e --split 1M --sample all --workers 8 --reuse --kept 8eccc8e --tag recall-change --run
```

Give each such run its own `--tag`. A run replaces an earlier result file of the same name,
and prints a warning before it starts if that file exists.

The commit is the abbreviated hash in the database name. The runner stops if a database of
that name does not exist. The result file records the name of the capture in
`capture.kept`, and the commit of the code that read it in `hotmemory_commit`, with
`+dirty` if a tracked file has a change that is not committed. It also records
`library_sha256`, the SHA-256 of the names and contents of the Python files in
`src/hotmemory`, so two results from different changes on the same commit differ. With
`--kept`, `--resume` refuses a rows file that another version of `src/hotmemory` started.

The rows file holds one row for each captured conversation and one row for each finished
probe. If a conversation fails, the others go on, and the runner writes no result file.
Run the same command again with `--resume`. It skips the finished probes and the captured
conversations, and a conversation that stopped during capture goes on over its kept
database. `capture` skips each window whose chunks are stored, with no extractor call. A
conversation stops when it spends twice its estimate. The result file is
`bench/results/beam-<split>-<sample>[-<tag>].json`. Each probe row records the windows
that hold its source turns, and the share of them that each block shows, in
`source_coverage`. For each arm, the row also holds the text of the block in `block`, and
the SHA-256 of that text in `block_sha256`.

## The checks of the results

This command compares the vector rankings of two retrieval result files, as the driver
check does:

```sh
uv run --group bench python -m bench.compare bench/results/<first>.json bench/results/<second>.json
```

This command finds the cause of each miss of the memory arm in a result file. The default
file is `e2e-sample-a.json`, and `--result` names another one:

```sh
uv run --group bench --env-file .env python -m bench.diagnose --result bench/results/e2e-sample-b.json
```

The command runs `capture` again with the ranking, the `k`, the `budget`, and the extractor
variant that the result file records. The replay calls no model, and it stops at the first
reply that the cache does not hold. If the result file names kept databases, from a run
with `--keep` or `--reuse`, the command reads the memory of each question from its kept
database and does not run `capture`. If the result file names a background database, from
a run with `--background`, the command captures again in that database, recalls over the
background as the run did, and records whether the block has the SHA-256 of the run.
If the run recalled with `--recall-ranking`, the command decides the cause of each miss
with that ranking. `--ids` limits the diagnosis to the listed misses. A result file written before the runner
recorded `chunk_chars` needs `--chunk-chars`. GPT-4o marks the stored facts that hold each answer.
Each miss then gets one of four causes:

| Cause | Meaning |
|---|---|
| not extracted | No stored fact holds the answer. |
| extracted, ranked below k | A fact holds the answer, but the search ranks it below `k`. |
| in the top k, cut by as_of or the budget | A fact is in the top `k`, but `recall` leaves it out. |
| recalled, reader missed | A fact that holds the answer is in the block. |

For the last cause, GPT-4o tells whether the marked facts in the block hold every value
that the answer needs ("all present") or only some of them ("some present"). The command
prints the groups for each question type, and writes them next to the result file, as
`<result>-diagnosis.json`. For each fact that holds the answer, the file gives its session
id, if the fact has a source. If the run recalled episodes, each miss also gets
`evidence_in_block`: whether the block held an evidence session as an episode. The table
then counts these misses in a last column.