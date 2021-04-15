`StreamValues` assumes that a token stream represents subsequent values and stream them out one by one.

```js
1 "a" [] {} true
// StreamValues will produce an object stream:
{key: 0, value: 1}
{key: 1, value: 'a'}
{key: 2, value: []}
{key: 3, value: {}}
{key: 4, value: true}
```

`StreamValues` is a usual companion for [Pick](Pick), which streams selected subobjects individually.

As every streamer, it assumes that individual objects can fit in memory, but the whole file, or any other source, should be streamed.

# Introduction

The prelude: 

```js
const StreamValues = require('stream-json/streamers/StreamValues');
const fs = require('fs');
```

Take a JSON streaming pipeline and pipe it into the parser: 

```js
const pipeline = fs.createReadStream('sample.json')
  .pipe(StreamValues.withParser());

pipeline.on('data', data => console.log(data));
```

Alternatively, first create the streaming pipeline and then pipe JSON messages into it: 

```js
const q = StreamValues.withParser();
q.on('data', (data) => console.log(data));
fs.createReadStream('sample_a.json').pipe(q);
```



# API

Being based on [StreamBase](StreamBase), `StreamValues` has no special API.

## Static methods and properties

### `streamValues(options)` and `make(options)`

`make()` and `streamValues()` are two aliases of the factory function. It takes options described above, and return a new instance of `StreamValues`. `streamValues()` helps to reduce a boilerplate when creating data processing pipelines:

```js
const {chain}  = require('stream-chain');
const {parser} = require('stream-json');
const {streamValues} = require('stream-json/streamers/StreamValues');

const fs = require('fs');

const pipeline = chain([
  fs.createReadStream('sample.json'),
  parser(),
  streamValues()
]);

let objectCounter = 0;
pipeline.on('data', () => ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

### `make.Constructor`

Constructor property of `make()` (and `streamValues()`) is set to `StreamValues`. It can be used for indirect creating of streamers or metaprogramming if needed.

### `withParser()`

`withParser()` takes one argument:

* `options` is an object described in [Parser's options](Parser#constructoroptions). It is used to initialize **both** streams (a `Parser` instance and a stream returned by `make()`).
  * `jsonStreaming` is always set to `true` because otherwise, it doesn't make sense to stream just one object.

It returns a stream produced by [stream-chain](https://www.npmjs.com/package/stream-chain), which wraps the pipeline. The most important utility of `withParser()` is that it correctly sets object modes of the returned stream: object mode for the [Readable](https://nodejs.org/api/stream.html#stream_readable_streams) part and text mode for the [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) part.

This static method is created using [withParser()](withParser()) utility. It simplifies a case when a stream should be immediately preceded by a parser.

```js
const StreamValues = require('stream-json/streamers/StreamValues');
const fs = require('fs');

const pipeline = fs.createReadStream('sample.json')
  .pipe(StreamValues.withParser());

let objectCounter = 0;
pipeline.on('data', () => ++objectCounter);
pipeline.on('end', console.log(`Found ${objectCounter} objects.`));
```