`Pick` is a token item filter based on [FilterBase](FilterBase). It selects objects from a stream ignoring the rest. Its filter is not called for subobjects of selected objects.

# Introduction

```js
const Pick = require('stream-json/filters/pick');
const {streamArray} = require('stream-json/streamers/StreamArray');
const {chain} = require('stream-chain');
const fs = require('fs');

// our data stream:
// {total: 123456789, meta: {...}, data: [...]}
// we are interested in 'data'

const pipeline = chain([
  fs.createReadStream('sample.json'),
  Pick.withParser({filter: 'data'}),
  streamArray()
]);

pipeline.on('data', data => console.log(data));
```

More complex example:

```js
const {pick} = require('stream-json/filters/pick');
const {parser} = require('stream-json/Parser');
const {streamJsonObjects} = require('stream-json/streamers/StreamJsonObjects');

// our data stream: array of objects,
// each object looks like that:
// {total: 123456789, meta: {...}, data: [...]}
// we want the content of all 'data' subobjects

const pipeline = chain([
  fs.createReadStream('sample.json'),
  parser(),
  pick({filter: /^\d+\.data\.\d+/}),
  streamJsonObject()
]);

pipeline.on('data', data => console.log(data));
```

# API

`Pick` has no special API. Based on `FilterBase` it uses following option properties:

* `filter`
  * If it is truthy, the current object is streamed out with all its possible subobjects.
* `pathSeparator`
* `once`

See their definition in [FilterBase](FilterBase).
