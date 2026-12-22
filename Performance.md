<!-- markdownlint-disable first-line-heading -->

`stream-json` processes huge inputs, so a tiny per-item cost compounds: at one microsecond per operation a billion operations cost ~16.5 minutes; at one millisecond, ~11.5 **days**. This page is how to keep a pipeline on the fast path. The measured comparisons are in [Benchmarks](Benchmarks); the model behind the advice is in [Concepts](Concepts).

# Measure, don't guess

Performance here is empirical. Two rules before you trust any number:

- **Benchmark your real shape.** A sync, filter-heavy pipeline and an async, lookup-heavy one behave nothing alike; the same change can be a big win on one and a wash on the other. Measure the workload you actually run.
- **Synthetic numbers over-state real gains.** An isolated micro-benchmark strips out the parsing, allocation, and I/O that share wall-time in a real pipeline. Treat any figure as directional and measure end to end before relying on it.

# Keep the pipeline short

Every stage is a call, and every _stream_ boundary is more than a call. Combine small filters and transforms into one function where you can:

```js
import chain from 'stream-chain';

// fine-grained, but more stages than it needs
chain([
  source,
  data => (data.key % 2 ? data : chain.none), // filter
  data => (data.value.important ? data : chain.none), // filter
  data => data.value.price, // transform
  price => price * taxRate // transform
]);

// one function, same result
chain([source, data => (data.key % 2 && data.value.important ? data.value.price * taxRate : chain.none)]);
```

