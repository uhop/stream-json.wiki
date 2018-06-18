`withParser()` is a helper, which creates a stream instance using a factory function, a [Parser](Parser) instance, and pipes its output into the created stream.

This utility is exposed as a static method on most streams provided by `stream-json`.

# Introduction

```js
const withParser = require('stream-json/utils/withParser');
const {pick} = require('stream-json/filters/pick');
const fs = stream('fs');

const pipeline = fs.createReadStream('sample.json')
  .pipe(withParser(pick, {filter: 'data'}));

pipeline.on('data', data => console.log(data));
```

# API

`withParser()` takes two arguments:

* `fn` is a factory function, which takes an options object and returns a stream in [object mode](https://nodejs.org/api/stream.html#stream_object_mode).
* `options` is an object described in [Parser's options](Parser#constructoroptions). It is used to initialize **both** streams (a `Parser` instance and a stream returned by `fn()`).

It returns a stream produced by [stream-chain](https://www.npmjs.com/package/stream-chain), which wraps the pipeline. The most important utility of `withParser()` is that it correctly sets object modes of the returned stream: object mode for the [Readable](https://nodejs.org/api/stream.html#stream_readable_streams) part and text mode for the [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) part.

The whole implementation of `withParser()` is very simple:

```js
const Chain = require('stream-chain');
const Parser = require('../Parser');

const withParser = (fn, options) =>
  new Chain([new Parser(options), fn(options)],
    Object.assign({}, options, {writableObjectMode: false, readableObjectMode: true}));
```