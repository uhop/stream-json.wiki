**Signature:** `tokens` → `{key, value}` items

`StreamArray` assumes that an input token stream represents an array of objects and streams out assembled JavaScript objects:

```js
[1, "a", [], {}, true]
// StreamArray will produce an object stream:
{key: 0, value: 1}
{key: 1, value: 'a'}
{key: 2, value: []}
{key: 3, value: {}}
{key: 4, value: true}
```

If the whole document is one array and you need no filters, [ArraySplitter](ArraySplitter) produces the same items faster.

As every streamer, it assumes that individual objects can fit in memory, but the whole file, or any other source, should be streamed.

_Warning:_ it cannot be used with a stream of objects produced by a [JSON Streaming](https://en.wikipedia.org/wiki/JSON_Streaming) source, or [Pick](Pick) if it picks more than one object. For a stream of multiple top-level values use [StreamValues](StreamValues).

It reads only packed tokens (`keyValue`, `stringValue`, `numberValue`) &mdash; the parser's default. See [StreamBase](StreamBase).

# Introduction

```js
import {streamArray} from 'stream-json/streamers/stream-array.js';
import fs from 'node:fs';

const pipeline = fs.createReadStream('sample.json').pipe(streamArray.withParserAsStream());

pipeline.on('data', data => console.log(data));
```

# API

Being based on [StreamBase](StreamBase), `StreamArray` has no special API.

## Static methods and properties

### `streamArray(options)`

`streamArray()` is the factory function. It takes options described above and returns a function for use in `chain()`:

```js
import chain from 'stream-chain';
import {parser} from 'stream-json';
import {streamArray} from 'stream-json/streamers/stream-array.js';

import fs from 'node:fs';

const pipeline = chain([fs.createReadStream('sample.json'), parser(), streamArray()]);

let objectCounter = 0;
pipeline.on('data', () => ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

### `streamArray.asStream(options)`

Returns a `Duplex` stream (object-mode both sides) wrapping `streamArray()` for `.pipe()` usage.

### `withParser()`

`withParser()` takes one argument:

- `options` — combined [Parser](Parser#options) and streamer options. Passed to both the parser and `streamArray()`.

Returns a Duplex stream (text-mode writable, object-mode readable) wrapping a `parser() + streamArray()` pipeline via [stream-chain](https://www.npmjs.com/package/stream-chain).

Built with the [withParser()](<withParser()>) utility.

```js
import {streamArray} from 'stream-json/streamers/stream-array.js';
import fs from 'node:fs';

const pipeline = fs.createReadStream('sample.json').pipe(streamArray.withParserAsStream());

let objectCounter = 0;
pipeline.on('data', () => ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

# Web Streams

`streamArray` ships in two substrate-specific entries with the same factory shape:

- **Node** — `stream-json/streamers/stream-array.js`. Has `asStream`, `asWebStream`, `withParser`, `withParserAsStream`, `withParserAsWebStream`.
- **Web** — `stream-json/web/streamers/stream-array.js`. Has `asWebStream`, `withParser`, `withParserAsWebStream`. Pulls in no Node-stream imports.

Both factories return the same flushable, so `chain` on either substrate auto-wraps it. Use `chain` from `stream-chain` on Node and from `stream-chain/web` on Web.

```js
// Web
import {chain} from 'stream-chain/web';
import {parser} from 'stream-json/web/parser.js';
import {streamArray} from 'stream-json/web/streamers/stream-array.js';

const pipeline = chain([source, parser(), streamArray()]);
for await (const item of pipeline.readable) console.log(item);
```

Or the parser-included shortcut:

```js
const {readable, writable} = streamArray.withParserAsWebStream();
sourceReadable.pipeTo(writable);
for await (const item of readable) console.log(item);
```
