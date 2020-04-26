`Disassembler` receives a stream of JavaScript objects and produces a token stream.

# Introduction

```js
const {chain} = require('stream-chain');

const {disassembler} = require('stream-json/Disassembler');
const {pick} = require('stream-json/filters/Pick');
const {Ignore} = require('stream-json/filters/Ignore');
const {streamValues} = require('stream-json/streamers/StreamValues');

const pipeline = chain([
  readObjectFromDatabase(),
  disassembler(),
  pick({filter: 'content'}),
  ignore({filter: /\b_/}),
  streamValues()
]);
```

In this example, we read objects from a database, convert them to a stream of tokens, pick only values of top-level property `content`, remove all properties that start with `_` (underscore), and assemble them back into a stream of objects.

*(Since 1.5.0)* `Disassembler` supports logic defined by [JSON.stringify()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify): skipping non-JSON properties or replacing them with `null` when appropriate, supporting `toJSON()` method, and `replacer`.

# API

`Disassembler` is a [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream, which operates in [object mode](http://nodejs.org/api/stream.html#stream_object_mode). It doesn't have any special public properties nor methods. In general, it was modeled on [Parser](Parser).

## `constructor(options)`

As `Parser` it supports all [packing](Parser#packing-options) and [streaming](Parser#streaming-options) options described in [Parser's constructor options](Parser#constructoroptions).

Additionally, it supports the following options:

* *(since 1.5.0)* `replacer` can be one of two optional objects:
  * It can be a function, which takes two parameters and returns a value.
  * It can be an array of strings or numbers to define a whitelist for object properties.
  * See [JSON.stringify()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) for more details.

## Static methods and properties

### `disassembler(options)` and `make(options)`

`make()` and `disassembler()` are two aliases of the factory function. It takes `options` described above, and return a new instance of `Disassembler`. `disassembler()` helps to reduce a boilerplate when creating data processing pipelines:

```js
const {disassembler} = require('stream-json/Disassembler');

const {Readable} = require('stream');
const {chain} = require('stream-chain');

const pipeline = chain([
  new Readable({
    objectMode: true,
    read(size) {
      // let readNext() to return an object or null when we are done
      database.readNext().then(data => this.push(data));
    }
  }),
  disassembler()
  // editing streams
]);
```

### `make.Constructor`

`Constructor` property of `make()` (and `disassembler()`) is set to `Disassembler`. It can be used for indirect creating of disassemblers or metaprogramming if needed.

# Notes

`Disassembler` cannot accept top-level `null` due to restrictions of Node's stream system.