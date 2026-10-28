**Signature:** `tokens` → `tokens`

`Pick` is a token item filter based on [FilterBase](FilterBase). It selects objects from a stream ignoring the rest. Its filter is not called for subobjects of selected objects.

When `Pick` matches more than one subobject, its output is a sequence of separate sub-trees — structurally the same token stream a [JSON Streaming](https://en.wikipedia.org/wiki/JSON_Streaming) source produces. Pipe it through [StreamValues](StreamValues) to get each picked sub-tree as an assembled object. [StreamArray](StreamArray) / [StreamObject](StreamObject) are suitable only when `Pick` selects exactly one array- or object-shaped value.

Key-based paths (string and regexp filters, or functions that read keys from the stack) need packed keys (`keyValue`) from upstream &mdash; [Parser](Parser)'s default. `Pick` does not recreate parents, so it needs nothing else.

# Introduction

```js
import {pick} from 'stream-json/filters/pick.js';
import {streamArray} from 'stream-json/streamers/stream-array.js';
import chain from 'stream-chain';
import fs from 'node:fs';

// our data stream:
// {total: 123456789, meta: {...}, data: [...]}
// we are interested in 'data'

const pipeline = chain([fs.createReadStream('sample.json'), pick.withParser({filter: 'data'}), streamArray()]);

pipeline.on('data', data => console.log(data));
```

More complex example:

```js
import {pick} from 'stream-json/filters/pick.js';
import {parser} from 'stream-json/parser.js';
import {streamValues} from 'stream-json/streamers/stream-values.js';
import chain from 'stream-chain';
import fs from 'node:fs';

// our data stream: array of objects,
// each object looks like that:
// {total: 123456789, meta: {...}, data: [...]}
// we want the content of all 'data' subobjects

const pipeline = chain([fs.createReadStream('sample.json'), parser(), pick({filter: /^\d+\.data\.\d+/}), streamValues()]);

pipeline.on('data', data => console.log(data));
```

# API

`Pick` has no special API. Based on `FilterBase` it uses the following options:

- `filter`
  - If it returns a truthy value, the current object is streamed out with all its possible subobjects.
  - It is called only for the following tokens: `startObject`, `startArray`, `startString`, `startNumber`, `stringValue`, `numberValue`, `nullValue`, `trueValue`, `falseValue`.
- `pathSeparator`
- `once`
  - After the first selection, `pick` ends the pipeline. For more information, see [End the pipeline after the first match](#end-the-pipeline-after-the-first-match).

See their definitions in [FilterBase](FilterBase).

## Static methods and properties

### `pick(options)`

`pick()` is the factory function. It takes options described above and returns a filter function for use in `chain()`:

```js
import chain from 'stream-chain';
import {parser} from 'stream-json/parser.js';
import {pick} from 'stream-json/filters/pick.js';

import fs from 'node:fs';

const pipeline = chain([fs.createReadStream('sample.json'), parser(), pick({filter: 'data'})]);

let objectCounter = 0;
pipeline.on('data', data => data.name === 'startObject' && ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

### `pick.asStream(options)`

Returns a `Duplex` stream (object-mode both sides) wrapping `pick()` for `.pipe()` usage:

```js
import {pick} from 'stream-json/filters/pick.js';
import {parser} from 'stream-json/parser.js';

const pipeline = fs
  .createReadStream('sample.json')
  .pipe(parser.asStream())
  .pipe(pick.asStream({filter: 'data'}));
```

### `withParser()`

`withParser()` takes one argument:

- `options` — combined [Parser](Parser#options) and filter options. Passed to both the parser and `pick()`.

Returns a Duplex stream (text-mode writable, object-mode readable) wrapping a `parser() + pick()` pipeline via [stream-chain](https://www.npmjs.com/package/stream-chain).

Built with the [withParser()](<withParser()>) utility.

```js
import {pick} from 'stream-json/filters/pick.js';
import fs from 'node:fs';

const pipeline = fs.createReadStream('sample.json').pipe(pick.withParserAsStream({filter: 'data'}));

let objectCounter = 0;
pipeline.on('data', data => data.name === 'startObject' && ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

# End the pipeline after the first match

With `once: true`, `pick` returns [stop](https://github.com/uhop/stream-chain/wiki/defs#stop) on the first token after its selection. The stop ends the pipeline. The stages after `pick` are flushed, so a streamer or an assembler receives the whole selected value. The stages before `pick` in the same pipeline get no more input. Use it when the value you need occurs once, or when you need only its first occurrence, like the metadata at the start of a database dump:

```js
import {parseFile} from 'stream-json/file/parser.js';
import {pick} from 'stream-json/filters/pick.js';
import {streamValues} from 'stream-json/streamers/stream-values.js';
import {pipe} from 'stream-chain/utils/pipe.js';
import {drain} from 'stream-chain/utils/drain.js';

// {"meta": {...}, "rows": [...]}: the file is read and parsed up to the end of "meta"
const run = pipe(parseFile(), pick({filter: 'meta', once: true}), streamValues(), ({value}) => console.log(value));
await drain(run('dump.json'));
```

The rest of the input isn't parsed, so a syntax error after the selection isn't reported.

Only the stages in the same pipeline as `pick` stop. A parser that runs as its own stream, as in `parser.asStream()` piped into `pick.asStream()`, parses the input to its end. To skip the parsing, put the parser in the same pipeline: use `parseFile()`, `pick.withParser()`, or `parser()` and `pick()` in one `chain()`. To check the whole document, keep the parser in its own stream, or leave out `once`.

How the run ends depends on what drives the pipeline:

- `chain()` on Node and on Web, `pick.withParserAsStream()`, and `pick.withParserAsWebStream()` end their output normally. On Node, `chain()` reads the rest of its input stream and drops it.
- `pipeline()` from `stream/promises` resolves with a `Writable` destination. With an async generator function as its last step, it rejects with an `AbortError` after the values before the stop are delivered. For more information, see [chain()](<https://github.com/uhop/stream-chain/wiki/chain()#returned-value-chainstop>) in the stream-chain wiki.
- `drain()` of a `pipe()` run resolves. A `for await` loop over a `pipe()` run or a `gen()` pipeline receives the `Stop` exception. To recognize it, use [isStop()](https://github.com/uhop/stream-chain/wiki/defs#isstoperror).

# Web Streams

`pick` ships in two substrate-specific entries with the same factory shape:

- **Node** — `stream-json/filters/pick.js`. Has `asStream`, `asWebStream`, `withParser`, `withParserAsStream`, `withParserAsWebStream`.
- **Web** — `stream-json/web/filters/pick.js`. Has `asWebStream`, `withParser`, `withParserAsWebStream`. Pulls in no Node-stream imports.

Both factories return the same flushable, so `chain` on either substrate auto-wraps it. Use `chain` from `stream-chain` on Node and from `stream-chain/web` on Web.

```js
// Web
import {chain} from 'stream-chain/web';
import {parser} from 'stream-json/web/parser.js';
import {pick} from 'stream-json/web/filters/pick.js';
import {streamArray} from 'stream-json/web/streamers/stream-array.js';

const pipeline = chain([source, parser.asWebStream(), pick({filter: 'data'}), streamArray()]);
for await (const item of pipeline.readable) console.log(item);
```

Or the parser-included shortcut:

```js
const {readable, writable} = pick.withParserAsWebStream({filter: 'data'});
sourceReadable.pipeTo(writable);
for await (const tok of readable) console.log(tok);
```
