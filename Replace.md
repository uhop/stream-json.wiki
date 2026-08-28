**Signature:** `tokens` → `tokens`

`Replace` is a token item filter based on [FilterBase](FilterBase). It replaces matching subobjects in a stream, passing the rest through unchanged. Its filter is not called for subobjects of replaced objects.

Use [Ignore](Ignore) to remove values entirely instead of replacing them.

Like [Filter](Filter), it needs packed keys (`keyValue`) from upstream to track paths and recreate parents &mdash; [Parser](Parser)'s default. Replayed parent keys are always packed; see [FilterBase](FilterBase) for the streamed form.

# Introduction

```js
import {replace} from 'stream-json/filters/replace.js';
import {streamArray} from 'stream-json/streamers/stream-array.js';
import chain from 'stream-chain';
import fs from 'node:fs';

// our data stream consists of items like that:
// {total: 123456789, meta: {...}, data: [...]}
// we want to replace all 'meta' properties with 'null'

const pipeline = chain([fs.createReadStream('sample.json'), replace.withParser({filter: /\bmeta\b/i}), streamArray()]);

pipeline.on('data', data => console.log(data));
```

`/\bmeta\b/i` matches a `meta` key at **any** depth — and, since `\b` is a word boundary, also keys like `'-meta'` or `'meta-data'`. Anchor the pattern to say what you mean: `/^meta\b/` matches only the top-level `meta` property, `/^data\.\d+\.meta\b/` a `meta` inside elements of a top-level `data` array. The path is the filter stack joined with `pathSeparator` — see [FilterBase](FilterBase#stack-and-path).

The same example, but we want to replace all `meta` with `0` &mdash; any JSON-compatible JavaScript value works as a replacement, it is disassembled into tokens for you:

```js
import {replace} from 'stream-json/filters/replace.js';
import {parser} from 'stream-json/parser.js';
import {streamArray} from 'stream-json/streamers/stream-array.js';
import chain from 'stream-chain';
import fs from 'node:fs';

const pipeline = chain([fs.createReadStream('sample.json'), parser(), replace({filter: /\bmeta\b/i, replacement: 0}), streamArray()]);

pipeline.on('data', data => console.log(data));
```

A replacement can also be a token, an array of tokens, or a function returning any of these &mdash; `replacement: [{name: 'startNumber'}, {name: 'numberChunk', value: '0'}, {name: 'endNumber'}, {name: 'numberValue', value: '0'}]` is the same `0` spelled as tokens.

Like before but we want to remove all `meta` properties entirely — use [Ignore](Ignore) for this:

```js
import {ignore} from 'stream-json/filters/ignore.js';
import {parser} from 'stream-json/parser.js';
import {streamArray} from 'stream-json/streamers/stream-array.js';
import chain from 'stream-chain';
import fs from 'node:fs';

const pipeline = chain([
  fs.createReadStream('sample.json'),
  parser(), // packs keys by default, otherwise {packKeys: true}
  ignore({filter: /\bmeta\b/i}),
  streamArray()
]);

pipeline.on('data', data => console.log(data));
```

# API

`replace` uses the full set of [FilterBase](FilterBase) options plus:

- `filter` — selects which subobjects to replace.
  - Called only for checkable tokens: `startObject`, `startArray`, `startString`, `startNumber`, `stringValue`, `numberValue`, `nullValue`, `trueValue`, `falseValue`.
- `pathSeparator`
- `once`
- `replacement` — what to substitute: any JSON-compatible JavaScript value (a number, string, boolean, `null`, array, or plain object &mdash; disassembled into tokens once, shaped by the same packing/streaming options as the parser), a token or an array of tokens, or a function returning any of these (or `none` to remove). An empty array is an empty token list and removes the value; for an empty JSON array pass its two tokens. Default: none (the value is removed, like [Ignore](Ignore)).
- Streaming options: `streamValues`, `streamKeys`.

See [FilterBase](FilterBase) for full definitions.

## Static methods and properties

### `replace(options)`

`replace()` is the factory function. It takes options described above and returns a filter function for use in `chain()`:

```js
import chain from 'stream-chain';
import {parser} from 'stream-json/parser.js';
import {replace} from 'stream-json/filters/replace.js';

import fs from 'node:fs';

const pipeline = chain([
  fs.createReadStream('sample.json'),
  parser(), // packs keys by default
  replace({filter: /\bmeta\b/, replacement: [{name: 'nullValue', value: null}]})
]);

let metaCounter = 0;
pipeline.on('data', data => data.name === 'keyValue' && data.value === 'meta' && ++metaCounter);
pipeline.on('end', () => console.log(`Found ${metaCounter} objects. Should be 0.`));
```

### `replace.asStream(options)`

Returns a `Duplex` stream (object-mode both sides) wrapping `replace()` for `.pipe()` usage.

### `withParser()`

`withParser()` takes one argument:

- `options` — combined [Parser](Parser) and filter options. Passed to both the parser and `replace()`.

Returns a Duplex stream (text-mode writable, object-mode readable) wrapping a `parser() + replace()` pipeline via [stream-chain](https://www.npmjs.com/package/stream-chain).

Built with the [withParser()](<withParser()>) utility.

```js
import {replace} from 'stream-json/filters/replace.js';
import fs from 'node:fs';

const pipeline = fs.createReadStream('sample.json').pipe(replace.withParserAsStream({filter: /\bmeta\b/}));

let objectCounter = 0;
pipeline.on('data', data => data.name === 'startObject' && ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

# Web Streams

`replace` ships in two substrate-specific entries with the same factory shape:

- **Node** — `stream-json/filters/replace.js`. Has `asStream`, `asWebStream`, `withParser`, `withParserAsStream`, `withParserAsWebStream`.
- **Web** — `stream-json/web/filters/replace.js`. Has `asWebStream`, `withParser`, `withParserAsWebStream`. Pulls in no Node-stream imports.

Both factories return the same flushable, so `chain` on either substrate auto-wraps it. Use `chain` from `stream-chain` on Node and from `stream-chain/web` on Web.

```js
// Web
import {chain} from 'stream-chain/web';
import {parser} from 'stream-json/web/parser.js';
import {replace} from 'stream-json/web/filters/replace.js';

const pipeline = chain([source, parser.asWebStream(), replace({filter: /\bmeta\b/i, replacement: [{name: 'nullValue', value: null}]})]);
for await (const tok of pipeline.readable) console.log(tok);
```
