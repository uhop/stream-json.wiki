[Oboe.js](https://github.com/jimhigson/oboe.js) loads JSON as a stream and calls you back for each part that matches a pattern. Its README says that the project is archived and recommends looking for other solutions. This page shows how to do the same work with `stream-json`, in a browser and in Node.js.

# What changes

- **You make the request.** Oboe.js takes a URL. A `stream-json` pipeline takes a stream, such as the body of a `fetch()` response or a file.
- **You read the results in a loop.** Oboe.js calls a function for each match. A pipeline is a stream that you iterate, so your code can wait for asynchronous work on each item.
- **A pipeline makes one selection.** An Oboe.js instance takes many patterns. For several selections in one read, split the stream.
- **Only the current item stays in memory.** Oboe.js keeps the whole document unless you return `oboe.drop`.

# Example

The examples use this document:

```json
{
  "total": 3,
  "users": [
    {"name": "Alex", "email": "alex@example.com", "address": {"city": "Austin"}},
    {"name": "Dana", "address": {"city": "Denver"}},
    {"name": "Kai", "email": null}
  ]
}
```

This Oboe.js code handles each user when it arrives:

```js
oboe('https://example.com/users.json')
  .node('!.users.*', user => console.log(user.name))
  .done(() => console.log('done'))
  .fail(({statusCode, thrown}) => console.error(statusCode, thrown));
```

This code does the same with `stream-json`. It runs in browsers and in Node.js:

```js
import {chain} from 'stream-chain/web';
import {pick} from 'stream-json/web/filters/pick.js';
import {parser} from 'stream-json/web/parser.js';
import {streamArray} from 'stream-json/web/streamers/stream-array.js';

try {
  const response = await fetch('https://example.com/users.json');
  if (!response.ok) throw new Error(`HTTP status ${response.status}`);

  const pipeline = chain([response.body, parser(), pick({filter: 'users'}), streamArray()]);
  for await (const {value: user} of pipeline.readable) console.log(user.name);
  console.log('done');
} catch (error) {
  console.error(error);
}
```

If you support a browser that can't iterate a `ReadableStream`, read `pipeline.readable` with its `getReader()` method.

To read a file or another Node.js stream, use the Node.js modules, as in [Recipe: streaming basics](./Recipe:-streaming-basics).

# Patterns

To replace a pattern, put these stages after `parser()`:

| Oboe.js pattern  | Stages                                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------------------------- |
| `!`              | `streamValues()`                                                                                                |
| `!.*`            | `streamObject()`                                                                                                |
| `!.users`        | `pick({filter: 'users'}), streamValues()`                                                                       |
| `!.users.*`      | `pick({filter: 'users'}), streamArray()`                                                                        |
| `!.users[1]`     | `pick({filter: 'users.1', once: true}), streamValues()`                                                         |
| `!.users.*.name` | `pick({filter: /^users\.\d+\.name$/}), streamValues()`                                                          |
| `city`           | `pick({filter: /(^\|\.)city$/}), streamValues()`                                                                |
| `{name email}`   | `pick({filter: 'users'}), streamArray(), item => ('name' in item.value && 'email' in item.value ? item : none)` |

Each result is a `{key, value}` object, and `value` is the node that Oboe.js passes to your callback. The `none` value comes from `stream-chain`.

The patterns differ from filters in these ways:

- A pattern without `!` matches at any depth. A string filter always starts at the root, so use a regular expression to match at any depth.
- Oboe.js also reports matches inside a match. The `pick()` filter takes the outer value whole and doesn't look inside it.
- The `{name email}` pattern finds objects anywhere in a document. The replacement checks the items of one array.
- Oboe.js passes the path of each match. The streamers give you the last part of it as `key` for the array or object that they stream. If you need more of the path, write a [custom streamer](./Recipe:-custom-streamer).

# Methods

These are the replacements for the rest of the API:

| Oboe.js                                 | `stream-json`                                                                                        |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `.done(callback)`                       | The code after the loop                                                                              |
| `.fail(callback)`                       | `try` and `catch` around the loop, and a check of `response.ok`                                      |
| `.start(callback)`, `.header(name)`     | `response.status` and `response.headers`                                                             |
| `this.abort()`                          | `break` in the loop, which also cancels the request                                                  |
| `this.forget()` after a number of items | The `take()` stage from `stream-chain/utils/take.js`                                                 |
| Return `oboe.drop` for a property       | The [Ignore](Ignore) filter before the streamer                                                      |
| Return a replacement                    | A function after the streamer, or the [Replace](Replace) filter                                      |
| Several `.node()` calls                 | A branch for each selection: [Recipe: one source, two pipelines](./Recipe:-one-source-two-pipelines) |

That recipe uses Node.js streams. In a browser, import `fork` from `stream-fork/web`, pass it the `writable` property of each branch, and pipe the tokens to it with `tokens.readable.pipeTo()`. Then read the branches at the same time, for example, with `Promise.all()`.

After `pick()`, paths start at the picked value. For example, to drop the `address` property of each user, put `ignore({filter: /^\d+\.address$/})` between `pick({filter: 'users'})` and `streamArray()`.

The `.path()` event has no direct counterpart. To react before a value is complete, read the tokens of the [Parser](Parser): for example, a `startObject` token arrives before the properties of its object. The `.root()` method has none either, because a pipeline doesn't keep the document.
