The main module returns a factory function, which produces instances of [Parser](Parser) decorated with [emit()](emit(stream)).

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

The returned factory function takes one optional argument: [options](Parser#constructoroptions), and returns a new instance of `Parser`.