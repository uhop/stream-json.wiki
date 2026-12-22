# Problem

You know [jq](https://jqlang.org/), and you want to do the same thing in a Node.js program with a file that is too large to load whole. This page maps common jq filters to pipelines.

# Solution

The examples use this `sample.json` file:

```json
{
  "meta": {"total": 3, "page": 1},
  "users": [
    {"name": "Alex", "age": 34, "city": "Austin"},
    {"name": "Dana", "age": 28},
    {"name": "Kai", "age": 41, "city": null}
  ]
}
```

A jq filter such as `.users[] | select(.age > 30)` becomes a list of stages after the parser. Some stages work on tokens, and a _streamer_ turns tokens into JavaScript values:

```js
import fs from 'node:fs';
import chain, {none} from 'stream-chain';
import {parser} from 'stream-json';
import {pick} from 'stream-json/filters/pick.js';
import {streamArray} from 'stream-json/streamers/stream-array.js';

const pipeline = chain([fs.createReadStream('sample.json'), parser(), pick({filter: 'users'}), streamArray(), item => (item.value.age > 30 ? item : none)]);

for await (const {value} of pipeline) console.log(JSON.stringify(value));
```

## Read values

To read values, put these stages after `parser()`. Each one ends with a streamer, or with a function that follows it:

| jq filter                       | Stages                                                                                |
| ------------------------------- | ------------------------------------------------------------------------------------- |
| `.`                             | `streamValues()`                                                                      |
| `.meta`                         | `pick({filter: 'meta'}), streamValues()`                                              |
| `.meta.total`                   | `pick({filter: 'meta.total'}), streamValues()`                                        |
| `.users[]`                      | `pick({filter: 'users'}), streamArray()`                                              |
| `.users[1]`                     | `pick({filter: 'users.1', once: true}), streamValues()`                               |
| `.users[:2][]`                  | `pick({filter: 'users'}), streamArray(), take(2)`                                     |
| `.users[].name`                 | `pick({filter: /^users\.\d+\.name$/}), streamValues()`                                |
| `.users[] \| select(.age > 30)` | `pick({filter: 'users'}), streamArray(), item => (item.value.age > 30 ? item : none)` |
| `.meta \| to_entries[]`         | `pick({filter: 'meta'}), streamObject()`                                              |

A streamer produces `{key, value}` objects, because a stream can't carry a bare `null`. For `to_entries[]`, the whole object is the result. For the other filters, the result is `value`.

Each result is built whole in memory. For a huge array or object, use `streamArray()` or `streamObject()`, because `streamValues()` builds it as a single value.

## Edit a document

To edit a document without assembling it, put a token filter before [Stringer](Stringer), which writes the tokens as JSON text:

| jq filter      | Stages                                                     |
| -------------- | ---------------------------------------------------------- |
| `del(.meta)`   | `ignore({filter: 'meta'}), stringer()`                     |
| `.meta = null` | `replace({filter: 'meta', replacement: null}), stringer()` |
| `{users}`      | `filter({filter: 'users'}), stringer()`                    |
| `pick(.users)` | `filter({filter: 'users'}), stringer()`                    |

The two tools use the word _pick_ differently. In jq, `pick(.users)` keeps the surrounding object, and its counterpart is [Filter](Filter). The `pick()` filter of `stream-json` returns the value alone, and its counterpart is `.users`.

## Imports

The stages come from these modules:

```js
import {none} from 'stream-chain';
import take from 'stream-chain/utils/take.js';
import {filter} from 'stream-json/filters/filter.js';
import {ignore} from 'stream-json/filters/ignore.js';
import {pick} from 'stream-json/filters/pick.js';
import {replace} from 'stream-json/filters/replace.js';
import {streamArray} from 'stream-json/streamers/stream-array.js';
import {streamObject} from 'stream-json/streamers/stream-object.js';
import {streamValues} from 'stream-json/streamers/stream-values.js';
import {stringer} from 'stream-json/stringer.js';
```

## Differences

- **Missing properties:** jq returns `null` for a property that doesn't exist. A pipeline returns nothing. For example, `.users[].city` gives three results in jq and two in a pipeline, because Dana has no `city` property.
- **Assignment:** `.meta = null` adds the property in jq when it is missing. The `replace()` filter changes only a property that exists.
- **Paths:** a path is a string of keys and array indexes joined with a period, such as `users.0.name`. To match any index, use a regular expression that starts with `^` and ends with `$`. If your keys contain periods, set the [`pathSeparator` option](FilterBase#options).
- **Many documents in one input:** jq reads them all by default. For the same behavior, use `parser({jsonStreaming: true})`.
- **Aggregates:** for `length`, see [Recipe: counting array items](./Recipe:-counting-array-items). For `reduce`, keep the total in a variable of the `for await` loop.
