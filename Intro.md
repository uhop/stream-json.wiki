<!-- markdownlint-disable first-line-heading -->

These are the [Concepts](Concepts) as runnable pipelines &mdash; the quickest way to see how `stream-json` feels. Each example is complete; drop it into an ESM module and adjust the paths. Install with `npm install --save stream-json` (it brings in [stream-chain](https://www.npmjs.com/package/stream-chain), which supplies `chain()`).

Pipelines are built with `chain()` from `stream-chain`: an array of stages &mdash; a source, a `parser()`, optional filters, a streamer, and your own functions &mdash; wired into one stream.

# Pick an array out of a big file

The everyday case. A JSON document is usually an envelope: some metadata plus the real payload under a property like `data`. [Pick](Pick) that property, [stream its elements](StreamArray) one at a time, and tally them &mdash; in constant memory, whatever the file size:

```js
import chain from 'stream-chain';
import {parser} from 'stream-json';
import {pick} from 'stream-json/filters/pick.js';
import {streamArray} from 'stream-json/streamers/stream-array.js';
import fs from 'node:fs';

// data.json: {"meta": {"version": 1}, "data": [{"department": "dev"}, {"department": "ops"}, {"department": "dev"}]}
const pipeline = chain([fs.createReadStream('data.json'), parser(), pick({filter: 'data'}), streamArray()]);

const byDepartment = {};
pipeline.on('data', ({value}) => {
  byDepartment[value.department] = (byDepartment[value.department] ?? 0) + 1;
});
pipeline.on('end', () => console.log(byDepartment));
// → { dev: 2, ops: 1 }
```

Each element arrives as `{key, value}`: `key` is the array index, `value` is the element. If the top level is already the array you want, drop the `pick`. For a big top-level _object_, use [streamObject](StreamObject) instead &mdash; it hands you `{key: propertyName, value}` per property.

# Straight from a file, without `createReadStream`

When the source is a local file, [parseFile](parseFile) reads and parses in one stage, so you can drop `createReadStream`. Drive the pipeline with `pipe` / `drain` (generic drivers from `stream-chain`) and a terminal function instead of event handlers &mdash; the same tally, read straight from the file:

```js
import {parseFile} from 'stream-json/file/parser.js';
import {pick} from 'stream-json/filters/pick.js';
import {streamArray} from 'stream-json/streamers/stream-array.js';
import {pipe} from 'stream-chain/utils/pipe.js';
import {drain} from 'stream-chain/utils/drain.js';

const byDepartment = {};
await drain(
  pipe(parseFile(), pick({filter: 'data'}), streamArray(), ({value}) => {
    byDepartment[value.department] = (byDepartment[value.department] ?? 0) + 1;
  })('data.json')
);
console.log(byDepartment);
// → { dev: 2, ops: 1 } — same data.json as above
```

`parseFile()` takes the path as the pipeline's input; the terminal function does the work; `drain` runs it to completion. It is also faster &mdash; the file edges fuse the whole pipeline into one pass (see [Performance](Performance)).

# JSON Streaming and JSONL

Several JSON values in one stream &mdash; concatenated, or one per line as JSONL. Turn on `jsonStreaming` and take each top-level value with [streamValues](StreamValues):

```js
import chain from 'stream-chain';
import {parser} from 'stream-json';
import {streamValues} from 'stream-json/streamers/stream-values.js';
import fs from 'node:fs';

// events.jsonl:
// {"type": "click", "x": 10}
// {"type": "keydown", "key": "a"}
const pipeline = chain([fs.createReadStream('events.jsonl'), parser({jsonStreaming: true}), streamValues()]);
pipeline.on('data', ({value}) => console.log(value));
// → { type: 'click', x: 10 }
// → { type: 'keydown', key: 'a' }
```

For strict line-delimited JSONL, a dedicated splitter is much faster than tokenizing &mdash; use [stream-chain's JSONL](https://github.com/uhop/stream-chain/wiki/jsonl) directly.

# The whole value, when it fits: `Assembler`

When the document (or a picked subobject) fits in memory, skip the streamer and rebuild it as one value with the [Assembler](Assembler) &mdash; a streaming `JSON.parse`:

```js
import chain from 'stream-chain';
import {parser} from 'stream-json';
import Assembler from 'stream-json/assembler.js';
import fs from 'node:fs';

// config.json: {"port": 8080, "verbose": true}
const pipeline = chain([fs.createReadStream('config.json'), parser()]);
Assembler.connectTo(pipeline, {onDone: asm => console.log(asm.current)});
// → { port: 8080, verbose: true }
```

`asm.current` is the finished object. [FlexAssembler](FlexAssembler) assembles into custom containers (a `Map` or `Set`) at chosen paths.

# Skip objects you don't want: `objectFilter`

Every streamer takes an `objectFilter`, checked _during_ assembly, so rejected objects are dropped before they are fully built. Keep only the orders:

```js
chain([
  fs.createReadStream('data.json'),
  parser(),
  pick({filter: 'data'}),
  streamArray({
    objectFilter: asm => (asm.current?.type === undefined ? undefined : asm.current.type === 'order')
  })
]);
```

Return `undefined` to stay undecided until the deciding field arrives, `false` to reject, `true` to accept. See [StreamBase](StreamBase).

# Edit a document and write it back

Read a huge file, drop a subobject, and write the rest back out &mdash; never holding the whole thing. With the [file edges](parseFile) at both ends it is one fused pass:

```js
import {parseFile} from 'stream-json/file/parser.js';
import {ignore} from 'stream-json/filters/ignore.js';
import {stringerToFile} from 'stream-json/file/stringer.js';
import {pipe} from 'stream-chain/utils/pipe.js';
import {drain} from 'stream-chain/utils/drain.js';

// data.json: {"meta": {"generated": "2026-01-01"}, "data": [1, 2, 3]}
await drain(pipe(parseFile(), ignore({filter: 'meta'}), stringerToFile('cleaned.json'))('data.json'));
// cleaned.json: {"data":[1,2,3]}
```

[Stringer](Stringer) turns the token stream back into JSON text; [Disassembler](Disassembler) goes the other way, turning JavaScript values into tokens to feed such a pipeline.

# Token events

Need a callback per token rather than assembled objects? [emit()](<emit()>) attaches token events to any pipeline:

```js
import chain from 'stream-chain';
import {parser} from 'stream-json';
import emit from 'stream-json/utils/emit.js';
import fs from 'node:fs';

// data.json: {"a": {"b": {"c": 1}}}
const pipeline = chain([fs.createReadStream('data.json'), parser()]);
emit(pipeline);

let depth = 0,
  max = 0;
pipeline.on('startObject', () => (max = Math.max(max, ++depth)));
pipeline.on('endObject', () => --depth);
pipeline.on('end', () => console.log('max nesting:', max));
// → max nesting: 3
```

[Emitter](Emitter) is the standalone-component version. For hot paths a terminal function is leaner than events.

# Where to go next

- **[Concepts](Concepts)** &mdash; the model these examples follow.
- **[Recipes](Recipes)** &mdash; task-oriented how-tos.
- **[Performance](Performance)** &mdash; keeping pipelines fast.
- Component reference: [Parser](Parser), [Pick](Pick), [StreamArray](StreamArray), [Assembler](Assembler), and the rest from [Home](Home).
