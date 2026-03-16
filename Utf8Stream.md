> **Deprecated.** Use [`fixUtf8Stream`](https://github.com/uhop/stream-chain/wiki/fixUtf8Stream) from `stream-chain` instead. This class will be removed in a future major version.
>
> ```js
> // Before (deprecated)
> const Utf8Stream = require('stream-json/utils/utf8-stream.js');
> const pipeline = fs.createReadStream('data.txt').pipe(new Utf8Stream());
>
> // After
> const {chain} = require('stream-chain');
> const fixUtf8Stream = require('stream-chain/utils/fixUtf8Stream.js');
> const pipeline = chain([fs.createReadStream('data.txt'), fixUtf8Stream()]);
> ```

_(Since 1.7.0)_ This utility is a [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) text-to-text stream. It reads text as chunks of `Buffer` and transforms it into `utf8` text respecting multibyte boundaries. In the case of chunks of `string`, it serves as a pass-through.

Internally this class uses [String Decoder](https://nodejs.org/api/string_decoder.html) to do its magic.

# Introduction

The simple example (streaming from a file):

```js
const Utf8Stream = require('stream-json/utils/utf8-stream.js');
const utf8Stream = new Utf8Stream();

const fs = require('fs');

const pipeline = fs.createReadStream('european-languages.json').pipe(utf8Stream);
// clients of this pipeline will not see breaks inside multibyte characters
```

# API

The module returns the constructor of `Utf8Stream`. Being a `Transform` stream it doesn't have any special interfaces. The only thing required is to configure it during the construction.

## `constructor([options])`

`options` is an optional object described in details in [node.js' Stream documentation](http://nodejs.org/api/stream.html). The writing part of the stream always works in text mode.

The constructor defines the following instance variables:

- `this._buffer` is a string variable, which keeps the current input. The initial value: `''`.

## `_processBuffer(callback)`

This method is called from [\_transform()](https://nodejs.org/api/stream.html#stream_transform_transform_chunk_encoding_callback) when new data has arrived. It can inspect `this._buffer` and should clear it after it was processed. By default, `this._buffer` value is pushed downstream.

`callback` is the same argument that was passed in `_transform()` with the same semantics. It should be called according to the documentation: with an error value in case of some error, and with `null` otherwise.

Users can override this method to produce different effects.

## `_flushInput()`

This method can populate `this._buffer` with the rest of input data. It is meant to be called from `_flush()`.

## `_flush(callback)`

This is a documented method of the `Transform` implementation: [\_flush()](https://nodejs.org/api/stream.html#stream_transform_flush_callback). In this class it is defined like that:

```js
_flush(callback) {
  this._flushInput();
  this._processBuffer(callback);
}
```

Users can override it for different side-effects.
