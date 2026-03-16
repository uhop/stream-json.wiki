The main module returns a factory function that creates a parser stream decorated with [emit()](<emit()>).

# Introduction

```js
const makeParser = require('stream-json');
const fs = require('fs');

const pipeline = fs.createReadStream('sample.json').pipe(makeParser());

let objectCounter = 0;
pipeline.on('startObject', () => ++objectCounter);
pipeline.on('end', console.log(`Found ${objectCounter} objects.`));
```

# API

The returned factory function takes one optional argument: [options](Parser#constructoroptions), and returns a `Duplex` parser stream decorated with `emit()`.

```js
const make = options => emit(parser.asStream(options));
```

## Static methods and properties

### `parser`

Re-exports the [parser](Parser) factory. Streams created with `parser()` or `parser.asStream()` are **not** decorated by [emit()](<emit()>), which avoids the event overhead.

```js
const {parser} = require('stream-json');
const fs = require('fs');

const pipeline = fs.createReadStream('sample.json').pipe(parser.asStream());

let objectCounter = 0;
pipeline.on('data', data => data.name === 'startObject' && ++objectCounter);
pipeline.on('end', () => console.log(`Found ${objectCounter} objects.`));
```
