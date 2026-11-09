**Signature:** `text` → nothing — a sink; raises a positional error on invalid input

This utility is a JSONC counterpart of the standard [Verifier](Verifier). Its only purpose is to raise an error with an exact location (offset, line, position) when its input is not valid JSONC. It accepts single-line (`//`) and multi-line (`/* */`) comments and trailing commas in arrays and objects.

Use it to troubleshoot when [jsonc/Parser](jsonc-Parser) fails to parse.

Like the parser, it is meant for JSONC you wrote &mdash; configuration and your own files &mdash; not for input from the open internet or from untrusted users.

# Introduction

The simple example (streaming from a file):

```js
import jsoncVerifier from 'stream-json/jsonc/verifier.js';

import fs from 'node:fs';

const stream = jsoncVerifier.asStream();
stream.on('error', error => console.log(error));

fs.createReadStream('settings.jsonc').pipe(stream);
```

# API

The module returns a factory function. `jsoncVerifier.asStream()` returns a [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) stream. `jsoncVerifier()` returns a composable function for use in `chain()`. It uses the same `charCodeAt` validator as the standard [Verifier](Verifier), extended for comments and trailing commas. The named export `jsoncVerifier` is the **raw inner validator** (no `fixUtf8Stream()` front); the default/`verifier` is `gen(fixUtf8Stream(), jsoncVerifier())`.

## `constructor(options)`

`options` is an optional object described in details in [node.js' Stream documentation](http://nodejs.org/api/stream.html). Additionally, the following custom flags are recognized, which can be truthy or falsy:

- `jsonStreaming` controls the parsing algorithm. If truthy, a stream of JSON objects is parsed as described in [JSON Streaming](https://en.wikipedia.org/wiki/JSON_Streaming) as "Concatenated JSON". Technically it will recognize "Line delimited JSON" as well. Otherwise, it will follow [the JSON standard](http://www.json.org/) assuming a singular value (extended with JSONC features). The default: `false`.
- `maxDepth` is the maximum nesting depth of objects and arrays. A container nested deeper than this fails verification with a `RangeError` that carries the same `line`, `pos`, and `offset` as other errors. The default: `1024`. Pass `Infinity` to remove the limit.
- `ignoreBOM` keeps a byte-order mark (U+FEFF) that starts the input. By default, the verifier drops it, as [RFC 8259 &sect;8.1](https://www.rfc-editor.org/rfc/rfc8259#section-8.1) allows; when `ignoreBOM` is truthy, the BOM stays and the verifier reports it as an error. The default: `false`.

By default, the JSONC Verifier follows a strict JSONC format: standard JSON extended with comments and trailing commas.

## Static methods and properties

### `jsoncVerifier.verifier(options)`

Alias of the factory function (the gen pipeline).

### `jsoncVerifier.asStream(options)`

Returns a `Writable` stream suitable for `.pipe()` usage:

```js
import chain from 'stream-chain';
import jsoncVerifier from 'stream-json/jsonc/verifier.js';

import fs from 'node:fs';

const pipeline = chain([fs.createReadStream('settings.jsonc'), jsoncVerifier.asStream()]);

pipeline.on('error', error => console.log(error));
```

# Web Streams

`jsoncVerifier` ships in two substrate-specific entries with the same factory shape:

- **Node** — `stream-json/jsonc/verifier.js`. Has `asStream` (Node Duplex) and `asWebStream` (Web `{readable, writable}` pair).
- **Web** — `stream-json/web/jsonc/verifier.js`. Has `asWebStream` only. Pulls in no Node-stream imports.

```js
// Web
import {chain} from 'stream-chain/web';
import jsoncVerifier from 'stream-json/web/jsonc/verifier.js';

const pipeline = chain([source, jsoncVerifier()]);
try {
  for await (const _ of pipeline.readable) {
    // No output; just drain the readable.
  }
  console.log('Valid JSONC');
} catch (err) {
  console.error(`Invalid at line ${err.line}, pos ${err.pos}: ${err.message}`);
}
```
