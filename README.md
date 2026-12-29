# scraper — HTML parsing and querying with CSS selectors, in Blood

A command-line tool and library that parses HTML into a tree (a WHATWG-style
tree constructor, not a regex or streaming hack), matches a CSS selector
against every element, and prints what you ask for.

The tree-construction and selector rules follow the WHATWG HTML and Selectors
specifications, so results line up with what browsers do on real markup.

## Usage

```
scraper [options] SELECTOR [FILE ...]
```

- No `FILE`: reads HTML from stdin.
- With files: reads each in turn; stops at the first file with a match.
- Exit status: `0` matched, `1` nothing matched, `2` usage or selector error.

Options:

| Flag | Meaning |
| --- | --- |
| `-H`, `--html` | output HTML of elements (default) |
| `-I`, `--inner-html` | output inner HTML of elements |
| `-a ATTR`, `--attr ATTR` | output attribute value of elements |
| `-c`, `--classes` | output classes of elements |
| `-d`, `--document` | parse input as HTML documents (default) |
| `-f`, `--fragment` | parse input as HTML fragments |
| `-i`, `--id` | output ID of elements |
| `-n`, `--name` | output name of elements |
| `-t`, `--text` | output text of elements |
| `-h`, `--help` | usage |
| `--install-man-page PATH` | write `scraper.1` under `PATH` |

```sh
echo '<ul><li class="a">Foo</li><li>Bar</li></ul>' | scraper -t 'li.a'
# Foo
scraper -H 'a[href^="/docs"]' page.html
```

## Build and test

```sh
blood check
blood test
blood build scraper.main -o ./scraper
```

## Layout

This is a Blood workspace with two packages: `lib/` (the library, package name
`scraper`) and `cli/` (the program, package name `scraper-cli`).

Library (`lib/`):

| File | Role |
| --- | --- |
| `tokenizer.blood` | HTML tokenizer (data / RCDATA / raw text / plaintext, comments, doctype, attributes, entities via `pkg/html`) |
| `tree.blood` | flat node arena with index links (parent / first / last / next / prev) and tree queries |
| `builder.blood` | insertion-mode machinery: open-element stack, active formatting list, adoption agency, foster parenting, scopes |
| `parse.blood` | the HTML tree-construction algorithm (Initial … AfterAfterBody, foreign content) |
| `consts.blood` | tag sets (void, raw text, scope boundaries, SVG/MathML fixups, case-insensitive attributes) |
| `ser.blood` | serialization and entity escaping |
| `html.blood` | the `Html` API: `parse_document`, `parse_fragment`, `element_html`, `inner_html`, `text`, `attr`, … |
| `css.blood` | CSS selector parser (types, `#id`, `.class`, attributes, `:nth-*`, `:not`/`:is`/`:where`/`:has`, groups) |
| `match.blood` | selector matching over the tree |

Program (`cli/`):

| File | Role |
| --- | --- |
| `cli.blood` | getopts-compatible option parsing |
| `app.blood` | reads input, prints matches, embeds the man page |
| `main.blood` | the program entry |

## Using it as a library

Depend on the `lib` package and call the `Html` API:

```sh
blood pkg add github:syn7xx/blood-scraper@v0.2.0 --path lib
```

```blood
let h = scraper.html.parse_document(source)
let root = scraper.html.root_element(h)
let sel = scraper.css.parse("a[href]")?
```

## Testing

```sh
blood test          # unit and integration tests, inline in the modules
```

`lib/tests.blood` runs golden tests: every fixture in `tests/cases/*.html` is
parsed and its serialized root `<html>` element is compared byte-for-byte to the
checked-in snapshot in `tests/golden/*.expected`. These lock in the
tree-construction and serializer behaviour. To refresh a snapshot after an
intentional change, regenerate the `.expected` file from the new output.

`pkg/html` is used only for entity decoding/escaping; parsing, tree building,
selector parsing and matching are implemented here.
