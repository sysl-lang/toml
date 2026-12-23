# toml

TOML v1.0.0, read into a sysl value.

```sysl
import sh.sysl.toml.parse
import sh.sysl.parsing.source_of

val src = source_of("config.toml", text)

parse(src) match
    Ok(v) -> println(v.get("server").unwrap().get("port").unwrap().as_int().unwrap())
    Err(d) -> println(d.render(src))
```

```
dependencies {
  toml { git = "github.com/sysl-lang/toml", version = "0.3.0" }
}
```

The coordinate names the package, `toml`; the module a program imports is `sh.sysl.toml`. Naming the
coordinate alone reaches `sh.sysl.parsing` too, since imports are transitive — which a caller needs,
because `parse` takes a `Source` and answers with a `Diagnostic`.

## What it is

A reader. `parse` takes the whole document and answers with a `Value`, which is always a table, or
with the first thing wrong with it. There is no writer yet.

The tree owns itself: a table is a `Buf[Entry]` and an array a `Buf[Value]`, with no reference
anywhere, so every walk over a document is an ordinary `match` and nothing has to be dereferenced
first. That is `sysl-lang/json`'s shape, deliberately — the two formats are read for the same reason,
and a program that handles both should not have to learn two idioms.

```sysl
enum Value
    Str(s: string)
    Int(n: long)
    Float(x: real)
    Bool(b: bool)
    OffsetDateTime(dt: DateTime, offset: Offset)
    DateTime(dt: DateTime)
    Date(d: Date)
    Time(t: Time)
    Arr(items: Buf[Value])
    Table(entries: Buf[Entry])
```

Entries keep the order they were written in, so `get` is a linear scan. That is the right trade for
the sizes TOML is used at — it is a configuration format, and nobody writes a thousand keys into one
table.

## Where a value was written

`parse_located` reads the same documents and keeps the position of every part, so a program can say
which line is wrong:

```sysl
import sh.sysl.parsing.{error, source_of}
import sh.sysl.toml.{Str, parse_located}

val src = source_of("site.toml", "# site\ntitle = 3\n")

parse_located(src) match
    Ok(doc) -> doc.get("title") match
        Some(title) -> title.value match
            Str(s) -> println(s)
            _ -> println(error(title.span, "'title' must be a string").render(src))
        None -> println(error(doc.span, "there is no 'title'").render(src))
    Err(d) -> println(d.render(src))
```

```
error: 'title' must be a string
 --> site.toml:2:9
  |
2 | title = 3
  |         ^
```

It answers a `Node`, which is a `Value` with its `Span`, a scalar's `text` and, for a table or an array,
the nodes inside:

```sysl
struct Node
    value: Value
    span: Span
    text: Option[string]
    fields: Buf[Field]
    items: Buf[Node]

struct Field
    key: string
    key_span: Span
    node: Node
```

`get(key)` and `at(i)` answer nodes the way `Value`'s answer values, and `field(key)` answers the
`Field`, for pointing at the key rather than at its value. `value` is whole at every level, so any part
of a located document can be passed to code that takes a plain `Value`. `fields` is empty for anything
but a table, and `items` for anything but an array.

| what | its span |
|---|---|
| a scalar | its own text, delimiters included |
| an array or an inline table | from its opening bracket to its closing one |
| a key | its own text, quotes included; one part of a dotted key or a header |
| a table a header defines | the header, `[a.b]` |
| an element of an array of tables | its own `[[header]]`; the array's span is the first of them |
| a table that is only named, `a` in `[a.b]` or `a.b = 1` | the key part that first named it |
| the document | all of its text |

Spans are byte offsets into the `Source`. `Value` and `Entry` carry no positions, because a program also
builds those itself and such a value was never written anywhere.

## The text a scalar was written as

`version = 1.10` is the float 1.1, and the version is `1.10`. A located node has both:

```sysl
val version = doc.get("version").unwrap()

version.value.as_float()    // Some(1.1)
version.text                // Some("1.10")
```

`text` is the name and type `sysl-lang/yaml` uses, so code over either reads alike.

| what was written | its `text` |
|---|---|
| a number: `+1_000`, `0x1F`, `0o755`, `6.02e+23`, `1.10`, `-inf`, `nan` | the same characters: sign, prefix, underscores, a fraction's trailing zeros and a radix form's leading ones |
| `true`, `false` | `true`, `false` |
| a date or a time: `1979-05-27 07:32:00.123456789z` | the same characters, with its separator, the case of `T` and `Z`, and every digit of the fraction |
| a string, of any of the four forms | what is inside the quotes, **decoded**: the string that is in `value` |
| an array or a table, however it was made | `None` |

For everything but a string the text is exactly what `span` covers. For a string, `span` covers the quotes
and the escapes as written, so slicing the source is how to get those. The value is unchanged by any of
this: `1.1` and `1.10` are the same float. Only `parse_located` keeps the text; `Value` has none, for
the reason it has no span, and `parse` spends no time making it.

An integer outside the signed 64-bit range is refused with a diagnostic, in every base.

## The dates are `sysl.time`'s, and there are four of them

TOML has four date and time types and this keeps them apart, because collapsing them would answer a
question the document did not ask: an offset date-time knows where on the planet it was written, and
a local date-time is not a point on the timeline until somebody supplies a zone.

`OffsetDateTime` keeps the offset it was written with rather than folding to an `Instant`.
`1979-05-27T00:32:00-07:00` and `1979-05-27T07:32:00Z` are the same instant and are not the same
document. `to_instant` is one call away for the other question.

## v1.0.0, and not the draft

This reads **TOML v1.0.0**, the released specification, and nothing else. TOML 1.1 has been a draft
for years — `toml-test` ships it as a separate list of files for that reason — and a package that
pinned to it would be promising something the specification has not settled. If 1.1 is released the
delta is small: optional seconds, newlines and trailing commas in inline tables, and the `\e` and
`\xHH` escapes, which `sh.sysl.parsing` already reads.

## Conformance

Every document in `toml-test`'s TOML 1.0.0 corpus, on the tag this was released at:

| | |
|---|---|
| valid documents accepted | **210 / 210** |
| …parsing to the expected value, compared field by field | **210 / 210** |
| invalid documents refused | **501 / 501** |

The value comparison is the half worth stating separately. Accepting a document proves the grammar
ran; only comparing what came out proves it read. Twelve of the corpus's cases disagreed with this
reader on the first run, and every one was a real defect — a lone carriage return taken as a line
ending, `+0xff` accepted, `0_0` read as zero, a dotted key adding to a table that had been written as
a value. All twelve are pinned as tests in `sh/sysl/toml/tests.sysl` under the names `toml-test` gives
them.

## What it needs

`heap = true`, and nothing else — no `os` and no `posix`. A `Source` is made over text the caller
already has, so where the document came from is the program's business. A document's size is not
known until it has been read, which is what the heap is for.

## Building it

```
sysl test .
```
