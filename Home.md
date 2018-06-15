`stream-json` is a set of light-weight no-dependency stream components to process huge JSON files with a minimal memory footprint. It can:

* Parse JSON files far exceeding available memory.
  * Even individual primitive data items (keys, strings, and numbers) can be streamed piece-wise.
  * Processing humongous files can take minutes and even hours. Shaving even a microsecond from each operation can save a lot of time waiting for results. That's why all `stream-json` components were meticulously optimized.
* Stream using a SAX-inspired event-based API.
* Provide utilities to handle huge Django-like JSON database dumps.
* Support [JSON Streaming](https://en.wikipedia.org/wiki/JSON_Streaming) protocol.

# Documentation 1.x

## `Parser`

The heart of the package is [Parser](wiki/Parser) &mdash; a streaming JSON parser, which consumes text and produces a stream of tokens. Both the standard [JSON](https://json.org) and [JSON Streaming](https://en.wikipedia.org/wiki/JSON_Streaming) are supported.

## Filters

Filters can edit a stream of tokens on the fly. The following filters are provided:

* [Pick](wiki/Pick) picks out a subobject for processing ignoring the rest.
  ```js
  {total: 10000000, data: [...]}
  // Pick can isolate "data" and remove the outer object completely:
  [...]
  ```
* [Replace](wiki/Replace) replaces subobjects with something else or even removes them completely. It is used to remove unnecessary details, e.g., for performance reasons.
  ```js
  [
    {data: {...}, extra: {...}},
    {data: {...}, extra: {...}},
    ...
  ]
  // Replace can remove "extra" or replace it with somthing else, like null:
  [{data: {...}, extra: null}, ...]
  ```
  * [Ignore](wiki/Ignore) removes subobjects completely. It is a helper class based on `Replace`.
    ```js
    [{data: {...}, extra: {...}}, ...]
    // Ignore can remove "extra":
    [{data: {...}}, ...]
* [Filter](wiki/Filter) filters out subobjects preserving an original shape of incoming data.
  ```js
  {total: 10000000, data: [...]}
  // Filter can isolate "data" preserving the original shape
  {data: [...]}
  ```

Filters are used after `Parser` and can be chained to achieve a desirable effect.

## Streamers

In many cases working at a token level can be tedious. Frequently, while a source file is huge, individual data pieces are relatively small and can fit into a memory. A typical example is a database dump. `stream-json` provides the following streaming helpers:

* [StreamArray](wiki/StreamArray) assumes that a token stream represents an array of objects and streams out assembled JavaScript objects.
  ```js
  [1, "a", [], {}, true]
  // StreamArray will produce an object stream:
  {key: 0, value: 1}
  {key: 1, value: "a"}
  {key: 2, value: []}
  {key: 3, value: {}}
  {key: 4, value: true}
  ```
* [StreamObject](wiki/StreamObject) assumes that a token stream represents an object and streams out its top-level properties.
  ```js
  {"a": 1, "b": "a", "c": [], "d": {}, "e": true}
  // StreamObject will produce an object stream:
  {key: "a", value: 1}
  {key: "b", value: "a"}
  {key: "c", value: []}
  {key: "d", value: {}}
  {key: "e", value: true}
  ```
* [StreamJsonObjects](wiki/StreamJsonObjects) assumes that a token stream represents subsequent objects and stream them out one by one.
  ```js
  1 "a" [] {} true
  // StreamJsonObjects will produce an object stream:
  {key: 0, value: 1}
  {key: 1, value: "a"}
  {key: 2, value: []}
  {key: 3, value: {}}
  {key: 4, value: true}
  ```

Streamers are used after `Parser` and optional filters. All of them support an efficient filtering of objects while assembling: if it was determined that we have no interest in a certain object, it will be abandoned and skipped without spending any more time on it.

# Documentation 0.6.x

[README](wiki/README-0.6.x), which includes the documentation.

