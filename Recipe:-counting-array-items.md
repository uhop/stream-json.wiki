# Problem

You want to know how many items a huge JSON array holds, for example, to show progress. [StreamArray](StreamArray) can tell you, because the last `key` plus one is the count. However, it builds every item as a JavaScript object, and you discard them all.

The question comes from [discussion #142](https://github.com/uhop/stream-json/discussions/142), and the solution is based on an answer by [by-ae](https://github.com/by-ae).

# Solution

Count tokens, and build no objects. A value that starts directly inside the array is an item, so track the nesting depth, and count the values that start at depth 1:

```js
import fs from 'node:fs';
import chain, {flushable, none} from 'stream-chain';
import {parser} from 'stream-json';

const countItems = () => {
  let depth = 0,
    count = 0;
  return flushable(token => {
    if (token === none) return count; // the end of the input
    switch (token.name) {
      case 'startObject':
      case 'startArray':
        if (depth === 1) ++count;
        ++depth;
        break;
      case 'endObject':
      case 'endArray':
        --depth;
        break;
      default:
        if (depth === 1) ++count;
        break;
    }
    return none;
  });
};

const pipeline = chain([fs.createReadStream('users.json'), parser({streamValues: false}), countItems()]);

for await (const count of pipeline) console.log(count);
```

The pipeline produces one item, the count. An empty array gives 0.

## Discussion

- The `streamValues: false` option is required here. It makes the parser produce one token for each string and number. By default, a string also arrives in pieces, and each piece adds to the count.
- To count an array inside an object, add [Pick](Pick) after the parser: `pick({filter: 'path.to.array'})`. It passes only the tokens of that array.
- The input of `countItems()` must be a single array. In a top-level object, it counts keys as well as values.
