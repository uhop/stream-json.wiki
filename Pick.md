`Pick` is a token item filter based on [FilterBase](FilterBase). It selects objects from a stream ignoring the rest. Its filter is not called for subobjects of selected objects.

Unless `Pick` selects just one object, it produces a stream of objects similar to [JSON Streaming](https://en.wikipedia.org/wiki/JSON_Streaming) supported by [Parser](Parser). Usually, the result is piped through [StreamValues](StreamValues). Other streamers could be unsuitable.

# Introduction

```js
const {pick} = require('stream-json/filters/pick.js');
const {streamArray} = require('stream-json/streamers/stream-array.js');
const {chain} = require('stream-chain');
const fs = require('fs');

// our data stream:
// {total: 123456789, meta: {...}, data: [...]}
// we are interested in 'data'

const pipeline = chain([fs.createReadStream('sample.json'), pick.withParser({filter: 'data'}), streamArray()]);

pipeline.on('data', data => console.log(data));
```

More complex example:

```js
const {pick} = require('stream-json/filters/pick.js');
const {parser} = require('stream-json/parser.js');
const {streamValues} = require('stream-json/streamers/stream-values.js');

// our data stream: array of objects,
// each object looks like that:
// {total: 123456789, meta: {...}, data: [...]}
// we want the content of all 'data' subobjects

const pipeline = chain([fs.createReadStream('sample.json'), parser(), pick({filter: /^\d+\.data\.\d+/}), streamValues()]);

pipeline.on('data', data => console.log(data));
```

# API

`Pick` has no special API. Based on `FilterBase` it uses the following options:

- `filter`
  - If it returns a truthy value, the current object is streamed out with all its possible subobjects.
  - It is called only for the following tokens: `startObject`, `startArray`, `startString`, `startNumber`, `stringValue`, `numberValue`, `nullValue`, `trueValue`, `falseValue`.
- `pathSeparator`
- `once`

See their definitions in [FilterBase](FilterBase).

## Static methods and properties

### `pick(options)` and `make(options)`

`pick()` is the factory function. It takes options described above and returns a filter function for use in `chain()`:

```js
const {chain} = require('stream-chain');
const {parser} = require('stream-json/parser.js');
const {pick} = require('stream-json/filters/pick.js');

const fs = require('fs');

const pipeline = chain([fs.createReadStream('sample.json'), parser(), pick({filter: 'data'})]);

let objectCounter = 0;
pipeline.on('data', data => data.name === 'startObject' && ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```

### `withParser()`

`withParser()` takes one argument:

- `options` is an object described in [Parser's options](Parser#constructoroptions). It is used to initialize **both** streams (a `Parser` instance and a stream returned by `make()`).

It returns a stream produced by [stream-chain](https://www.npmjs.com/package/stream-chain), which wraps the pipeline. The most important utility of `withParser()` is that it correctly sets object modes of the returned stream: object mode for the [Readable](https://nodejs.org/api/stream.html#stream_readable_streams) part and text mode for the [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) part.

This static method is created using [withParser()](<withParser()>) utility. It simplifies a case when a stream should be immediately preceded by a parser.

```js
const {pick} = require('stream-json/filters/pick.js');
const fs = require('fs');

const pipeline = fs.createReadStream('sample.json').pipe(pick.withParserAsStream({filter: 'data'}));

let objectCounter = 0;
pipeline.on('data', data => data.name === 'startObject' && ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```