Return `chain.none` to drop an item from a function stage &mdash; the one drop signal that works everywhere (`null` only drops at a stream boundary; see [stream-chain](https://github.com/uhop/stream-chain/wiki/defs)).

Reserve _stream_ boundaries for stages that emit a varying number of items &mdash; that is where built-in backpressure earns its cost. Between plain per-item transforms, a function call is far cheaper than a stream.

# Filter early, and cheaply

Less traffic downstream means a faster pipeline. Order filters so the cheap, high-rejection ones run first:

```js
// important objects are rare; valid() is expensive

// worse: every item pays for valid() first
chain([source, data => (valid(data) ? data : chain.none), data => (data.value.important ? data : chain.none)]);

// better: the cheap, selective test rejects most items before valid() runs
chain([source, data => (data.value.important && valid(data) ? data : chain.none)]);
```

When you only need the first match, set `{once: true}` on a filter so it stops processing the stream after it matches &mdash; common with a string filter doing a direct path match.

# Tune what the parser emits

[Parser](Parser) emits each scalar two ways by default &mdash; as streamed chunks _and_ as a packed value &mdash; so any downstream component finds what it needs. If you consume only one form, turn the other off to cut traffic:

```js
import {parser} from 'stream-json';

parser(); // startString, stringChunk..., endString, stringValue
parser({packValues: false}); // startString, stringChunk..., endString   (no packed value)
parser({streamValues: false}); // stringValue                            (no chunks)
```

Know what downstream needs first: filters need packed key values; [Stringer](Stringer) needs chunks unless you switch it to packed values (below). When you do not need token _events_, use `parser()` directly instead of the [main module](Main-module), which decorates the parser with [emit()](<emit()>):

```js
import makeParser from 'stream-json';
import {parser} from 'stream-json';

makeParser(); // parser + emit() decoration
parser(); // just the parser, no event machinery
```

# Assemble only what you need

Every streamer takes an `objectFilter` &mdash; a predicate run _during_ assembly, so a rejected object is dropped before it is fully built. It pays off only when the deciding field arrives early; two caveats:

- If the field you test usually comes last, the whole object is assembled before you can decide &mdash; no saving over filtering afterward.
- The predicate runs on every update during assembly; if it is expensive, filtering after assembly can be cheaper.

```js
import chain from 'stream-chain';
import {streamArray} from 'stream-json/streamers/stream-array.js';

// reject during assembly (when `important` appears early)
chain([
  source,
  streamArray({
    objectFilter: asm => (asm.current?.important === undefined ? undefined : asm.current.important)
  })
]);

// reject after assembly (when the decision needs the whole object)
chain([source, streamArray(), data => (data.value.important ? data : chain.none)]);
```

When you drive the [Assembler](Assembler) yourself, you can skip its `consume()` wrapper and dispatch tokens directly: `data => asm[data.name]?.(data.value)`.

# Split a plain array without tokens

When a document is one big array and you want its elements whole, you can skip the tokens. [ArraySplitter](ArraySplitter) finds each element and calls `JSON.parse()` on it, and its items are those of `parser()` + `streamArray()`:

```js
import {arraySplitter} from 'stream-json/utils/array-splitter.js';

chain([source, arraySplitter(), ({value}) => value.price]);
```

It replaces the parser, so token filters cannot run before it. Drop the properties you don't need in the next stage.

# Read and write files in one pass

For file input or output, the Node-only file edges &mdash; [parseFile](parseFile) and [stringerToFile](stringerToFile) &mdash; fold the file handles into the pipeline as its only I/O edges and fuse everything between into a single executor, with no per-item stream boundary. That is measurably faster than wiring `createReadStream` / `createWriteStream` with `on('data')` &mdash; see [Benchmarks](Benchmarks). They are backpressured end to end, so memory stays flat even with a file edge at both ends (see [Concepts](Concepts#constant-memory)).

# Pick the cheapest stage type

`chain()` accepts several kinds of stage. In rough order of per-item cost, cheapest first:

1. plain functions
2. `async` functions
3. generator functions
4. async generator functions
5. Node streams
6. Web streams

Prefer the leanest a stage actually needs. A plain function handles zero or one output (return the value, or `chain.none` to drop) and even _bounded_ fan-out &mdash; return `chain.many([...])`, which is typically faster than a generator. Reach for a generator only when the fan-out is large or unbounded, where its laziness keeps memory flat (`chain.many` holds its outputs in an array). Use a stream only at a real I/O or backpressure edge. The ranking shifts between runtimes and versions, so if a stage is hot, measure the alternatives rather than trust the list.

# Component notes

- **[Replace](Replace) / [Ignore](Ignore).** `Replace` substitutes a matched value with tokens you supply, and can generate keys streamed (`startKey` / `stringChunk` / `endKey`) or packed (`replace({streamKeys: false})` &rarr; `keyValue`). `Ignore` is `Replace` with an empty replacement. Keep the key/value style consistent across the pipeline.
- **[Stringer](Stringer).** It serializes from value _chunks_ by default, so it breaks if an upstream `parser({streamValues: false})` removed them. Switch it to packed values with `useValues` (or `useKeyValues` / `useStringValues` / `useNumberValues`) to match &mdash; keep the whole pipeline on one value style.
- **[Emitter](Emitter) / [emit()](<emit()>).** Convenience helpers; on a hot path, read tokens directly instead of attaching events:

  ```js
  // instead of emit(pipeline) + pipeline.on('startObject', ...)
  pipeline.on('data', data => data.name === 'startObject' && count());
  ```

- **[withParser()](<withParser()>).** The functional form drops into `chain()` with no extra boundary; `withParserAsStream()` wraps it in a `Duplex` for `.pipe()` and adds one. Prefer the functional form inside a chain.

# JSONL

For line-delimited JSON, a dedicated splitter that `JSON.parse`s each line is much faster than running the full tokenizer with `parser({jsonStreaming: true})` + [StreamValues](StreamValues). That component lives in [stream-chain](https://github.com/uhop/stream-chain/wiki/jsonl); stream-json's JSONL is a deprecated re-export of it.

# Documents to avoid

`stream-json` expects data you own or trust. A document from anywhere else can be built to be expensive, and the following costs are known and accepted. Validate an untrusted document before it reaches a pipeline.

- **Very deep nesting.** The parsers and verifiers keep an entry per open container, and path filters and `FlexAssembler` rules do work at each level, so cost and memory grow with depth. Past `maxDepth`, each of them throws a `RangeError`.
- **Very long packed values.** With packing on, the parser holds a key, string, or number until it ends. Past `maxPackedLength`, it throws a `RangeError`. To pass a huge value through, turn its packing off and consume the chunks. `arraySplitter` holds a whole element the same way, up to `maxItemLength`.
- **Very long paths under a RegExp filter.** A RegExp filter is tested against the whole joined path for every value it checks, so a long key makes every value under it expensive. A string filter's check does not depend on the length of the path.
- **Slow expressions and predicates.** A filter runs the RegExp or the function you pass, and its cost is yours.

# Where to go next

- **[Concepts](Concepts)** &mdash; the token model these tunings operate on.
- **[Benchmarks](Benchmarks)** &mdash; the measured comparisons.
- **[Parser](Parser)** &mdash; every parser option in full.
- **[stream-chain Performance](https://github.com/uhop/stream-chain/wiki/Performance)** &mdash; pipeline-level tuning (function fusion, substrates) beneath stream-json.
