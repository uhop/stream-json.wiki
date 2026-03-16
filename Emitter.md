`Emitter` is a [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) stream operating in [object mode](https://nodejs.org/api/stream.html#stream_object_mode). It consumes a token stream and emits tokens as events on itself. It is a Writable stream alternative to [emit()](<emit()>).

# Introduction

```js
const emitter = require('stream-json/emitter.js');

const e = emitter();

chain([fs.createReadStream('data.json'), parser(), e]);

let counter = 0;
e.on('startObject', () => ++counter);
e.on('finish', () => console.log(counter, 'objects'));
```

# API

`Emitter` has no special API. It emits events with names corresponding to token names with corresponding values. See the definition of [stream of tokens](Parser#stream-of-tokens) for details.

`Emitter` is based on [Writable](https://nodejs.org/api/stream.html#stream_writable_streams).

The whole implementation of `Emitter` is very simple:

```js
const emitter = options => {
  const stream = new Writable({
    ...options,
    objectMode: true,
    write(chunk, _, callback) {
      stream.emit(chunk.name, chunk.value);
      callback(null);
    }
  });
  return stream;
};
```

## `emitter(options)`

`options` is an optional object described in details in [node.js' Stream documentation](http://nodejs.org/api/stream.html). It is passed to the `Writable` constructor. No custom options are used.

Returns a new `Writable` stream.

## Static methods and properties

### `emitter.emitter(options)`

Alias of the factory function.

### `emitter.asStream(options)`

Same as `emitter(options)` — since `emitter` already returns a stream, this is an identity alias for API consistency.

```js
const {chain} = require('stream-chain');
const {parser} = require('stream-json/parser.js');
const emitter = require('stream-json/emitter.js');

const fs = require('fs');

const e = emitter();
const pipeline = chain([fs.createReadStream('sample.json'), parser(), e]);

let objectCounter = 0;
e.on('startObject', () => ++objectCounter);
e.on('finish', () => console.log(`Found ${objectCounter} objects.`));
```
