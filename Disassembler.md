**Signature:** values → `tokens`

`Disassembler` receives a stream of JavaScript objects and produces a token stream.

# Introduction

```js
import chain from 'stream-chain';

import {disassembler} from 'stream-json/disassembler.js';
import {pick} from 'stream-json/filters/pick.js';
import {ignore} from 'stream-json/filters/ignore.js';
import {streamValues} from 'stream-json/streamers/stream-values.js';

const pipeline = chain([readObjectFromDatabase(), disassembler(), pick({filter: 'content'}), ignore({filter: /\b_/}), streamValues()]);
```

In this example, we read objects from a database, convert them to a stream of tokens, pick only values of top-level property `content`, remove all properties that start with `_` (underscore), and assemble them back into a stream of objects.

_(Since 1.5.0)_ `Disassembler` supports logic defined by [JSON.stringify()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify): skipping non-JSON properties or replacing them with `null` when appropriate, supporting `toJSON()` method, and `replacer`.

`bigint` values become number tokens carrying all their digits. JSON puts no bound on a number's magnitude or precision, so where `JSON.stringify()` throws on a `bigint`, `Disassembler` emits a valid number. On the way back, [Parser](Parser) keeps numbers as text and [Assembler](Assembler)'s `numberAsString` option preserves them past the `Number` range.

Boxed primitives, such as `new Number(1)`, stay objects. Where `JSON.stringify()` unwraps them, `Disassembler` turns `{a: new Number(1)}` into `{"a": {}}`. `JSON.parse()` and this library's assemblers don't create boxed values, and a check on every value slows down pipelines that don't need it. If your data has them, unwrap them with a `replacer`:

```js
disassembler({
  replacer: (key, value) => (value instanceof Number || value instanceof String || value instanceof Boolean ? value.valueOf() : value)
});
```

# API

`disassembler()` returns a function for use in a `chain()` pipeline. `disassembler.asStream()` wraps it as a `Duplex` stream. It operates in [object mode](http://nodejs.org/api/stream.html#stream_object_mode) and is modeled on [Parser](Parser).

## `disassembler(options)`

Like `Parser`, it supports all [packing](Parser#packing-options) and [streaming](Parser#streaming-options) options described in [Parser](Parser#parseroptions).

Additionally, it supports the following options:

- _(since 1.5.0)_ `replacer` can be one of two optional objects:
  - It can be a function, which takes two parameters and returns a value.
  - It can be an array of strings or numbers to define a whitelist for object properties. As in `JSON.stringify()`, the keys are written in the array's order, and each is read like any property, so an inherited one counts.
  - See [JSON.stringify()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) for more details.

## Static methods and properties

### `disassembler.asStream(options)`

Wraps the disassembler as a `Duplex` stream:

```js
import {disassembler} from 'stream-json/disassembler.js';

import {Readable} from 'node:stream';
import chain from 'stream-chain';

const pipeline = chain([
  new Readable({
    objectMode: true,
    read(size) {
      database.readNext().then(data => this.push(data));
    }
  }),
  disassembler()
]);
```

# Web Streams

`disassembler` ships in two substrate-specific entries with the same factory shape:

- **Node** — `stream-json/disassembler.js`. Has `asStream` (Node Duplex) and `asWebStream` (Web `{readable, writable}` pair).
- **Web** — `stream-json/web/disassembler.js`. Has `asWebStream` only. Pulls in no Node-stream imports.

Both factories return the same generator pipeline, so `chain` on either substrate auto-wraps it. Use `chain` from `stream-chain` on Node and from `stream-chain/web` on Web.

```js
// Web
import {chain} from 'stream-chain/web';
import {disassembler} from 'stream-json/web/disassembler.js';
import {stringer} from 'stream-json/web/stringer.js';

const pipeline = chain([objectSource, disassembler(), stringer()]);
for await (const chunk of pipeline.readable) console.log(chunk);
```

# Notes

`Disassembler` cannot accept top-level `null` due to restrictions of Node's stream system.
