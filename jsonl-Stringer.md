_(Since 1.6.0)_ `jsonl/Stringer` is a [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream. It consumes a stream of JavaScript objects and converts it to a [JSONL](http://jsonlines.org/) (AKA [NDJSON](http://ndjson.org/)) file. It is very useful when you want to edit a stream with filters and custom code, and save it back to a file.

`jsonl/Stringer` has three major differences with [Stringer](Stringer):

- It consumes a stream of JavaScript objects, while `Stringer` consumes a stream of raw tokens.
- It produces a valid JSONL file, where all values are separated by newline symbols.
- It is faster.

# Introduction

```js
const JsonlStringer = require('stream-json/jsonl/stringer.js');
const JsonlParser = require('stream-json/jsonl/parser.js');
const {chain} = require('stream-chain');

const fs = require('fs');
const zlib = require('zlib');

chain([
  fs.createReadStream('data.jsonl.gz'),
  zlib.createGunzip(),
  JsonlParser.make(),
  // select only active values
  data => (data.value.active ? data.value : null),
  JsonlStringer.make(),
  zlib.createGzip(),
  fs.createWriteStream('edited.jsonl.gz')
]);
```

# API

`jsonl/Stringer` has no special API. It is based on [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) with its writable part operating in [object mode](https://nodejs.org/api/stream.html#stream_object_mode) and its readable part operating in text mode.

## `constructor(options)`

`options` is an optional object described in details in [node.js' Stream documentation](http://nodejs.org/api/stream.html). Additionally, the following optional custom flags are recognized:

`replacer` can be one of two optional objects:

- It can be a function, which takes two parameters and returns a value.
- It can be an array of strings or numbers to define a whitelist for object properties.
- See [JSON.stringify()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) for more details.

## Static methods and properties

### `stringer(options)` and `make(options)`

`make()` and `stringer()` are two aliases of the factory function. It takes options described above, and return a new instance of `jsonl/Stringer`. `stringer()` helps to reduce a boilerplate when creating data processing pipelines:

```js
const JsonlStringer = require('stream-json/jsonl/stringer.js');
const JsonlParser = require('stream-json/jsonl/parser.js');
const {chain} = require('stream-chain');

const fs = require('fs');

const pipeline = chain([fs.createReadStream('sample.jsonl'), JsonlParser.make(), data => data.value, JsonlStringer.make()]);
```

The code above roundtrips data from `sample.jsonl`.
