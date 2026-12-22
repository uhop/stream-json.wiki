**Signature:** `text` → nothing — a sink; raises a positional error on invalid input

_(Since 1.2.0)_ This utility validates JSON text: `verifier()` returns a composable function for `chain()`; `verifier.asStream()` wraps it as a [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) stream. It is based on [Parser](Parser), but its only purpose is to raise an error with an exact location (offset, line, position) when its input is not a valid JSON. Use it to troubleshoot when [Parser](Parser) fails to parse.

# Introduction

The simple example (streaming from a file):

```js
import verifier from 'stream-json/utils/verifier.js';

import fs from 'node:fs';

const stream = verifier.asStream();
stream.on('error', error => console.log(error));

fs.createReadStream('sample.json').pipe(stream);
```

## Why a separate component

[Parser](Parser) itself reports errors without positions: tracking line/position costs real throughput on huge files, and an exact position rarely helps when the file is too large to edit by hand. `Verifier` is the opt-in diagnostic that pays that cost only when needed.

Typical use is a second pass: when [Parser](Parser) fails on malformed input, re-run the same source through `Verifier` for the exact location. To verify _while_ processing, fork the source into a parallel branch (e.g. with [stream-fork](https://www.npmjs.com/package/stream-fork)) — `Verifier` is a sink: it consumes text and emits nothing. For the code, see [Recipe: verifying while parsing](./Recipe:-verifying-while-parsing).

# API

The module returns a factory function. `verifier.asStream()` returns a [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) stream. `verifier()` returns a composable function for use in `chain()`. It uses the same `charCodeAt` structural classification and whole-lexeme fast paths as the [Parser](Parser), with exact `offset`/`line`/`pos` tracking. The named export `jsonVerifier` is the **raw inner validator** (no `fixUtf8Stream()` front); the default/`verifier` is `gen(fixUtf8Stream(), jsonVerifier())`.

## `constructor(options)`

`options` is an optional object described in details in [node.js' Stream documentation](http://nodejs.org/api/stream.html). Additionally, the following custom flags are recognized, which can be truthy or falsy:

- `jsonStreaming` controls the parsing algorithm. If truthy, a stream of JSON objects is parsed as described in [JSON Streaming](https://en.wikipedia.org/wiki/JSON_Streaming) as "Concatenated JSON". Technically it will recognize "Line delimited JSON" as well. Otherwise, it will follow [the JSON standard](http://www.json.org/) assuming a singular value. The default: `false`.
- `maxDepth` is the maximum nesting depth of objects and arrays. A container nested deeper than this fails verification with a `RangeError` that carries the same `line`, `pos`, and `offset` as other errors. The default: `1024`. Pass `Infinity` to remove the limit.
- `ignoreBOM` keeps a byte-order mark (U+FEFF) that starts the input. By default, the verifier drops it, as [RFC 8259 &sect;8.1](https://www.rfc-editor.org/rfc/rfc8259#section-8.1) allows; when `ignoreBOM` is truthy, the BOM stays and the verifier reports it as an error. The default: `false`.

By default, `Verifier` follows a strict JSON format.

## The error

On malformed input the stream emits `'error'` with positional fields — they are part of the API:

```js
stream.on('error', error => {
  error.message; // ERROR at 8 (1, 9): Verifier cannot parse input: unexpected token '}'
  error.offset; // 8 — 0-based character offset in the input
  error.line; // 1 — 1-based line number
  error.pos; // 9 — 1-based position within the line
});
```

## Static methods and properties

### `verifier.verifier(options)`

Alias of the factory function.

### `verifier.asStream(options)`

Returns a `Writable` stream suitable for `.pipe()` usage:

```js
import chain from 'stream-chain';
import verifier from 'stream-json/utils/verifier.js';

import fs from 'node:fs';

const pipeline = chain([fs.createReadStream('sample.json'), verifier.asStream()]);

pipeline.on('error', error => console.log(error));
```

# Web Streams

`verifier` ships in two substrate-specific entries with the same factory shape:

- **Node** — `stream-json/utils/verifier.js`. Has `asStream` (Node Duplex) and `asWebStream` (Web `{readable, writable}` pair).
- **Web** — `stream-json/web/utils/verifier.js`. Has `asWebStream` only. Pulls in no Node-stream imports.

Both factories return the same flushable, so `chain` on either substrate auto-wraps it. Errors propagate via the readable stream — `await` the pipe to surface them.

```js
// Web
import {chain} from 'stream-chain/web';
import verifier from 'stream-json/web/utils/verifier.js';

const pipeline = chain([source, verifier()]);
try {
  for await (const _ of pipeline.readable) {
    // Verifier produces no output; just drain the readable to completion.
  }
  console.log('Valid JSON');
} catch (err) {
  console.error(`Invalid at line ${err.line}, pos ${err.pos}: ${err.message}`);
}
```
