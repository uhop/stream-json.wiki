**Signature:** `tokens` → a JavaScript value — not a stream; a class driven token by token

`FlexAssembler` is like [Assembler](Assembler) but can substitute custom containers (Map, Set, custom classes) at specific paths. It falls back to plain `{}`/`[]` where no rule matches.

Like `Assembler`, it reads only packed tokens (`keyValue`, `stringValue`, `numberValue`); the upstream parser must pack keys, strings, and numbers &mdash; its default. It materializes exactly as `JSON.parse` does: a `__proto__` key becomes an own property of the object; the object's prototype is never touched.

# Introduction

```js
import chain from 'stream-chain';
import {parser} from 'stream-json/parser.js';
import FlexAssembler from 'stream-json/utils/flex-assembler.js';

import fs from 'node:fs';
import zlib from 'node:zlib';

const pipeline = chain([fs.createReadStream('data.json.gz'), zlib.createGunzip(), parser()]);

FlexAssembler.connectTo(pipeline, {
  objectRules: [{filter: () => true, create: () => new Map(), add: (m, k, v) => m.set(k, v)}],
  onDone: asm => console.log(asm.current) // Map
});
```

# API

`FlexAssembler` is **not** a stream. It is a plain class that interprets a token stream and reconstructs JavaScript objects using custom containers where rules match. In 3.x it no longer extends `EventEmitter` — see [Migrating from 2.x to 3.x](Migrating-from-2.x-to-3.x). Per-value completions are surfaced via the `onDone(asm)` callback option (or `asm.onDone(fn)` after construction).

Same API surface as [Assembler](Assembler): `connectTo`, `tapChain`, `consume`, `dropToLevel`, `depth`, `path`, `onDone`, etc.

## `constructor(options)`

`FlexAssembler` supports the following options:

- `objectRules` — array of rules for objects. See [Rules](#rules) below.
- `arrayRules` — array of rules for arrays. See [Rules](#rules) below.
- `pathSeparator` — separator for string and RegExp filters. Default: `'.'`.
- `maxDepth` &mdash; the maximum JSON nesting depth when rules are configured. When a container of either kind (object or array) starts nested deeper than this, the assembler throws a `RangeError`. It guards against untrusted input with unbounded nesting. Without rules, nothing is matched and the limit never applies. Default: `1024`. Pass `Infinity` to remove the limit, and pass it to the [Parser](Parser) as well, which has its own `maxDepth`.
- `reviver` — optional reviver function, same as [Assembler](Assembler). Composes with custom containers: the reviver transforms each value before the adder places it. When it returns `undefined`, the value is dropped: a custom container doesn't receive it, and _(since 3.10.0)_ a plain array keeps an empty slot, as in `JSON.parse()`.
- `numberAsString` — if truthy, numbers are kept as strings. Default: `false`.
- _(since 3.0)_ `onDone` — optional function called as `onDone(asm)` each time a top-level value is fully assembled. Replaces the 2.x `'done'` event.

## Rules

Rules are objects with four properties: `filter`, `create`, `add`, and optionally `finalize`. There are separate rule arrays for objects and arrays because adder signatures differ.

The first matching rule wins. If no rule matches, standard `{}`/`[]` behavior is used.

### Object rules

```js
{
  filter,                                   // string | RegExp | (path => boolean)
  create: (path) => new Map(),              // called at startObject
  add: (container, key, value) => ...,      // called for each property
  finalize: (container) => container        // optional, called at endObject
}
```

### Array rules

```js
{
  filter,                                   // string | RegExp | (path => boolean)
  create: (path) => new Set(),              // called at startArray
  add: (container, value) => ...,           // called for each element
  finalize: (container) => container        // optional, called at endArray
}
```

### `filter`

Same format as [FilterBase](FilterBase)'s `filter` option:

- **String** — matches the path joined by `pathSeparator`. Uses prefix matching: `'data'` matches `data`, `data.inner`, etc.
- **RegExp** — tested against the joined path.
- **Function** — `(path) => boolean` where `path` is an array of string keys and numeric indices.

### `create(path)`

Called when entering a new object or array at a matching path. Receives the current path array. Returns the new container.

### `add`

Called for each value added to the container:

- **Object rules**: `add(container, key, value)` — `key` is a string.
- **Array rules**: `add(container, value)` — no key argument.

### `finalize(container)`

Optional. Called when the container is complete (`endObject`/`endArray`). The return value replaces the container. Use for freezing, validation, or conversion.

## Public properties

### `current`

The container currently being assembled.

### `key`

Current property key (string), or `null`.

### `done`

Boolean. `true` when a top-level value has been fully assembled.

### `get depth()`

Current nesting depth. 0 when idle.

### `get path()`

Current path as an array of string keys and numeric indices.

## Public methods

### `consume(chunk)`

Feeds a single token. Returns the instance for chaining.

### `connectTo(stream)`

Attaches to a token stream. Fires the configured `onDone(asm)` callback when a value is assembled. Returns the instance.

`connectTo` is substrate-aware — accepts either a Node [Readable](https://nodejs.org/api/stream.html#class-streamreadable) or a Web [ReadableStream](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream). Detection is by feature-probing `typeof stream.getReader === 'function'`; the Web branch pumps via `getReader()`, the Node branch attaches a `'data'` listener. See [Assembler](Assembler#connecttostream) for the equivalent Web example and the zero-allocation `for await` alternative (same `consume(chunk)` API).

### `onDone(fn)`

Sets or clears the per-value callback. Pass `null` to clear. Returns the instance for chaining.

### `dropToLevel(level)`

Discards state down to the given depth. Returns the instance.

## Static methods

### `connectTo(stream [, options])`

Creates a `FlexAssembler`, connects it, and returns it.

### `flexAssembler(options)`

Factory function exported as a named export.

```js
import {flexAssembler} from 'stream-json/utils/flex-assembler.js';
const asm = flexAssembler({...});
```

## `tapChain`

A function for use in `chain()`:

```js
import {flexAssembler} from 'stream-json/utils/flex-assembler.js';
import {parser} from 'stream-json/parser.js';
import chain from 'stream-chain';

const asm = flexAssembler({
  objectRules: [{filter: () => true, create: () => new Map(), add: (m, k, v) => m.set(k, v)}]
});

const pipeline = chain([fs.createReadStream('data.json'), parser(), asm.tapChain]);
pipeline.on('data', value => console.log(value)); // Map
```

# Examples

## All objects as Maps

```js
const asm = FlexAssembler.connectTo(pipeline, {
  objectRules: [{filter: () => true, create: () => new Map(), add: (m, k, v) => m.set(k, v)}]
});
```

## Arrays at a specific path as Sets

```js
const asm = FlexAssembler.connectTo(pipeline, {
  arrayRules: [{filter: 'data.tags', create: () => new Set(), add: (s, v) => s.add(v)}]
});
```

## Frozen objects

```js
const asm = FlexAssembler.connectTo(pipeline, {
  objectRules: [
    {
      filter: () => true,
      create: () => ({}),
      add: (o, k, v) => {
        o[k] = v;
      },
      finalize: o => Object.freeze(o)
    }
  ]
});
```

## Reviver + custom containers

```js
const asm = FlexAssembler.connectTo(pipeline, {
  objectRules: [{filter: () => true, create: () => new Map(), add: (m, k, v) => m.set(k, v)}],
  reviver: (key, value) => {
    if (/Date$/.test(key) && typeof value === 'string') return new Date(value);
    return value;
  }
});
```
