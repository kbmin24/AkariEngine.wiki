**AkariEngine** uses a wiki markup inspired by that of `MediaWiki` and `the seed engine`.

## Basic Text Markup
* Bold: `'''Bold'''`
* Italic: `''Italic''`
* Underline: `__underline__`
* Strikethrough: `--strikethrough--`
* Superscript: `^^Superscript^^`
* Subscript: `,,subscript,,`
* Large text: `"""Large Text"""`

You can nest basic text markup; for instance, `'''''this is bold italic'''''`.

### Text alignment
* Left: `[(]{{text}}`
* Centre: `[:]{{center}}`
* Right: `[)]{{right}}`

## Heading
```
= h1 =
== h2 ==
=== h3 ===
==== h4 ====
===== h5 =====
```

Since `h1` is quite big, you might want to start from `h2`.

Insert `[toc]` macro anywhere to populate table of contents.

## Footnotes
`[* contents]`

List of footnotes will be automatically populated at the end of page.

## List
```
# Ordered List
# Must contain a space at the beginning
## Multilevel
### List
## Works too
```

```
* Unordered list
** starts with an
* asterisk
```

## Link
`[[Link]]` | `[[Link|Display]]`

AkariEngine will show separate rendering when the link starts with `http(s)`, but the syntax remains the same.

## Quote
`>enter quote here...`
Quotes within quotes are also supported such as,
```
>John Doe said, and I quote:
>>Blah blah blah
>
>Michael, 2026
```
Each line **must not** start with a space.

# Macro
Using macros is a powerful way to dynamically generate content.

Calling a macro works like `[macroname(arg1,arg2...)]`.

You may also invoke them using a multiline syntax:
```
[macroname]{{multiline
argument}}
```
## F\file
Syntax: `[file(filename.jpg, width=300px, height=300px)]`
width and height are optional.

## youtube
Syntax: `[youtube(link id)]`
Here note that `link id` is the value that comes after `watch?v=` in a Youtube link.

## color
Syntax: `[color(text, color)]`


