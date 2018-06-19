# Parsing

Parsers of 0.x produced a low-level token stream, which was then assembled in a high-level token stream by `Streamer` and optionally values were packed by `Packer`. It turned out that the vast majority of projects used those three components together. So for performance reasons `Combo` was created, which logically combined all three of them.

In 1.x [Parser](Parser) serves the same function as `Combo` 0.x, and uses similar options. It can emulate a parser + `Streamer` + `Packer`, or a parser + `Streamer`, but not an old parser alone. Using a low-level token stream helped to debug non-conformant JSON files. With 1.x it is suggested to use external JSON validators to debug syntax problems.

The streams produced by `Parser` 1.x and `Combo` 0.x are nearly identical, so existing custom components can be reused. The difference is that `Parser` 1.x can skip streaming values completely (controlled by `streamValues`, `streamKeys`, `streamStrings`, and `streamNumbers` flags). By default, it produces both streaming and packed version of values.

```js
const parser1 = new Parser();
// produces a stream like that:
// {name: 'startString'}
// {name: 'stringChunk', value: 'a'} // zero or more
// {name: 'stringChunk', value: 'b'}
// {name: 'endString'}
// {name: 'stringValue', value: 'ab'} // packed value

const parser2 = new Parser({packStrings: false});
// produces a stream like that:
// {name: 'startString'}
// {name: 'stringChunk', value: 'a'} // zero or more
// {name: 'stringChunk', value: 'b'}
// {name: 'endString'}

const parser3 = new Parser({streamStrings: false});
// produces a stream like that:
// {name: 'stringValue', value: 'ab'} // packed value

// old Combo cannot do the latter case
```

# Filtering

`Filter` 0.x is nearly identical to [Filter](Filter) 1.x. One big difference is the old Filter assumed that keys fit memory, and packed them automatically. The new `Filter` doesn't do that but assumes that an upstream produces packed key values if a filter function requires them.

# Streaming

# Miscellaneous

## `Assembler`

Both versions of `Assembler` are logically identical. The major difference is that [Assembler](Assembler) 1.x has more public properties and methods.

## `Stringer`

Both versions of `Stringer` are logically identical. The major difference is that [Stringer](Stringer) 1.x has more options for customizing its behavior.

## `Emitter`

Both versions of `Emitter` are logically identical.


