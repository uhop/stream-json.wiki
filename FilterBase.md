All provided filters (`pick`, `replace`, `ignore`, `filter`) are built on `filterBase`. It is a factory that produces configurable token-stream filter functions.

`filterBase` operates on token streams produced by a parser or another filter. Filters go after a parser and can be chained.

# API

This document describes the user-facing interface only. If you want to build your own filter, feel free to inspect the code to gain more insights.

Internally, `FilterBase` keeps track of objects by building a stack. Items of a stack can be:

- Number. In this case, a corresponding object is an array, and the number is the current index.
- String. In this case, a corresponding object is an object, and the string is the current property key.
- `null`. In this case, a corresponding object is an object, but keys are not tracked. `FilterBase` keeps track of keys only if a previous stream returns packed keys. In this case, a filter assumes that only object's shape will be used for filtering.

The stack is used to make filtering.

## Options

All filter factories accept an options object with the following properties:

- `pathSeparator` is a string that separates stack values when it is converted to a string. The algorithm is straightforward: `stack.join(pathSeparator)`. The default: `'.'`.

  ```js
  const obj = [{a: 1}, {b: 2}];

  // stack when filtering 1: [0, 'a']
  // converted to a string: '0.a'

  // stack when filtering 2: [1, 'b']
  // converted to a string: '1.b'
  ```

- `filter` is a way to accept or reject a data item. The interpretation of its returned value is up to concrete filter objects. Its value can be one of the following types:
  - String. The stack is converted to a string using `pathSeparator`, then it should be equal to `filter` value, or it should be longer and the `filter` value should be on a boundary of the `pathSeparator` value.

    ```js
    const obj = {a: [1, 2], ab: null};

    const filter = 'a';
    // it fits ['a'], ['a', 0], and ['a', 1], but not ['ab']
    ```

  - `RegExp`. The stack is converted to a string using `pathSeparator`, then the filter is applied using `filter.test(path)`.

    ```js
    const obj = {a: [1, 2], ab: null};

    const filter = /^a\b/;
    // it fits ['a'], ['a', 0], and ['a', 1], but not ['ab']

    const filter = /^a/;
    // it fits ['a'], ['a', 0], ['a', 1], and ['ab']
    ```

  - Function. The filter is applied using `filter(stack, chunk)`, where `chunk` is a data item being filtered. The function is called in the context of current filter object. It should return a truthy/falsy value.
  - The default: `() => true`.

- `once` is a flag. When it is truthy, a filter object will make a selection (depending on its definition of selection) only once. Otherwise, all selections are included. The default: `false`.
  - It can be used as an optimization feature when we know that our stream contains exactly one object we want to do our action on.
- `replacement` is what should be used instead of skipped objects. Not all filters use this option. Its value can be one of the following types:
  - Function. The filter is applied using `replacement(stack, chunk)`, where `chunk` is a data item being filtered. The function is called in the context of current filter object. It should return an array of semantically valid data items.
  - Otherwise, it is assumed to be a static array of semantically valid data items.
  - The default: a `null` data item &mdash; `[{name: 'nullValue', value: null}]`.
- Streaming flags control how delayed keys are replayed. Both are for compatibility with `Parser`. See [Parser's options](Parser#options).
  - `streamValues` is assigned first.
  - `streamKeys` is assigned next. When its effective value is falsy, no `startKey`, `stringChunk`, nor `endKey` are produced. Only `keyValue` is issued.
  - The default: `true`.
- `packKeys` — when `true`, the filter expects packed `keyValue` tokens from upstream. Required by `replace` and `ignore`.

# Important details

## Stack and path

When using a string or a regular expression as a filter function, the stack is converted to a path string before the filter can be applied. It should be noted that when a source stream does not produce `keyValue` data items, the stack uses `null` to denote an undefined property key, which is converted to a path string as an empty string:

```js
[]
  .join('.')
  [
    // produces: ''

    null
  ].join('.')
  [
    // produces: ''

    (null, null)
  ].join('.')
  [
    // produces: '.'

    (null, 1, null)
  ].join('.')
  [
    // produces: '.1.'

    (1, null, null, null, 2, null)
  ].join('.');
// produces: '1....2.'
```

Be aware of this behavior when crafting filters.

Property keys can be arbitrary strings. Sometimes it can mess up paths and textual filters. In order to avoid it, you can choose a different `pathSeparator`. It can be any string you like, just make sure it works with your filters.

```js
const f = filter({pathSeparator: '->'});
// it will produce paths like that:
// [1, 'a'] => '1->a'
// [1, 0, 'ab', 0] => '1->0->ab->0'
```

## Replacement hazards

Filters do not check if an array of replacement items is valid or not. Malformed arrays will produce substreams, which can break the rest of the data pipeline. Be extra careful with the `replacement` option.
