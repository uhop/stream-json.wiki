`Emitter` is a [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) stream operating in [object mode](https://nodejs.org/api/stream.html#stream_object_mode). It consumes a token stream and emits tokens as events on itself. Essentially it is an object version of [emit()](emit()).

# Introduction

```js
const Emitter = require('stream-json/Emitter');

const emitter = new Emitter();

chain([
  fs.createReadStream('data.json'),
  parser(),
  emitter
]);

let counter = 0;
emitter.on('startObject', () => ++counter);
emitter.on('finish', () => console.log(counter, 'objects'));
```

# API

`Emitter` has no special API. It emits events with names corresponding to token names with corresponding values. See the definition of [stearm of tokens](Parser#stream-of-tokens) for details.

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

`make()` and `emitter()` are two aliases of the factory function. It takes options described above, and return a new instance of `Emitter`. `emitter()` helps to reduce a boilerplate when creating data processing pipelines:

```js
const {chain}  = require('stream-chain');
const {parser} = require('stream-json/Parser');
const {emitter} = require('stream-json/Emitter');

const fs = require('fs');

const pipeline = chain([
  fs.createReadStream('sample.json'),
  parser(),
  emitter()
]);

let objectCounter = 0;
pipeline.output.on('startObject', () => ++objectCounter);
pipeline.output.on('end', console.log(`Found ${objectCounter} objects.`));
```

### `make.Constructor`

Constructor property of `make()` (and `emitter()`) is set to `Emitter`. It can be used for indirect creating of emitters or metaprogramming if needed.

### `withParser()`

`withParser()` takes one argument:

* `options` is an object described in [Parser's options](Parser#constructoroptions). It is used to initialize **both** streams (a `Parser` instance and a stream returned by `make()`).

It returns a stream produced by [stream-chain](https://www.npmjs.com/package/stream-chain), which wraps the pipeline. The most important utility of `withParser()` is that it correctly sets object modes of the returned stream: object mode for the [Readable](https://nodejs.org/api/stream.html#stream_readable_streams) part and text mode for the [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) part.

This static method is created using [withParser()](withParser()) utility. It simplifies a case when a stream should be immediately preceded by a parser.

```js
const Emitter = require('stream-json/Emitter');
const fs = require('fs');

const pipeline = fs.createReadStream('sample.json')
  .pipe(Emitter.withParser());

let objectCounter = 0;
pipeline.on('startObject', () => ++objectCounter);
pipeline.on('end', console.log(`Found ${objectCounter} objects.`));
```