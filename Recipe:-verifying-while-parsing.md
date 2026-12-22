# Problem

You want the exact location of an error in malformed JSON. You can read the source only once, because it is the body of an HTTP upload. [Parser](Parser) reports errors without a location, and the usual second pass with [Verifier](Verifier) needs a source that can be read again.

The question comes from [discussion #181](https://github.com/uhop/stream-json/discussions/181).

# Solution

Send the text to both `Verifier` and the parser with [stream-fork](https://www.npmjs.com/package/stream-fork). It is a separate package: install it with `npm install stream-fork`. In this example, `request` is an HTTP request body, and any other readable stream of text works the same way:

```js
import chain from 'stream-chain';
import fork from 'stream-fork';
import {parser} from 'stream-json';
import {streamArray} from 'stream-json/streamers/stream-array.js';
import verifier from 'stream-json/utils/verifier.js';

const check = verifier.asStream();
check.on('error', error => console.error(`Malformed JSON at line ${error.line}, position ${error.pos}`));

const items = chain([parser(), streamArray()]);
items.on('data', ({value}) => console.log(value));
items.on('error', error => console.error(error.message));

request.pipe(fork([check, items], {ignoreErrors: true}));
```

`Verifier` reports the location, and the parser delivers the items from the chunks that come before the error.

## Discussion

- The parser discards everything it found in the chunk that holds the error, including complete items.- With the `ignoreErrors` option, the fork drops a failed branch and keeps reading. The upload finishes, and you can still send a response.
- By the time the error arrives, your code has already received the earlier items. If a malformed document must leave no trace, hold the results, or write them in a transaction, until the `items` stream emits `'end'`.
- The text is scanned twice, once in each branch. If you can read the source again, run `Verifier` only after the parser fails.
