# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]
[![Known Vulnerabilities][snyk-img]][snyk-url]

[npm-img]: https://img.shields.io/npm/v/stream-json.svg
[npm-url]: https://npmjs.org/package/stream-json
[node-ci-img]: https://github.com/uhop/stream-json/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/stream-json/actions/workflows/tests.yml
[snyk-img]: https://snyk.io/test/github/uhop/stream-json/badge.svg?targetFile=package.json
[snyk-url]: https://snyk.io/test/github/uhop/stream-json?targetFile=package.json

# Useful links

- [Release history](Release-history) &mdash; what was added and when.
- [Recipes](Recipes) &mdash; learn tricky parts of streams.

# About

`stream-json` is a micro-library of Node.js stream components for creating custom JSON processing pipelines with a minimal memory footprint. It can:

- Parse JSON files far exceeding available memory — even individual keys, strings, and numbers can be streamed piece-wise.
  - All components are optimized for throughput. See [Performance](Performance) for tuning tips.
- Stream using a SAX-inspired event-based API.
- Handle huge Django-like JSON database dumps.
- Support [JSON Streaming](https://en.wikipedia.org/wiki/JSON_Streaming) (concatenated/line-delimited JSON).

Built on [stream-chain](https://www.npmjs.com/package/stream-chain) for pipeline composition. TypeScript definitions are bundled.

Companion projects:

- [stream-chain](https://www.npmjs.com/package/stream-chain) — pipeline composition from streams, functions, and generators.
- [stream-csv-as-json](https://www.npmjs.com/package/stream-csv-as-json) — streams CSV files in a `stream-json`-compatible format.
- [stream-join](https://www.npmjs.com/package/stream-join) — merges side channels for complex pipeline topologies.

# Usage

Both CommonJS `require()` and ESM `import` are supported. Always include the `.js` extension in paths — see [FAQ](FAQ) for details.

```js
// CommonJS
const {parser} = require('stream-json/parser.js');
const {pick} = require('stream-json/filters/pick.js');
const {streamArray} = require('stream-json/streamers/stream-array.js');
const {chain} = require('stream-chain');
```

```js
// ESM
import {parser} from 'stream-json/parser.js';
import {pick} from 'stream-json/filters/pick.js';
import {streamArray} from 'stream-json/streamers/stream-array.js';
import chain from 'stream-chain';
```

# Search

A GitHub wiki can't host an in-page search box (the page's Content-Security-Policy blocks it), so search lives _beside_ the wiki. Two ways, best first.

## Instant search (save a bookmark &mdash; recommended)

Save this one-time bookmarklet and a real search box is a click away on every page &mdash; with relevance ranking and deep links that scroll to **and highlight** the matching section. It's powered by [wiki-search](https://github.com/uhop/wiki-search): the bookmark is a thin launcher (no data, no tracking) that opens a small search app hosted on its own origin.

**Install it once:**

1. Add any page to your bookmarks (e.g. bookmark this page, or right-click the bookmarks bar &rarr; _Add bookmark…_).
2. **Edit** that bookmark and replace its **URL/address** with the snippet below. Give it a name like _Search stream-json wiki_.

   ```text
   javascript:(()%20%3D%3E%20%7B%20const%20APP%20%3D%20'https%3A%2F%2Fuhop.github.io%2Fwiki-search%2Fapp%2F'%3B%20const%20m%20%3D%20location.href.match(%2Fgithub%5C.com%5C%2F(%5B%5E%2F%5D%2B)%5C%2F(%5B%5E%2F%5D%2B)%5C%2Fwiki%2F)%3B%20const%20url%20%3D%20APP%20%2B%20(m%20%3F%20(APP.indexOf('%3F')%20%3C%200%20%3F%20'%3F'%20%3A%20'%26')%20%2B%20'wiki%3D'%20%2B%20m%5B1%5D%20%2B%20'%2F'%20%2B%20m%5B2%5D%20%3A%20'')%3B%20const%20w%20%3D%20window.open(url%2C%20'wiki-search'%2C%20'popup%2Cwidth%3D560%2Cheight%3D720')%3B%20if%20(!w)%20alert('wiki-search%3A%20allow%20pop-ups%20for%20this%20site%2C%20then%20click%20the%20bookmark%20again.')%3B%20%7D)()%3B
   ```

3. Open any page of **this wiki** and click the bookmark. A small search window pops up, scoped to stream-json. (Allow pop-ups for `github.com` if your browser asks.)

> The bookmark auto-detects whichever GitHub wiki you're viewing, so the same one works on every wiki that ships a wiki-search index. It needs a browser that runs `javascript:` bookmarks (all desktop browsers; most mobile browsers don't).

## No-install fallback &mdash; GitHub search

🔍 **[Search the wiki](https://github.com/search?q=repo%3Auhop%2Fstream-json&type=wikis)** &mdash; opens GitHub's search pre-filled with `repo:uhop/stream-json` on the **Wikis** tab. Type your terms _after_ the existing text (e.g. `repo:uhop/stream-json StreamArray`) and **keep the `repo:uhop/stream-json` part** &mdash; it scopes the search to this wiki; deleting it searches all of GitHub. Case-insensitive; quote multi-word phrases (`"JSON Streaming"`).

# Documentation

Overview and cheat sheet. Click component names for detailed API docs and examples.

## The main module

[The main module](Main-module) returns a factory function that creates a parser decorated with [emit()](<emit()>).

## Parser

[Parser](Parser) is the core — a streaming JSON parser that consumes text and produces a token stream. Both standard [JSON](https://json.org) and [JSON Streaming](https://en.wikipedia.org/wiki/JSON_Streaming) are supported.

```js
const {parser} = require('stream-json');
const pipeline = fs.createReadStream('data.json').pipe(parser.asStream());
```

For invalid JSON input, use [Verifier](Verifier) to pinpoint the exact error position.

## Filters

Filters edit a token stream on the fly:

- [Pick](Pick) — selects matching subobjects, ignoring the rest.

  ```js
  const {pick} = require('stream-json/filters/pick.js');
  chain([source, parser(), pick({filter: 'data'})]);
  ```

  If `pick` selects more than one subobject, follow it with `streamValues()`.

- [Replace](Replace) — substitutes matching subobjects.

  ```js
  const {replace} = require('stream-json/filters/replace.js');
  chain([source, parser(), replace({filter: /^\d+\.extra\b/})]);
  ```

  - [Ignore](Ignore) — removes subobjects entirely.
    ```js
    const {ignore} = require('stream-json/filters/ignore.js');
    chain([source, parser(), ignore({filter: /^\d+\.extra\b/})]);
    ```

- [Filter](Filter) — filters subobjects while preserving the original JSON shape.
  ```js
  const {filter} = require('stream-json/filters/filter.js');
  chain([source, parser(), filter({filter: /^data\b/})]);
  ```

Filters go after the parser and can be chained. They return functions for use in `chain()` — for `.pipe()` usage, use `.withParserAsStream()`.

## Streamers

While source files are huge, individual data items often fit in memory. Streamers assemble tokens into JavaScript objects. All streamers support early rejection via `objectFilter` — see [StreamBase](StreamBase).

- [StreamValues](StreamValues) — streams successive values (JSON Streaming or after `pick()`).
  ```js
  const {streamValues} = require('stream-json/streamers/stream-values.js');
  ```
- [StreamArray](StreamArray) — streams elements of a single top-level array.
  ```js
  const {streamArray} = require('stream-json/streamers/stream-array.js');
  ```
- [StreamObject](StreamObject) — streams top-level properties of a single object.
  ```js
  const {streamObject} = require('stream-json/streamers/stream-object.js');
  ```

Streamers go after the parser and optional filters.

## Essentials

- [Assembler](Assembler) — reconstructs JavaScript objects from a token stream (plain class, not a stream).

  ```js
  const Assembler = require('stream-json/assembler.js');

  const pipeline = chain([fs.createReadStream('data.json.gz'), zlib.createGunzip(), parser()]);

  Assembler.connectTo(pipeline, {onDone: asm => console.log(asm.current)});
  ```

- [Disassembler](Disassembler) — converts JavaScript objects into a token stream.

  ```js
  const {disassembler} = require('stream-json/disassembler.js');

  const pipeline = chain([
    fs.createReadStream('array.json.gz'),
    zlib.createGunzip(),
    parser(),
    streamArray(),
    disassembler(),
    pick({filter: 'value'}),
    streamValues()
  ]);
  ```

- [Stringer](Stringer) — converts a token stream back into JSON text.

  ```js
  const stringer = require('stream-json/stringer.js');

  chain([
    fs.createReadStream('data.json.gz'),
    zlib.createGunzip(),
    parser(),
    pick({filter: 'data'}),
    stringer(),
    zlib.createGzip(),
    fs.createWriteStream('edited.json.gz')
  ]);
  ```

- [Emitter](Emitter) — re-emits tokens as named events.

  ```js
  const emitter = require('stream-json/emitter.js');

  const e = emitter();

  chain([fs.createReadStream('data.json'), parser(), e]);

  let counter = 0;
  e.on('startObject', () => ++counter);
  e.on('finish', () => console.log(counter, 'objects'));
  ```

## Utilities

- [emit()](<emit()>) — attaches token events to any stream (lightweight `Emitter`).

  ```js
  const emit = require('stream-json/utils/emit.js');

  const pipeline = chain([fs.createReadStream('data.json'), parser()]);
  emit(pipeline);

  let counter = 0;
  pipeline.on('startObject', () => ++counter);
  pipeline.on('finish', () => console.log(counter, 'objects'));
  ```

- [withParser()](<withParser()>) — creates a `parser() + component` pipeline. Most components expose `.withParser()` and `.withParserAsStream()` as static methods.

  ```js
  const {streamArray} = require('stream-json/streamers/stream-array.js');
  const pipeline = streamArray.withParserAsStream();
  ```

- [FlexAssembler](FlexAssembler) — like Assembler but with custom containers (Map, Set, etc.) at specific paths.

  ```js
  const FlexAssembler = require('stream-json/utils/flex-assembler.js');
  const asm = FlexAssembler.connectTo(pipeline, {
    objectRules: [{filter: () => true, create: () => new Map(), add: (m, k, v) => m.set(k, v)}]
  });
  ```

- [Batch](Batch) — groups items into arrays of a configurable size.
- [Verifier](Verifier) — validates JSON text; errors include offset, line, and position.

## File I/O (Node-only)

_(Since 3.3.0)_ File-edge components that turn a file path into a `gen()` source / sink so you don't need to bring in `createReadStream` / `createWriteStream`. JSONC variants live under `stream-json/file/jsonc/*`.

- [parseFile](parseFile) — input-edge stage. `pipe(parseFile(), …)(path)` produces the standard `{name, value}` token stream from a file.
- [verifyFile](verifyFile) — standalone async validator: `await verifyFile(path)` resolves on valid input, rejects with `{message, line, pos, offset}` on invalid.
- [stringerToFile](stringerToFile) — output-edge sink stage. `pipe(…, stringerToFile(path))(input)` writes the stringer output straight to disk.

  ```js
  import {parseFile} from 'stream-json/file/parser.js';
  import {stringerToFile} from 'stream-json/file/stringer.js';
  import {pipe} from 'stream-json/utils/pipe.js';
  import {drain} from 'stream-json/utils/drain.js';

  // file → tokens → file
  await drain(pipe(parseFile(), stringerToFile('out.json'))('in.json'));
  ```

  Measured numbers (Intel i3‑10110U, Node 26, 100 KB JSON):
  - Realistic parse-with-work (counter inside the pipeline; `bench/parse-count.js`): the new code is **~68% faster** than the idiomatic chain with `on('data')` (9.4 ms vs 15.8 ms). gen() and chain() executors are within noise of each other.
  - Round-trip (`bench/file-roundtrip.js`): the merged path is **~1.6× faster** than the idiomatic chain with `createReadStream` / `createWriteStream`.

## JSONL

Efficient [JSONL](http://jsonlines.org/) support:

- [jsonl/Parser](jsonl-Parser) — parses JSONL into `{key, value}` objects (like `StreamValues`).
- [jsonl/Stringer](jsonl-Stringer) — serializes objects to JSONL text.

  ```js
  const jsonlStringer = require('stream-json/jsonl/stringer.js');
  const jsonlParser = require('stream-json/jsonl/parser.js');
  const {chain} = require('stream-chain');

  const fs = require('fs');
  const zlib = require('zlib');

  const pipeline = chain([
    fs.createReadStream('sample1.jsonl.br'),
    zlib.createBrotliDecompress(),
    jsonlParser(),
    data => data.value,
    jsonlStringer(),
    zlib.createBrotliCompress(),
    fs.createWriteStream('sample2.jsonl.br')
  ]);
  ```

## JSONC

[JSONC](https://jsonc.org/) (JSON with Comments) support:

- [jsonc/Parser](jsonc-Parser) — streaming JSONC parser with comment and whitespace tokens.
- [jsonc/Stringer](jsonc-Stringer) — converts JSONC token streams back to text.
- [jsonc/Verifier](jsonc-Verifier) — validates JSONC text; errors include offset, line, and position.

  ```js
  const {parser: jsoncParser} = require('stream-json/jsonc/parser.js');
  const {stringer: jsoncStringer} = require('stream-json/jsonc/stringer.js');
  const {chain} = require('stream-chain');

  const fs = require('fs');

  const pipeline = chain([fs.createReadStream('settings.jsonc'), jsoncParser(), jsoncStringer()]);
  ```

All existing filters, streamers, and utilities are compatible with the JSONC parser — they ignore tokens they don't recognize.

## Advanced use

- [Recipes](Recipes) — streaming basics, splitting objects, and more.
- [FAQ](FAQ) — frequently asked questions and tips.
- [Performance](Performance) — tuning considerations.
- [Benchmarks](Benchmarks) — micro-benchmarks comparing related components.
- [Migrating from 1.x to 2.x](Migrating-from-1.x-to-2.x).
- [Migrating from 0.x to 1.x](Migrating-from-0.x-to-1.x).

# Credits

`tests/sample.json.gz` combines several public datasets (Japanese birth/marriage statistics, US HUD metadata catalog, and a synthetic sample with non-ASCII data).

`tests/sample.jsonl.gz` is the first 100 rows of the CDC "Database of COVID-19 Research Articles" (7/9/2020 snapshot), converted to JSONL.
