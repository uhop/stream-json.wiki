**Signature:** `text` &rarr; `{key, value}` items

`arraySplitter` streams the elements of a top-level JSON array straight from text, with no tokens in between. It finds where each element ends and calls `JSON.parse()` on that text:

```js
[1, "a", [], {}, true]
// arraySplitter will produce an object stream:
{key: 0, value: 1}
{key: 1, value: 'a'}
{key: 2, value: []}
{key: 3, value: {}}
{key: 4, value: true}
```

The items are the same as those of [Parser](Parser) + [StreamArray](StreamArray), and they arrive faster: see [Benchmarks](Benchmarks#array-splitter-vs-parser--streamarray). An element must fit in memory, but the whole array does not have to.

# Introduction

```js
import chain from 'stream-chain';
import {arraySplitter} from 'stream-json/utils/array-splitter.js';
import fs from 'node:fs';

const pipeline = chain([fs.createReadStream('sample.json'), arraySplitter(), ({value}) => value.name]);

pipeline.on('data', name => console.log(name));
```

## Which one to use

Use `arraySplitter` when the document is one array and you want its elements whole. Use [Parser](Parser) + [StreamArray](StreamArray) when you need something that works on tokens:

- filters, such as [Pick](Pick) and [Ignore](Ignore);
- an array nested in a document, such as `{"data": [...]}`;
- `objectFilter`, which rejects an element before it is assembled;
- the `reviver` and `numberAsString` options;
- [JSONC](jsonc-Parser).

To drop or change properties with `arraySplitter`, do it in the next stage, after the element is parsed.

# API

The module returns a factory function. `arraySplitter()` returns a composable function for use in `chain()`. The named export `jsonArraySplitter` is the **raw inner splitter** (no `fixUtf8Stream()` front), which consumes strings only; `arraySplitter` is `gen(fixUtf8Stream(), jsonArraySplitter())`.

## `arraySplitter(options)`

`options` is an optional object with the following properties:

- `maxItemLength` is the maximum length, in UTF-16 code units, of an element's text that the splitter holds while it waits for more input. Past it, the splitter throws a `RangeError`. The check runs once per input chunk. The default: `2 ** 28`. Pass `Infinity` to remove the limit.
- `ignoreBOM` keeps a byte-order mark (U+FEFF) that starts the input. By default, the splitter drops it. When `ignoreBOM` is truthy, the BOM stays and is an error. The default: `false`.

## Errors

The splitter accepts strict JSON only. On malformed input, or when the document is not an array, it throws a `SyntaxError` that names the index of the element. When `JSON.parse()` rejects an element, its error is on `cause`, and a position in it is relative to the element. For the exact position in the document, run [Verifier](Verifier).

Elements before the malformed one may already be emitted, as with every streaming component.

## Static methods and properties

### `arraySplitter.arraySplitter(options)`

Alias of the factory function.

### `arraySplitter.asStream(options)`

Returns a `Duplex` stream for `.pipe()` usage:

```js
import {arraySplitter} from 'stream-json/utils/array-splitter.js';
import fs from 'node:fs';

fs.createReadStream('sample.json')
  .pipe(arraySplitter.asStream())
  .on('data', ({key, value}) => console.log(key, value));
```

# Web Streams

`arraySplitter` ships in two substrate-specific entries with the same factory shape:

- **Node** &mdash; `stream-json/utils/array-splitter.js`. Has `asStream` (Node Duplex) and `asWebStream` (Web `{readable, writable}` pair).
- **Web** &mdash; `stream-json/web/utils/array-splitter.js`. Has `asWebStream` only. Pulls in no Node-stream imports.

```js
// Web
import {chain} from 'stream-chain/web';
import {arraySplitter} from 'stream-json/web/utils/array-splitter.js';

const response = await fetch('/export.json');
const pipeline = chain([response.body, arraySplitter()]);
for await (const {value} of pipeline.readable) console.log(value);
```
