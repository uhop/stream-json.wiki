This is a streaming JSONC (JSON with Comments) parser. It is a fork of the standard [Parser](Parser) with support for single-line (`//`) and multi-line (`/* */`) comments, trailing commas in arrays and objects, and optional whitespace tokens. See the [JSONC specification](https://jsonc.org/).

It produces the same SAX-like token stream as the standard parser, plus two additional token types: `whitespace` and `comment`.

All existing components (filters, streamers, assembler, etc.) are compatible with the JSONC parser — they simply ignore tokens they don't recognize.

# Introduction

```js
const jsoncParser = require('stream-json/jsonc/parser.js');
const fs = require('fs');

const pipeline = fs.createReadStream('settings.jsonc').pipe(jsoncParser.asStream());

pipeline.on('data', token => console.log(token));
```

# Tokens

In addition to all [standard parser tokens](Parser#token-types), the JSONC parser emits:

| Token name   | Value                             | Meaning                              |
| ------------ | --------------------------------- | ------------------------------------ |
| `whitespace` | the whitespace characters         | contiguous whitespace between tokens |
| `comment`    | full comment including delimiters | `// ...\n` or `/* ... */`            |

- `//` comment values include the end-of-line character(s). At EOF without a trailing newline, the value has no EOL.
- `/* */` comment values include the `/*` and `*/` delimiters.

# API

## `jsoncParser(options)`

The factory function. Returns a composable function for use in `chain()`. The JSONC parser uses the same `charCodeAt` tokenizer as the standard [Parser](Parser); the named export `jsoncParser` is the **raw inner tokenizer** (no `fixUtf8Stream()` front), and the default/`parser` is `gen(fixUtf8Stream(), jsoncParser())`:

```js
const {chain} = require('stream-chain');
const {parser: jsoncParser} = require('stream-json/jsonc/parser.js');

const fs = require('fs');

const pipeline = chain([fs.createReadStream('settings.jsonc'), jsoncParser()]);

pipeline.on('data', token => console.log(token));
```

## Options

All standard [Parser options](Parser#options) are supported:

- `packValues`, `packKeys`, `packStrings`, `packNumbers`
- `streamValues`, `streamKeys`, `streamStrings`, `streamNumbers`
- `jsonStreaming`

Plus JSONC-specific options:

- `streamWhitespace` — emit `whitespace` tokens. Default: `true`. Set to `false` to skip whitespace tokens (behaves like the standard parser for whitespace).
- `streamComments` — emit `comment` tokens. Default: `true`. Set to `false` to silently consume comments without emitting tokens.

## Static methods and properties

### `jsoncParser.parser(options)`

Alias of the factory function.

### `jsoncParser.asStream(options)`

Returns a `Duplex` stream (text-mode writable, object-mode readable) wrapping the parser:

```js
const jsoncParser = require('stream-json/jsonc/parser.js');
const fs = require('fs');

const pipeline = fs.createReadStream('settings.jsonc').pipe(jsoncParser.asStream());

pipeline.on('data', token => console.log(token));
```

## Trailing commas

The JSONC parser accepts trailing commas in arrays and objects without error:

```js
const {chain} = require('stream-chain');
const {parser: jsoncParser} = require('stream-json/jsonc/parser.js');
const {Readable} = require('node:stream');

const pipeline = chain([Readable.from(['{"a": 1, "b": [2, 3,],}']), jsoncParser()]);

pipeline.on('data', token => console.log(token.name));
```

## Suppressing whitespace and comments

To get a token stream identical to the standard parser (minus trailing comma tolerance), disable both options:

```js
const pipeline = chain([source, jsoncParser({streamWhitespace: false, streamComments: false})]);
```

# Web Streams

`jsoncParser` ships in two substrate-specific entries with the same factory shape:

- **Node** — `stream-json/jsonc/parser.js`. Has `asStream` (Node Duplex) and `asWebStream` (Web `{readable, writable}` pair).
- **Web** — `stream-json/web/jsonc/parser.js`. Has `asWebStream` only. Pulls in no Node-stream imports.

Both factories return the same flushable, so `chain` on either substrate auto-wraps it.

```js
// Web
import {chain} from 'stream-chain/web';
import {parser as jsoncParser} from 'stream-json/web/jsonc/parser.js';

const pipeline = chain([source, jsoncParser()]);
for await (const tok of pipeline.readable) console.log(tok);
```
