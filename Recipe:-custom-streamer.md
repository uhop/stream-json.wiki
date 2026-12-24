# Problem

The provided streamers cover an array, an object, and a sequence of values. Your file has another structure, such as an object of arrays:

```json
{
  "attr1": [
    {"a": "data", "id": 1},
    {"a": "data", "id": 2}
  ],
  "attr2": [
    {"b": "data", "id": 1},
    {"b": "data", "id": 2}
  ]
}
```

You want each item of each array, together with the property that holds the array:

```txt
{ key: 'attr1', value: { a: 'data', id: 1 } }
{ key: 'attr1', value: { a: 'data', id: 2 } }
{ key: 'attr2', value: { b: 'data', id: 1 } }
{ key: 'attr2', value: { b: 'data', id: 2 } }
```

The question comes from [discussion #182](https://github.com/uhop/stream-json/discussions/182), and the solution is based on an answer by [by-ae](https://github.com/by-ae).

# Solution

Build a streamer with [streamBase](StreamBase), the factory behind `streamArray` and `streamObject`:

```js
import fs from 'node:fs';
import chain, {none} from 'stream-chain';
import {parser} from 'stream-json';
import {streamBase} from 'stream-json/streamers/stream-base.js';

const streamObjectOfArrays = streamBase({
  level: 2,
  first(token) {
    if (token.name !== 'startObject') throw new Error('Top-level value should be an object.');
  },
  push(asm, discard) {
    const current = asm.current;
    if (!Array.isArray(current) || !current.length) return none;
    const value = current.pop();
    return discard ? none : {key: asm.path[0], value};
  }
});

const pipeline = chain([fs.createReadStream('data.json'), parser(), streamObjectOfArrays()]);

for await (const item of pipeline) console.log(item);
```

## Discussion

The `streamBase` factory feeds tokens to an [Assembler](Assembler) and calls your functions:

- `level` is the nesting depth at which items are complete. Here, level 1 is inside the top-level object, and level 2 is inside one of its arrays.
- `first(token)` is optional. It receives the first token of the input, and throws an error when the structure is wrong.
- `push(asm, discard)` runs after each token that leaves the assembler at `level`. It returns an item, or `none` to produce no output. The `discard` argument is truthy when the `objectFilter` option rejected the item.

The `push()` function also runs when an array opens, which is why the example checks that the array has an item. It takes the item out of the array with `pop()`, so finished items don't accumulate in memory. The `asm.path` property is the array of keys that lead to the current position, and its first element is the name of the property.

This streamer skips top-level properties that aren't arrays, but the assembler still holds their values in memory. If they are large, remove them with [Ignore](Ignore) before the streamer.

Your streamer accepts the same options as the provided ones, `objectFilter` and `includeUndecided` included. _(Since 3.10.0)_ An answer that `objectFilter` gives on a key covers the whole value, even when the key is above `level`. Here, `false` on the key `attr1` skips its array, and `true` accepts all its items without further checks.
