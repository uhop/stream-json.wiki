*(Since 1.6.0)* This is a convenience component for parsing large [JSONL](http://jsonlines.org/) (AKA [NDJSON](http://ndjson.org/)) files. It is a [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream, which consumes text and produces a stream of JavaScript objects. It is always the first in a pipe chain being directly fed with text from a file, a socket, the standard input, or any other text stream.

Its `Writable` part operates in a buffer/text mode, while its `Readable` part operates in an [objectMode](http://nodejs.org/api/stream.html#stream_object_mode).

Functionally, `json/Parser` replaces a combination of [Parser](Parser) with `jsonStreaming` set to `true`, which immediately follows by [StreamValues](StreamValues). The only reason for its existence is improved performance.

Just like `StreamValues` it produces a stream of objects like that:

`StreamValues` assumes that a token stream represents subsequent values and streams them out one by one.

```js
// From JSONL:
// 1
// "a"
// []
// {}
// true
// It produces:
{key: 0, value: 1}
{key: 1, value: 'a'}
{key: 2, value: []}
{key: 3, value: {}}
{key: 4, value: true}
```

# Introduction

The simple example (streaming from a file):

```js
const {parser: jsonlParser} = require('stream-json/jsonl/Parser');

const fs = require('fs');

const pipeline = fs.createReadStream('sample.json').pipe(jsonlParser());

let objectCounter = 0;
pipeline.on('data', data => data.name === 'startObject' && ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

The alternative example:

```js
const JsonlParser = require('stream-json/jsonl/Parser');
const fs = require('fs');

const jsonlParser = new JsonlParser();

const pipeline = fs.createReadStream('sample.json').pipe(jsonlParser);

let objectCounter = 0;
pipeline.on('data', data => data.name === 'startObject' && ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

Both of them are functionally equivalent to:

```js
const {parser} = require('stream-json/Parser');
const {streamValues} = require('stream-json/streamers/StreamValues');
const fs = require('fs');

const pipeline = fs.createReadStream('sample.json')
  .pipe(parser({jsonStreaming: true})
  .pipe(streamValues());

let objectCounter = 0;
pipeline.on('data', data => data.name === 'startObject' && ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

# API

The module returns the constructor of `jsonl/Parser`. Being a stream `jsonl/Parser` doesn't have any special interfaces. The only thing required is to configure it during construction.

In many real cases, while files are huge, individual data items can fit in memory. It is better to work with them as a whole, so they can be inspected. `jsonl/Parser` leverages [JSONL](http://jsonlines.org/) format and returns a stream of JavaScript objects exactly like [StreamValues](./StreamValues).

## `constructor(options)`

`options` is an optional object described in detail in [node.js' Stream documentation](http://nodejs.org/api/stream.html). Additionally, the following custom flags are recognized:

* `reviver` is an optional function, which takes two arguments and returns a value.
  * See [JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse) for more details.
* *(Since 1.7.2)* `checkErrors` is an optional boolean value. If it is truthy, every call to `JSON.parse()` is checked for an exception, which is passed to a callback. Otherwise, `JSON.parse()` errors are ignored for performance reasons. Default: `false`.
* *(Since 1.8.0)* `errorIndicator` is an optional value. If it is specified it supersedes `checkError`. When it is present, every call to `JSON.parse()` is checked for an exception and processed like that:
  * If `errorIndicator` is `undefined` the error is completely suppressed. No value is produced and the global `key` is not advanced.
  * If `errorIndicator` is a function, it is called with an error object. Its result is used this way:
    * If it is `undefined` &rArr; skip as above.
    * Any other value is returned as a `value`.
  * Any other value of `errorIndicator` is returned as a `value`.

  Default: none.

## Static methods and properties

### `parser(options)` and `make(options)`

`make()` and `parser()` are two aliases of the factory function. It takes `options` described above, and returns a new instance of `jsonl/Parser`. `parser()` helps to reduce a boilerplate when creating data processing pipelines:

```js
const {chain}  = require('stream-chain');
const {parser} = require('stream-json/jsonl/Parser');

const fs = require('fs');

const pipeline = chain([
  fs.createReadStream('sample.json'),
  parser()
]);

let objectCounter = 0;
pipeline.on('data', data => data.name === 'startObject' && ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

### `make.Constructor`

`Constructor` property of `make()` (and `parser()`) is set to `jsonl/Parser`. It can be used for the indirect creation of parsers or metaprogramming if needed.
