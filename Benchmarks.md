The `bench/` directory contains micro-benchmarks using [nano-benchmark](https://www.npmjs.com/package/nano-benchmark). They compare related components on generated datasets.

# Running benchmarks

```bash
npm run bench -- bench/parser-jsonc.js
npm run bench -- bench/parser-jsonl.js
npm run bench -- bench/assembler-flex.js
```

Use `nano-bench` options after `--`: `npm run bench -- bench/parser-jsonc.js --ms 200 --samples 50`. Run `npx nano-bench --help` for details.

Two files want a different runner. The comment-scan meter reads tails rather than a median, so run it under `nano-bench-io`; the path-matching pair takes its nesting depth from the environment:

```bash
npx nano-bench-io bench/parser-jsonc-comments.js
DEPTH=1000 npm run bench -- bench/filter-paths.js
```

# Benchmarks

## Parser vs JSONC Parser

**File:** `bench/parser-jsonc.js`

Compares [Parser](Parser) and [jsonc/Parser](jsonc-Parser) on the same ~100 KB JSON array. Both process identical input through `chain()` pipelines, measuring overhead of JSONC comment/trailing-comma support on plain JSON.

**Typical result:** no statistically significant difference. The JSONC parser's additional regex branches for `//`, `/*`, and trailing commas add negligible overhead when comments are absent.

**Takeaway:** use `jsonc/Parser` freely when input _might_ contain comments &mdash; there is no measurable penalty on standard JSON.

## Parser + StreamValues vs JSONL Parser

**File:** `bench/parser-jsonl.js`

Compares two ways to process JSONL (one JSON value per line):

- `parser({jsonStreaming: true})` + `streamValues()` &mdash; streaming tokenizer + assembler.
- `jsonl/Parser` &mdash; line splitter + native `JSON.parse()`.

**Typical result:** `jsonl/Parser` is ~10&times; faster.

**Takeaway:** for strict JSONL/NDJSON input where individual items fit in memory, always prefer [jsonl/Parser](jsonl-Parser). Use the streaming parser only when you need token-level access or when items are too large to parse in one shot. See also [Performance &sect; JSONL](Performance#jsonl-aka-ndjson).

## Array splitter vs Parser + StreamArray

**File:** `bench/array-splitter.js`

Compares two ways to stream the elements of a plain ~100 KB array in 16 KB chunks:

- `parser({streamValues: false})` + `streamArray()` &mdash; streaming tokenizer + assembler.
- [ArraySplitter](ArraySplitter) &mdash; finds each element + native `JSON.parse()`.

**Typical result:** `arraySplitter` is ~2.5&ndash;3&times; faster.

**Takeaway:** for a document that is one array, use [ArraySplitter](ArraySplitter) unless you need filters or another feature that works on tokens.

## Assembler vs FlexAssembler

**File:** `bench/assembler-flex.js`

Feeds a pre-generated token array (~500 objects, ~10 000 tokens) to [Assembler](Assembler) and [FlexAssembler](FlexAssembler) via `consume()`. Three variants:

| Variant                      | Description                                                       |
| ---------------------------- | ----------------------------------------------------------------- |
| `assembler`                  | Standard Assembler &mdash; baseline.                              |
| `flex-assembler`             | FlexAssembler with no rules &mdash; measures structural overhead. |
| `flex-assembler (Map rules)` | FlexAssembler with an always-matching object rule creating Maps.  |

**Typical result:** FlexAssembler (no rules) is ~8% slower than Assembler. With an always-matching Map rule, ~15% slower.

**Takeaway:** for plain object assembly, `Assembler` is slightly faster. `FlexAssembler` overhead is modest and scales with the number of rules that need to be checked. Use it when you need custom containers; otherwise prefer `Assembler`.

## Path matching by filter kind

**Files:** `bench/filter-paths.js`, `bench/assembler-flex-paths.js`

Price a filter's path matching where it costs most: a document nested `DEPTH` levels deep (default 1000, within the `maxDepth` cap) followed by a flat run of `N` values or containers (default 5000). The first file runs [pick](Pick) over the values, the second a [FlexAssembler](FlexAssembler) array rule over the containers, and each compares the three filter kinds &mdash; a predicate, a string, and a RegExp &mdash; on identical input. Both take `DEPTH` and `N` from the environment, so the same file measures a shallow document and a pathological one.

**Typical result:** a predicate and a string filter cost about the same, since a string check compares a few characters against per-level state. A RegExp costs more and grows with depth, because a regular expression is tested against the whole path.

**Takeaway:** prefer a string filter where the path is a literal prefix; reach for a RegExp when you need its expressiveness, and remember it is the one kind whose cost still scales with nesting depth. These files are also the regression meter for that property: 3.7.0 removed the per-check `stack.join()` and a return of it would show up here first.

## JSONC comment-scan scaling

**File:** `bench/parser-jsonc-comments.js`

The scaling meter for GHSA-hqr4-qq8f-hg3x: one block comment fed to [jsonc/Parser](jsonc-Parser) in 16 KB chunks, at several comment sizes. Read the ratios between sizes rather than the absolute times.

**What to look for:** time must grow linearly with the comment's size &mdash; roughly 2&times; per doubling. A 4&times; curve means the scanner restarted from the comment's opening on every chunk, which is the defect 3.6.0 fixed.

## Parse-only throughput: three executors

**File:** `bench/parse-count.js`

Counts every token of a generated file, with the same downstream work reached three ways: the idiomatic `chain([createReadStream, parser()])` with an `on('data')` counter, `pipe(parseFile(), counter)` drained as a pure `gen()` pipeline, and the same stages wrapped through `chain()` so the pipeline runs as a Node Duplex. It isolates the executor, not the parser.

**Takeaway:** pick the executor that reads best in your code; this file is where to check that a new one has not added overhead.

## File-edge components against plain chains

**File:** `bench/file-roundtrip.js`

Seven variants covering the [parseFile](parseFile) / [stringerToFile](stringerToFile) / verifyFile trio against the equivalent hand-built chains: read-and-count two ways, `parseFile`, a stringer round-trip through a file both ways, and verification both ways.

**Takeaway:** the file components exist for ergonomics and bounded memory rather than speed; this file is the check that they stay within reach of a hand-built chain.

# Dataset generation

All benchmarks generate data on the fly at import time &mdash; no large files are committed. Most create a ~50&ndash;100 KB payload of synthetic objects with mixed types (strings, numbers, booleans, arrays, nested objects); the path-matching and comment-scan files instead build a pathological shape, a deep nest or a single long comment, sized from the environment.
