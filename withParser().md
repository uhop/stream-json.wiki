**Signature:** combinator — builds `text` → X from a `tokens` → X component by prepending a parser

`withParser()` is a helper, which creates a stream instance using a factory function, a [Parser](Parser) instance, and pipes its output into the created stream.

This utility is exposed as a static method on most streams provided by `stream-json`.

# Introduction

```js
import withParser from 'stream-json/utils/with-parser.js';
import {pick} from 'stream-json/filters/pick.js';
import fs from 'node:fs';

const pipeline = fs.createReadStream('sample.json').pipe(withParser.asStream(pick, {filter: 'data'}));

pipeline.on('data', data => console.log(data));
```

# API

`withParser()` takes two arguments:

- `fn` is a factory function, which takes an options object and returns a stream in [object mode](https://nodejs.org/api/stream.html#stream_object_mode).
- `options` — combined [Parser](Parser#options) and component options. Passed to both the parser and `fn()`.
  - The component-level `withParser()`, `withParserAsStream()`, and `withParserAsWebStream()` methods prepend `packKeys: true` to this bag, so the parser packs keys even under `packValues: false` &mdash; filters and streamers need them. The bare utility adds nothing.

Returns a flushable function (or a Duplex stream via `withParser.asStream()`) wrapping a `parser() + fn()` pipeline via [stream-chain](https://www.npmjs.com/package/stream-chain). The stream variant sets text-mode writable and object-mode readable.

The implementation:

```js
import {asStream as makeStream, gen} from 'stream-chain';
import parser from '../parser.js';

const withParser = (fn, options) => gen(parser(options), fn(options));
const asStream = (fn, options) => makeStream(withParser(fn, options), {writableObjectMode: false, readableObjectMode: true});
```

`withParser()` returns a generator function for use in `chain()`. `withParser.asStream()` wraps it as a `Duplex` stream. `withParser.asWebStream()` wraps it as a Web `{readable, writable}` pair.

# Web Streams

`withParser` ships in two substrate-specific entries:

- **Node** — `stream-json/utils/with-parser.js`. Has `asStream` and `asWebStream`.
- **Web** — `stream-json/web/utils/with-parser.js`. Has `asWebStream` only. Pulls in no Node-stream imports.

```js
// Web
import withParser from 'stream-json/web/utils/with-parser.js';
import {pick} from 'stream-json/web/filters/pick.js';

const {readable, writable} = withParser.asWebStream(pick, {filter: 'data'});
sourceReadable.pipeTo(writable);
for await (const tok of readable) console.log(tok);
```

Most components also expose `withParser`, `withParserAsStream`, and `withParserAsWebStream` directly on the factory — see the per-component pages for shortcuts.
