**Signature:** `tokens` → a JavaScript value — not a stream; a class driven token by token

`Assembler` receives a token stream and assembles JavaScript objects. It is used as a building block for streamers.

It reads only packed tokens (`keyValue`, `stringValue`, `numberValue`); streamed chunks (`startXXX`, `stringChunk`, `numberChunk`, `endXXX`) are ignored, so the upstream parser must pack keys, strings, and numbers &mdash; its default. It materializes exactly as `JSON.parse` does: a `__proto__` key becomes an own property of the object; the object's prototype is never touched.

# Introduction

```js
import chain from 'stream-chain';
import {parser} from 'stream-json/parser.js';
import Assembler from 'stream-json/assembler.js';

import fs from 'node:fs';
import zlib from 'node:zlib';

const pipeline = chain([fs.createReadStream('data.json.gz'), zlib.createGunzip(), parser()]);

Assembler.connectTo(pipeline, {onDone: asm => console.log(asm.current)});
```

# API

`Assembler` is **not** a stream. It is a plain class that interprets a token stream and reconstructs JavaScript objects. In 3.x it no longer extends `EventEmitter` — see [Migrating from 2.x to 3.x](Migrating-from-2.x-to-3.x). Per-value completions are surfaced via the `onDone(asm)` callback option (or `asm.onDone(fn)` after construction).

Used internally by all streamers (via `StreamBase`) and available for direct use.

`Assembler` applies no backpressure: `connectTo` consumes tokens as fast as the source emits them, and `onDone` is called synchronously. When per-value processing is asynchronous, don't buffer from the callback — use a streamer ([streamValues](StreamValues) and friends), which wraps this same assembly into a proper stream stage that participates in the pipeline's backpressure, or drive the `for await` loop below, which paces consumption by your loop body.

## `constructor(options)`

`Assembler` supports the following options:

- _(since 1.5.0)_ `reviver` is an optional function compatible with the [`JSON.parse()` reviver](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse): `reviver(key, value)`.
  - `this` is the containing object (for root values it is `{'': value}`). After all properties are revived, the root value itself is passed to the reviver with key `''`.
  - **Note:** unlike `JSON.parse`, `this` is a _partially_ assembled object containing only the properties seen so far, not the fully assembled result. This is intentional for streaming performance.
- _(since 1.7.3)_ `numberAsString` is an optional boolean value. If it is truthy, all numbers are not parsed and returned as strings. Otherwise, they are parsed with `parseFloat()` as per the standard. Default: `false`.
  - This is a provision to handle large numbers, like `BigInt`. They can be resurrected using the `reviver` described above.
- _(since 3.0)_ `onDone` is an optional function called as `onDone(asm)` each time a top-level value is fully assembled. Replaces the 2.x `'done'` event.

## Public properties

### `current`

The current object is being assembled. If it is an array, new subobjects will be added to it. If it is an object, new properties will be added to it. Otherwise, it can be one of these: a string, a number, `null`, `true`, `false`.

### `key`

A string for a property key, or `null`, if unused. This variable is used to keep a property name until a corresponding subobject is assembled.

### `stack`

An array of parent objects for an object in `current`. This array is used as a stack. Even values correspond to parent objects, while odd values contain a property key or `null`.

Essentially, when a new object comes in the current values of `current` and `key` are pushed on `stack` and reinitialized. When `current` is fully assembled, it is placed in its parent object possibly using `key`, and old values of `current` and `key` are restored from `stack`.

### `done`

A boolean flag. It indicates that the current object is fully assembled. When this flag flips to `true`, the `onDone(asm)` callback fires (if one was configured).

In the case of a stream of multiple JSON objects, `done` can be flipped to `true` multiple times.

### `get depth()`

This getter returns the current object depth. It is 0 for top-level objects.

For example, for `[{a: 1}]` when assembling `1`, the depth will be 2.

### `get path()`

This getter calculates and returns an array similar to [FilterBase](FilterBase)'s `stack`.

For example, for `[{a: 1}]` when assembling `1`, the path will be `[0, 'a']`.

## Public methods

### `consume(chunk)`

This is a helper method, which encapsulates a common pattern used to consume a token. It returns the instance for possible chaining.

The whole implementation is very simple:

```js
consume(chunk) {
  this[chunk.name] && this[chunk.name](chunk.value);
  return this;
}
```

This fragment relies on the fact that `Assembler` provides methods named as tokens. Not all tokens can be defined.

### `connectTo(stream)`

This method attaches to a token stream and runs the `consume()` cycle per token. After consuming a token, if `done` is `true`, the configured `onDone(asm)` callback fires. Returns the instance for chaining.

`connectTo` is substrate-aware: pass either a Node [Readable](https://nodejs.org/api/stream.html#class-streamreadable) or a Web [ReadableStream](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream). The method detects which one by feature-probing `typeof stream.getReader === 'function'` and either pumps via `getReader()` (Web) or attaches a `'data'` listener (Node). Same `onDone` semantics on both substrates.

```js
// Node
const asm = new Assembler({onDone: asm => console.log(asm.current)});
asm.connectTo(nodePipeline);

// Web
const {readable, writable} = parser.asWebStream();
sourceReadable.pipeTo(writable);
Assembler.connectTo(readable, {onDone: asm => console.log(asm.current)});
```

On the Web branch, `connectTo` returns `this` immediately while the async pump runs in the background. Drive completion via the `onDone` callback rather than the return value.

#### Zero-allocation alternative for hot paths

For high-throughput streams, `connectTo` carries an async closure per call. The `consume(chunk)` method already accepts one token at a time, so a manual `for await` loop is strictly cheaper and exposes errors directly:

```js
import Assembler from 'stream-json/assembler.js';
import {parser} from 'stream-json/web/parser.js';

const {readable, writable} = parser.asWebStream();
sourceReadable.pipeTo(writable);

const asm = new Assembler();
const results = [];
for await (const tok of readable) {
  asm.consume(tok);
  if (asm.done) results.push(asm.current);
}
```

The same form works on Node since Node Readables are async-iterables — replace `parser.asWebStream()` with `parser.asStream()` and use the Node pipeline directly:

```js
for await (const tok of nodePipeline) {
  asm.consume(tok);
  if (asm.done) results.push(asm.current);
}
```

Use `connectTo` for one-shot wiring ergonomics; use the `for await` form for tight inner loops.

### `onDone(fn)`

Sets or clears the per-value callback. Pass `null` to clear. Returns the instance for chaining.

```js
const asm = Assembler.connectTo(pipeline);
asm.onDone(asm => console.log(asm.current));
```

### `dropToLevel(level)`

This method discards subobjects until we hit a depth indicated by `level`. It is assumed that the current depth is higher than the requested level. Otherwise, no actions are performed. It returns the instance for possible chaining.

### Token names

`Assembler` can define some token names as method names to handle corresponding tokens. The common cycle is defined in `consume()`:

```js
asm[chunk.name] && asm[chunk.name](chunk.value);
```

## Static methods and properties

### `connectTo(stream [, options])`

This static method creates an `Assembler` instance, connects it to a token stream, and returns the instance.

```js
Assembler.connectTo(pipeline, {onDone: asm => console.log(asm.current)});
```

The whole implementation is very simple:

```js
static connectTo(stream, options) {
  return new Assembler(options).connectTo(stream);
}
```
