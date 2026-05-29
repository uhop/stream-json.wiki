_(Since 1.6.0)_ This is a convenience component for parsing large [JSONL](http://jsonlines.org/) (AKA [NDJSON](http://ndjson.org/)) files. It consumes text and produces a stream of JavaScript objects. It is always the first in a pipe chain being directly fed with text from a file, a socket, the standard input, or any other text stream.

> **⚠️ Deprecated — use [`stream-chain/jsonl/parser`](https://github.com/uhop/stream-chain/wiki/jsonl-parser) instead.** As of stream-chain 4.2.0 this module is a thin re-export of stream-chain's JSONL parser, with the identical `{key, value}` output and the full `reviver` / `errorIndicator` / `checkedParse` API (plus `ignoreErrors`). stream-json is a JSON **token** library; JSONL yields whole objects per line and belongs in stream-chain alongside the other substrate components, so stream-json's JSONL is **slated for removal in a future major version**. Migrate now by importing from `stream-chain` directly. For reading JSONL **files** directly with bounded memory, stream-chain also ships file components — use `parseFile()` from `stream-chain/jsonl/file/parser.js` (an async block reader producing `{key, value}` objects) instead of wiring a file stream into the parser.

Functionally, `jsonl/Parser` replaces a combination of [Parser](Parser) with `jsonStreaming` set to `true`, which immediately follows by [StreamValues](StreamValues). The only reason for its existence is improved performance.

Just like `StreamValues` it produces a stream of objects like that:

`StreamValues` assumes that a token stream represents subsequent values and streams them out one by one.

```js
// From JSONL:
// 1
// "a"
// []
// {}
// true
// It produces:
{key: 0, value: 1}
{key: 1, value: 'a'}
{key: 2, value: []}
{key: 3, value: {}}
{key: 4, value: true}
```

# Introduction

The simple example (streaming from a file):

```js
const jsonlParser = require('stream-json/jsonl/parser.js');

const fs = require('fs');

const pipeline = fs.createReadStream('sample.jsonl').pipe(jsonlParser.asStream());

let objectCounter = 0;
pipeline.on('data', () => ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

The alternative example:

```js
const jsonlParser = require('stream-json/jsonl/parser.js');
const fs = require('fs');

const pipeline = fs.createReadStream('sample.jsonl').pipe(jsonlParser.asStream());

let objectCounter = 0;
pipeline.on('data', data => ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

Functionally equivalent to:

```js
const {parser} = require('stream-json/parser.js');
const {streamValues} = require('stream-json/streamers/stream-values.js');
const {chain} = require('stream-chain');
const fs = require('fs');

const pipeline = chain([fs.createReadStream('sample.jsonl'), parser({jsonStreaming: true}), streamValues()]);

let objectCounter = 0;
pipeline.on('data', () => ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

# API

The module returns a factory function. `jsonlParser()` returns a composable function for use in `chain()`. `jsonlParser.asStream()` wraps it as a `Duplex` stream. The named export `jsonlParser` is the **raw per-line parser** — the bare parse function without the `fixUtf8Stream()` + line-splitting front; the default/`parser` is `gen(fixUtf8Stream(), lines(), jsonlParser())`.

In many real cases, while files are huge, individual data items can fit in memory. It is better to work with them as a whole, so they can be inspected. `jsonl/Parser` leverages [JSONL](http://jsonlines.org/) format and returns a stream of JavaScript objects exactly like [StreamValues](./StreamValues).

## `constructor(options)`

`options` is an optional object described in detail in [node.js' Stream documentation](http://nodejs.org/api/stream.html). Additionally, the following custom flags are recognized:

- `reviver` is an optional function, which takes two arguments and returns a value.
  - See [JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse) for more details.
- _(Since 1.7.2)_ `checkErrors` is an optional boolean value. If it is truthy, every call to `JSON.parse()` is checked for an exception, which is passed to a callback. Otherwise, `JSON.parse()` errors are ignored for performance reasons. Default: `false`.
- _(Since 1.8.0)_ `errorIndicator` is an optional value. If it is specified it supersedes `checkError`. When it is present, every call to `JSON.parse()` is checked for an exception and processed like that:
  - If `errorIndicator` is `undefined` the error is completely suppressed. No value is produced and the global `key` is not advanced.
  - If `errorIndicator` is a function, it is called with an error object. Its result is used this way:
    - If it is `undefined` &rArr; skip as above.
    - Any other value is returned as a `value`.
  - Any other value of `errorIndicator` is returned as a `value`.

  Default: none.

## Static methods and properties

### `jsonlParser.parser(options)`

Alias of the factory function.

### `jsonlParser.checkedParse(input [, reviver [, errorIndicator]])`

Parses a single JSON line and returns the parsed value, or the `errorIndicator` (or its return value) on a parse failure. Exposed as a named export for direct use:

```js
import {checkedParse} from 'stream-json/jsonl/parser.js';

const value = checkedParse('{"a":1}');
// value === {a: 1}

const dropped = checkedParse('{not json', /* reviver */ undefined, /* errorIndicator */ null);
// dropped === null  (parse error → fallback)

const transformed = checkedParse('{also broken', undefined, (err, input) => `<err:${err.name}>`);
// transformed === '<err:SyntaxError>'  (function indicator returns its result)
```

Arguments:

- `input` — the JSON string to parse.
- `reviver` _(optional)_ — `JSON.parse()` reviver.
- `errorIndicator` _(optional)_ — fallback on parse error. If a function, it is called as `errorIndicator(error, input, reviver)` and its return value is used; otherwise the value itself is returned. If omitted, parse errors propagate.

This is the same per-line parser used internally by `jsonl/Parser` when `errorIndicator` (or `checkErrors`) is set; the named export lets you reuse it standalone.

### `jsonlParser.asStream(options)`

Returns a `Duplex` stream suitable for `.pipe()` usage:

```js
const {chain} = require('stream-chain');
const jsonlParser = require('stream-json/jsonl/parser.js');

const fs = require('fs');

const pipeline = chain([fs.createReadStream('sample.jsonl'), jsonlParser.asStream()]);

let objectCounter = 0;
pipeline.on('data', () => ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

# Web Streams

`jsonlParser` ships in two substrate-specific entries with the same factory shape:

- **Node** — `stream-json/jsonl/parser.js`. Has `asStream` (Node Duplex) and `asWebStream` (Web `{readable, writable}` pair).
- **Web** — `stream-json/web/jsonl/parser.js`. Has `asWebStream` only. Pulls in no Node-stream imports.

Both factories return the same generator pipeline, so `chain` on either substrate auto-wraps it.

```js
// Web
import {chain} from 'stream-chain/web';
import jsonlParser from 'stream-json/web/jsonl/parser.js';

const pipeline = chain([source, jsonlParser()]);
for await (const {key, value} of pipeline.readable) console.log(key, value);
```
