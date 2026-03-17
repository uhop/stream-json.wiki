`FlexAssembler` is like [Assembler](Assembler) but can substitute custom containers (Map, Set, custom classes) at specific paths. It falls back to plain `{}`/`[]` where no rule matches.

# Introduction

```js
const {chain} = require('stream-chain');
const {parser} = require('stream-json/parser.js');
const FlexAssembler = require('stream-json/utils/flex-assembler.js');

const fs = require('fs');
const zlib = require('zlib');

const pipeline = chain([fs.createReadStream('data.json.gz'), zlib.createGunzip(), parser()]);

const asm = FlexAssembler.connectTo(pipeline, {
  objectRules: [{filter: () => true, create: () => new Map(), add: (m, k, v) => m.set(k, v)}]
});
asm.on('done', asm => console.log(asm.current)); // Map
```

# API

`FlexAssembler` is **not** a stream. It is an [EventEmitter](https://nodejs.org/api/events.html#events_class_eventemitter) that interprets a token stream and reconstructs JavaScript objects using custom containers where rules match.

Same API surface as [Assembler](Assembler): `connectTo`, `tapChain`, `consume`, `dropToLevel`, `depth`, `path`, `done` event, etc.

## `constructor(options)`

`FlexAssembler` supports the following options:

- `objectRules` — array of rules for objects. See [Rules](#rules) below.
- `arrayRules` — array of rules for arrays. See [Rules](#rules) below.
- `pathSeparator` — separator for string and RegExp filters. Default: `'.'`.
- `reviver` — optional reviver function, same as [Assembler](Assembler). Composes with custom containers: the reviver transforms each value before the adder places it.
- `numberAsString` — if truthy, numbers are kept as strings. Default: `false`.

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

Attaches to a token stream. Emits `'done'` when a value is assembled. Returns the instance.

### `dropToLevel(level)`

Discards state down to the given depth. Returns the instance.

## Static methods

### `connectTo(stream [, options])`

Creates a `FlexAssembler`, connects it, and returns it.

### `flexAssembler(options)`

Factory function exported as a named export.

```js
const {flexAssembler} = require('stream-json/utils/flex-assembler.js');
const asm = flexAssembler({...});
```

## `tapChain`

A function for use in `chain()`:

```js
const {flexAssembler} = require('stream-json/utils/flex-assembler.js');
const {parser} = require('stream-json/parser.js');
const {chain} = require('stream-chain');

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
