**Signature:** `tokens` → `tokens`

`Filter` is a token item filter based on [FilterBase](FilterBase). It selects objects from a stream ignoring the rest. Its filter is called for all value tokens. A shape of incoming stream is preserved: when selecting a subobject, all parent objects will be recreated to keep a stream valid.

In order to recreate parent objects correctly this filter requires that an upstream produced packed keys (`keyValue` tokens).

# Introduction

```js
import {filter} from 'stream-json/filters/filter.js';
import fs from 'node:fs';

// our data stream:
// {total: 123456789, meta: {...}, data: [...]}
// we want to remove all properties but 'data':
// {data: [...]}

const pipeline = fs.createReadStream('sample.json').pipe(filter.withParserAsStream({filter: 'data'}));

pipeline.on('data', data => console.log(data));
```

# API

`Filter` has no special API. Based on `FilterBase` it uses the following options:

- `filter`
  - If it returns a truthy value, the current object is streamed out.
    - If we have any unselected parent objects, they will be recreated.
    - Any subobject will have a chance to be filtered.
  - It is called only for the following tokens: `startObject`, `startArray`, `startString`, `startNumber`, `stringValue`, `numberValue`, `nullValue`, `trueValue`, `falseValue`.
- `pathSeparator`
- `once`

See their definitions in [FilterBase](FilterBase).

## Static methods and properties

### `filter(options)`

`filter()` is the factory function. It takes options described above and returns a filter function for use in `chain()`:

```js
import chain from 'stream-chain';
import {parser} from 'stream-json/parser.js';
import {filter} from 'stream-json/filters/filter.js';

import fs from 'node:fs';

const pipeline = chain([fs.createReadStream('sample.json'), parser(), filter({filter: 'data'})]);

let objectCounter = 0;
pipeline.on('data', data => data.name === 'startObject' && ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

### `filter.asStream(options)`

Returns a `Duplex` stream (object-mode both sides) wrapping `filter()` for `.pipe()` usage.

### `withParser()`

`withParser()` takes one argument:

- `options` — combined [Parser](Parser#options) and filter options. Passed to both the parser and `filter()`.

Returns a Duplex stream (text-mode writable, object-mode readable) wrapping a `parser() + filter()` pipeline via [stream-chain](https://www.npmjs.com/package/stream-chain).

Built with the [withParser()](<withParser()>) utility.

```js
import {filter} from 'stream-json/filters/filter.js';
import fs from 'node:fs';

const pipeline = fs.createReadStream('sample.json').pipe(filter.withParserAsStream({filter: 'data'}));

let objectCounter = 0;
pipeline.on('data', data => data.name === 'startObject' && ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

# Web Streams

`filter` ships in two substrate-specific entries with the same factory shape:

- **Node** — `stream-json/filters/filter.js`. Has `asStream`, `asWebStream`, `withParser`, `withParserAsStream`, `withParserAsWebStream`.
- **Web** — `stream-json/web/filters/filter.js`. Has `asWebStream`, `withParser`, `withParserAsWebStream`. Pulls in no Node-stream imports.

Both factories return the same flushable, so `chain` on either substrate auto-wraps it. Use `chain` from `stream-chain` on Node and from `stream-chain/web` on Web.

```js
// Web
import {chain} from 'stream-chain/web';
import {parser} from 'stream-json/web/parser.js';
import {filter} from 'stream-json/web/filters/filter.js';

const pipeline = chain([source, parser.asWebStream(), filter({filter: 'data'})]);
for await (const tok of pipeline.readable) console.log(tok);
```

Or use the parser-included shortcut:

```js
import {filter} from 'stream-json/web/filters/filter.js';

const {readable, writable} = filter.withParserAsWebStream({filter: 'data'});
sourceReadable.pipeTo(writable);
for await (const tok of readable) console.log(tok);
```
