# Positions: the API shape toml and yaml share

A second entry point beside `parse`, and a second tree beside `Value`. `parse`, `Value` and `Entry` do not change.

```sysl
parse_located(src: Source) -> Result[Node, Diagnostic]

struct Node
    value: Value            // the ordinary value, whole: what `parse` would have given for this part
    span: Span              // sh.sysl.parsing's Span, in bytes of `src`
    fields: Buf[Field]      // one per entry, in order; empty unless `value` is a table
    items: Buf[Node]        // one per element, in order; empty unless `value` is an array

    get(self, key: string) -> Option[Node]      // the names Value has, answering a Node
    at(self, i: usize) -> Option[Node]
    field(self, key: string) -> Option[Field]   // for the key's own span

struct Field
    key: string
    key_span: Span
    node: Node
```

Use:

```sysl
val doc = parse_located(src)?
val title = doc.get("title").unwrap()

title.value match
    Str(s) -> ...
    _ -> print(error(title.span, "'title' must be a string").render(src))
```

## Why not a span on `Entry` or in `Value`

- Consumers build `Entry(key, value)` and `Str(s)` themselves (juicer, skitter). A value made by a program has no
  position, so the field would be a lie or an `Option` everywhere, and every such call would break.
- A span on `Entry` misses array elements and the root. A span in every `Value` variant spoils every `match`.
- A side table keyed by path makes the caller rebuild paths, and quoting them is error-prone.

`Node.value` is a plain `Value`, so a located document can be handed to code that knows nothing of positions.

## What a span covers

- A scalar: exactly its source text, delimiters included, no blanks or comment around it.
- An inline collection: from its opening bracket to its closing one.
- A key: its own text, quotes included; for a dotted key, that part alone.
- The root: the whole document.
- toml only: a table made by `[a.b]` spans that header, brackets included, and its key is `b` in it. One that is only
  implied (`a` there) or made by a dotted key spans the key part that first named it. An array of tables spans its first
  `[[header]]`, and each element spans its own.

## For yaml

- `Entry.key` is a `Value` there, so make `Field` `key: Node, node: Node`: the key's span is `key.span`, with no
  `key_span`. `field(key: string)` and `get(key: string)` match as `Value.get` does.
- `Span` is in BYTES. libyaml's `mark.index`, like its `column`, counts characters, so check it with a non-ASCII
  document and convert. A leading BOM also needs a test.
- libyaml ends a block collection's end event at the next token, so trim the end back to the last child's end.
- An alias: suggest the `*alias` as the span of the node, with its children keeping the spans of the anchored text.
- A null that was not written (`a:`) has an empty span where it would be; the diagnostic draws one caret for that.
- `Located` is already the event type in yaml, which is why the tree's type is called `Node`.
- One reader builds both trees, so that `parse` and `parse_located` cannot disagree.
