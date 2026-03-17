This toolkit is used to process huge files. As such even a millisecond per operation can add up to minutes and hours. For example, a microsecond over 1 billion operations will add ~16.5 minutes. A millisecond over 1 billion operations will add ~11.5 **days**.

That's why the performance considerations played a major role in the design and implementation of `stream-json`. Below is the list of best practices for users of the toolkit.

# Streams

## Reduce pipeline size

Every chain in a stream-based data processing pipeline introduces a latency. Try to minimize the size of your pipeline. While it is tempting to use a lot of small filters/transforms, try to combine them into one component, if possible (the example use [stream-chain](https://www.npmjs.com/package/stream-chain) for simplicity):

```js
const {chain} = require('stream-chain');

// fine-grained, but less efficient
chain([
  sourceStream,
  // filters
  data => (data.key % 1 !== 0 ? data : null),
  data => (data.value.important ? data : null),
  // transforms
  data => data.value.price,
  price => price * taxRate
]);

// more efficient
chain([
  sourceStream,
  data => {
    if (data.key % 1 !== 0 && data.value.important) {
      return data.value.price * taxRate;
    }
    return null; // ignore
  }
]);
```

In general, boundaries between streams are relatively expensive, and should be used when stream components generate a varying number of items &mdash; this way we can take advantage of the stream's ability to handle a back-pressure correctly. Otherwise, simple function calls are more efficient.

## Reduce traffic

The less traffic goes across a pipeline the faster it is. If you use filters, try to remove as many items as possible as early as possible by arranging filters properly:

```js
// let's assume that we have a small number of important objects,
// and valid() is an expensive function to calculate

// fine-grained, but less efficient
chain([
  sourceStream,
  // filters
  data => (valid(data) ? data : null),
  data => (data.value.important ? data : null)
]);

// better
chain([
  sourceStream,
  // filters
  data => (data.value.important ? data : null),
  data => (valid(data) ? data : null)
]);

// best
chain([
  sourceStream,
  // filters
  data => (data.value.important && valid(data) ? data : null)
]);
```

The filters should be arranged to minimize the expense of filtering. The same goes for transforms.

# Individual components of `stream-json`

## `Parser`

While [Parser](Parser) streams values just fine, sometimes we need a value itself. `Parser` can pack values and send out `xxxValue` itself. No need to do it in your custom code, unless it provides some discernable benefits.

Sometimes, when we have values, we don't need them to be streamed. Suppressing them can reduce traffic. `Parser` can be told to suppress streaming values using `streamXXX` options, which work only when packing corresponding values:

```js
const p1 = parser();
// streams values like that:
// {name: 'startString'}
// {name: 'stringChunk', value: 'a'} // zero or more chunks
// {name: 'stringChunk', value: 'b'}
// {name: 'endString'}
// {name: 'stringValue', value: 'ab'}

// In reality, it is unlikely to have chunks one character worth.

const p2 = parser({packValues: false});
// streams values like that:
// {name: 'startString'}
// {name: 'stringChunk', value: 'a'} // zero or more chunks
// {name: 'stringChunk', value: 'b'}
// {name: 'endString'}

const p3 = parser({streamValues: false});
// streams values like that:
// {name: 'stringValue', value: 'ab'}
```

Some components downstream may have special requirements for a stream. For example, filters may want to have key values present. `Replace` may have additional requirements described below. `Stringer` by default uses value chunks but can be switched to use values as described below.

### Main module

The [main module](Main-module) returns a function, which creates a parser decorated with [emit()](<emit()>). Use alternatives, if this functionality is not required:

```js
const makeParser = require('stream-json');
makeParser().pipe(someFilter); // token events are not used

// better: use parser() directly without the emit() decoration
const {parser} = require('stream-json');
parser.asStream().pipe(someFilter);
```

### JSONL AKA NDJSON

_(Since 1.6.0)_ If you deal with a strict JSONL (or NDJSON) format, and convert token streams to JavaScript objects using streamers, use a dedicated JSONL parser to improve performance.

For simple cases, use `stream-chain/jsonl/parser` directly. Use `stream-json/jsonl/parser` only when you need `errorIndicator` or `checkErrors`.

```js
const makeParser = require('stream-json');
const {streamValues} = require('stream-json/streamers/stream-values.js');
chain([makeParser({jsonStreaming: true}), streamValues(), someConsumer]);

// more efficient — stream-chain (recommended)
const jsonlParser = require('stream-chain/jsonl/parser.js');
chain([jsonlParser(), someConsumer]);

// stream-json — when you need errorIndicator/checkErrors
const sjJsonlParser = require('stream-json/jsonl/parser.js');
chain([sjJsonlParser({errorIndicator: null}), someConsumer]);
```

## Filters

A common use case is to select just one item from a stream. Frequently after selecting no other items can be matched, yet a filter is applied to them. It is an especially common case for filters specified by a string for the direct match. One way to eliminate this inefficiency is to set `{once: true}` in options of a filter.

### `Replace` and `Ignore`

[Replace](Replace) can generate substreams by itself:

- A replacement substream provided by a user.
- Property keys can be generated on a replacement.

[Ignore](Ignore) is based on `Replace`.

The former case is 100% controlled by a user, while the latter case can include a streaming part:

```js
const r1 = replace();
// can generate keys like that:
// {name: 'startKey'}
// {name: 'stringChunk', value: 'a'}
// {name: 'endKey'}
// {name: 'keyValue', value: 'a'}

const r2 = replace({streamKeys: false});
// can generate keys like that:
// {name: 'keyValue', value: 'a'}
```

Usually, we select the same style of values across the whole pipeline.

## Streamers

All streamers support `objectFilter` to control if incoming objects are assembled into JavaScript objects, or discarded without assembling. Depending on many factors, it can be more efficient to filter streams at this level.

The following things should be considered:

- If a property required to make a filtering decision usually comes last, the whole object will be selected before we can render a decision. In this case, it is unlikely to gain any performance benefit.
- `objectFilter` function will be called on every update of an object being assembled. If a filtering function is relatively expensive, it could be more beneficial to filter a stream after assembling an object.

```js
// variant #1
chain([
  sourceStream,
  streamArray({
    objectFilter: asm => {
      const value = asm.current;
      if (value && value.hasOwnProperty('important')) {
        return value.important;
      }
      // return undefined; // we are undecided yet
    }
  })
]);

// variant #2
chain([
  sourceStream,
  streamArray(),
  data => {
    const value = data.value;
    return value && value.important;
  }
]);
```

Analyze your data stream, or even benchmark it, in order to decide on the most optimal way to filter the stream.

## Utilities

## `Utf8Stream`

[Utf8Stream](Utf8Stream) provides an additional value only if it reads from binary buffers. If its input is string data, it is essentially a pass-through and it can be excluded from a pipeline.

## `withParser()`

[withParser()](<withParser()>) and static methods of streaming components with the same name return a chain object by [stream-chain](https://www.npmjs.com/package/stream-chain).

A chain object is an instance of [Duplex](https://nodejs.org/api/stream.html#stream_class_stream_duplex), which wraps a pipeline adding an extra level of indirection. This overhead can be easily avoided:

```js
// variant #1
const pipeline = streamArray.withParserAsStream();
fs.createReadStream('sample.json').pipe(pipeline);
pipeline.on('end', () => console.log('done!'));

// variant #2: more verbose, yet slightly more efficient
const pipeline = streamArray.withParserAsStream();
fs.createReadStream('sample.json').pipe(pipeline.input);
pipeline.output.on('end', () => console.log('done!'));
```

## `Assembler`

While [Assembler](Assembler) comes with `consume(data)`, it is easy to do it yourself without calling a function. The common pattern for `Assembler`-like objects is simple:

```js
data => asm[data.name] && asm[data.name](data.value);
```

Consider it, when creating your own components incorporating `Assembler` or similar objects.

## `Stringer`

[Stringer](Stringer) uses value chunks (`stringChunk` and `numberChunk`) to produces its output. If streaming of values was disabled in a pipeline with `{streamValues: false}` or some other means, it will break `Stringer`. In this case, it should be switched to use packed values. It can be done with the following options: `useValues`, `useKeyValues`, `useStringValues`, and `useNumberValues`. Always make sure that a constructed pipeline is consistent.

## `Emitter` and `emit()`

Both [Emitter](Emitter) and [emit()](<emit()>) are helpers. If they are proved to be a bottleneck, we can easily avoid to use them:

```js
// variant #1
const emitter = require('stream-json/emitter.js');
const e = emitter();
sourceStream.pipe(e);
e.on('startObject', () => console.log('object!'));

// variant #2
emit(sourceStream);
sourceStream.on('startObject', () => console.log('object!'));

// more efficient variant #3
sourceStream.on('data', data => data.name === 'startObject' && console.log('object!'));
```
