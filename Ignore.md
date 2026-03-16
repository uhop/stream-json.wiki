`Ignore` removes matching subobjects from a token stream entirely. It is a convenience wrapper around [Replace](Replace) with an empty replacement.

# Introduction

```js
const {ignore} = require('stream-json/filters/ignore.js');
const {parser} = require('stream-json/parser.js');
const {streamArray} = require('stream-json/streamers/stream-array.js');

const pipeline = chain([
  fs.createReadStream('sample.json'),
  parser(), // packs keys by default, otherwise {packKeys: true}
  ignore({filter: /\bmeta\b/i}),
  streamArray()
]);

pipeline.on('data', data => console.log(data));
```

The upstream must produce packed keys (`keyValue` tokens) for this filter to work.

# API

`ignore` is built on `replace` with an empty replacement. See [Replace](Replace) for details.

Options:

- `filter`
  - If it returns a truthy value, the current object is removed completely with all its possible subobjects.
  - It is called only for the following tokens: `startObject`, `startArray`, `startString`, `startNumber`, `stringValue`, `numberValue`, `nullValue`, `trueValue`, `falseValue`.
- `pathSeparator`
- `once`

## Static methods and properties

Same as [Replace](Replace):

- `ignore(options)` — factory function returning a filter for use in `chain()`.
- `ignore.withParser(options)` — creates a `parser() + ignore()` pipeline.
- `ignore.withParserAsStream(options)` — same, wrapped as a Duplex stream.
