`Emitter` is a [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) stream operating in [object mode](https://nodejs.org/api/stream.html#stream_object_mode). It consumes a token stream and emits tokens as events on itself. It is a Writable stream alternative to [emit()](<emit()>).

# Introduction

```js
const Emitter = require('stream-json/emitter.js');

const emitter = Emitter.make();

chain([fs.createReadStream('data.json'), parser(), emitter]);

let counter = 0;
emitter.on('startObject', () => ++counter);
emitter.on('finish', () => console.log(counter, 'objects'));
```

# API

`Emitter` has no special API. It emits events with names corresponding to token names with corresponding values. See the definition of [stream of tokens](Parser#stream-of-tokens) for details.

`Emitter` is based on [Writable](https://nodejs.org/api/stream.html#stream_writable_streams).

The whole implementation of `Emitter` is very simple:

```js
class Emitter extends Writable {
  constructor(options) {
    super(Object.assign({}, options, {objectMode: true}));
  }
  _write(chunk, encoding, callback) {
    this.emit(chunk.name, chunk.value);
    callback(null);
  }
}
```

## `constructor(options)`

`options` is an optional object described in details in [node.js' Stream documentation](http://nodejs.org/api/stream.html). It is passed directly to its parent. No custom options are used.

## Static methods and properties

### `emitter(options)` and `make(options)`

`make()` and `emitter()` are two aliases of the factory function. They take options described above and return a new `Emitter` instance:

```js
const {chain} = require('stream-chain');
const {parser} = require('stream-json/parser.js');
const Emitter = require('stream-json/emitter.js');

const fs = require('fs');

const e = Emitter.make();
const pipeline = chain([fs.createReadStream('sample.json'), parser(), e]);

let objectCounter = 0;
e.on('startObject', () => ++objectCounter);
e.on('finish', () => console.log(`Found ${objectCounter} objects.`));
```
