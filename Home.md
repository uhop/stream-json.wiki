# stream-json

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/stream-json.svg
[npm-url]: https://npmjs.org/package/stream-json
[node-ci-img]: https://github.com/uhop/stream-json/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/stream-json/actions/workflows/tests.yml

`stream-json` parses and processes JSON as a stream of tokens, so you can work with documents far larger than memory. This page routes you to the right doc; for the 30-second pitch, see the [README](https://github.com/uhop/stream-json#readme).

**Intended input:** data you own or trust &mdash; database dumps, exports, logs, files from your own systems. `stream-json` is not designed for hostile input; do not feed it JSON or JSONC from the open internet or from untrusted users. See [Concepts](Concepts#your-source-usually-a-file).

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/stream-json)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fstream-json&type=wikis).

# Start here

New to `stream-json`? Read in this order:

1. [Concepts](Concepts) &mdash; the model: parse to tokens, narrow, assemble &mdash; and what the library can and cannot do.
2. [Intro by examples](Intro) &mdash; the common pipelines as runnable code.
3. [Recipes](Recipes) &mdash; ready-made solutions to common tasks.
4. [Performance](Performance) &mdash; once it works, how to keep it fast.

# Components

- **[Parser](Parser)** &mdash; turns JSON text into a token stream (the source of every pipeline). The [main module](Main-module) wraps it with [emit()](<emit()>); [Verifier](Verifier) pinpoints errors in invalid input.
- **Filters** &mdash; edit the token stream by path: [pick](Pick) keeps a subobject, [ignore](Ignore) drops one, [replace](Replace) substitutes, [filter](Filter) selects while preserving shape.
- **Streamers** &mdash; tokens into objects, one item at a time: [streamArray](StreamArray), [streamObject](StreamObject), [streamValues](StreamValues); shared options (including `objectFilter`) in [StreamBase](StreamBase).
- **Assemblers** &mdash; tokens into one whole value: [Assembler](Assembler), or [FlexAssembler](FlexAssembler) for custom containers (`Map` / `Set`) at chosen paths.
- **Output** &mdash; [Stringer](Stringer) (tokens &rarr; JSON text), [Disassembler](Disassembler) (value &rarr; tokens), [Emitter](Emitter) (tokens &rarr; named events).
- **Utilities** &mdash; [emit()](<emit()>), [withParser()](<withParser()>), [Batch](Batch), and [arraySplitter](ArraySplitter), a fast path from the text of a plain array to its elements.
- **File I/O** (Node-only) &mdash; read or write a file as one fused pipeline: [parseFile](parseFile), [stringerToFile](stringerToFile), [verifyFile](verifyFile).

# Other formats

- **[JSONC](jsonc-Parser)** ([JSON with Comments](https://jsonc.org/)) &mdash; [parser](jsonc-Parser), [stringer](jsonc-Stringer), [verifier](jsonc-Verifier), with faithful comma round-trip. The filters and streamers work on JSONC tokens too.
- **JSONL** &mdash; use [stream-chain's JSONL](https://github.com/uhop/stream-chain/wiki/jsonl). The old [jsonl/Parser](jsonl-Parser) / [jsonl/Stringer](jsonl-Stringer) pages (now deprecated in this package) carry migration notes.

# Tuning &amp; reference

For when it works and you want speed, depth, or history:

- [Performance](Performance) &mdash; keeping pipelines on the fast path.
- [Benchmarks](Benchmarks) &mdash; the measured comparisons.
- [Supported runtimes](Supported-runtimes) &mdash; Node / Bun / Deno / browser policy.
- [FAQ](FAQ) &mdash; common questions (including why import paths need the `.js` extension).
- [Release history](Release-history) &mdash; what changed and when.
- Migrating: [2.x &rarr; 3.x](Migrating-from-2.x-to-3.x), [1.x &rarr; 2.x](Migrating-from-1.x-to-2.x), [0.x &rarr; 1.x](Migrating-from-0.x-to-1.x).

# Companion projects

- [stream-chain](https://www.npmjs.com/package/stream-chain) &mdash; the pipeline substrate `stream-json` is built on; also home to streaming [JSONL](https://github.com/uhop/stream-chain/wiki/jsonl).
- [stream-csv-as-json](https://www.npmjs.com/package/stream-csv-as-json) &mdash; huge CSV in a `stream-json`-compatible token format.
- [stream-fork](https://www.npmjs.com/package/stream-fork) &mdash; splits a stream to several destinations.
- [stream-join](https://www.npmjs.com/package/stream-join) &mdash; merges side channels &mdash; with `stream-fork`, the tools for complex pipeline topologies.

# Credits

`tests/data/sample.json.gz` combines several public datasets (Japanese birth/marriage statistics, US HUD metadata catalog, and a synthetic sample with non-ASCII data).

`tests/data/sample.jsonl.gz` is the first 100 rows of the CDC "Database of COVID-19 Research Articles" (7/9/2020 snapshot), converted to JSONL.
