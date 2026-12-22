# Problem

A file holds a few small properties and one huge array, and you want to process them differently: get each small property as a whole object, and stream the array item by item. One pipeline can't do both, because a streamer produces one kind of item. Reading the file twice doubles the work.

The question comes from [discussion #155](https://github.com/uhop/stream-json/discussions/155).

# Solution

Parse the file once, and send the tokens to two branches with [stream-fork](https://www.npmjs.com/package/stream-fork). It is a separate package: install it with `npm install stream-fork`.

The example reads this `data.json` file:

```json
{
  "personal_information": {"name": "Alex"},
  "chats": {"list": [{"id": 1}, {"id": 2}]},
  "contacts": ["Dana", "Kai"]
}
```

One branch ignores `chats` and streams the other top-level properties. The other branch picks `chats.list` and streams its items:

```js
import fs from 'node:fs';
import chain from 'stream-chain';
import fork from 'stream-fork';
import {parser} from 'stream-json';
import {ignore} from 'stream-json/filters/ignore.js';
import {pick} from 'stream-json/filters/pick.js';
import {streamArray} from 'stream-json/streamers/stream-array.js';
import {streamObject} from 'stream-json/streamers/stream-object.js';

const details = chain([ignore({filter: 'chats'}), streamObject()]);
details.on('data', ({key, value}) => console.log(key, value));

const chats = chain([pick({filter: 'chats.list'}), streamArray()]);
chats.on('data', ({value}) => console.log('chat', value));

const tokens = chain([fs.createReadStream('data.json'), parser()]);
tokens.on('error', error => console.error(error.message));
tokens.pipe(fork([details, chats]));
```

## Discussion

- The branches run side by side, so their output can interleave in any order. Within a branch, the items keep the order of the file.
- The slowest branch sets the pace, because the fork waits for every branch before it takes the next token.
- When the parser fails, the `pipe()` method doesn't end the branches. Handle the error on `tokens`.

If each branch picks one property of the same objects, you can connect the branches without a fork. For more information, see [Recipe: splitting objects](./Recipe:-splitting-objects).
