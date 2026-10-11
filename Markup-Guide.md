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

## Macro
Using macros is a powerful way to dynamically generate content.

Calling a macro works like `[macroname(arg1,arg2...)]`.

You may also invoke them using a multiline syntax:
```
[macroname]{{multiline
argument}}
```
### file
Syntax: `[file(filename.jpg, width=300px, height=300px)]`
width and height are optional.

### youtube
Syntax: `[youtube(link id)]`
Here note that `link id` is the value that comes after `watch?v=` in a Youtube link.

### color
Syntax: `[color(text, color)]`

### br
Syntax: `[br]`
Inserts a line break.

### hr
Syntax: `[hr]`
Inserts a horizontal line.

### dday
Syntax: `[dday(YYYY-MM-DD)]`
Counts the number of days left (or passed) until/from a certain date.

### age, agek
Syntax: `[age(YYYY-MM-DD)]` or `[agek(YYYY-MM-DD)]`
Computes the age of a person. `agek` computes using the Korean age system.

### map
Syntax:
```
[map(x=...,y=...,width=...,height=...,z=...,pin1=x1,y1(,name1),pin2=x2,y2(,name2),...)]
```
Here, x and y are required.

Example:
```
[map(x=33.29714120190063, y=126.28835418456127, width=100%, height=250px)]
```

Note that `pinN` inserts a pin on the map. After a pinN must follow x and y coordinates of the pin. Anything that comes before the next `pinN` is considered the label.

Inserts a map using the Openstreet API.


### pagecount
Syntax: `[pagecount]`

Displays the number of pages on the Wiki.

### syntax
Syntax: `[syntax]{{language, code...}}`

## Table
Any collection of line(s) that start and end with `||` will be rendered as a table. To divide cells, place `||`. For example,
```
|| A || B ||
|| C || D ||
```
will be a 2x2 table.

To define rendering options to table (or cell), add `[...]` to the start of each cell. Options must come before any content inside the cell. Note that you may chain options by putting them back to back.

For example, `||[bgcolor=#eeeeee] Text ||` is valid but `||[bgcolor=#eeeeee] Text [width=300px]||` is not.

### Table level options
These options affect table-wide rendering. They should come at the first cell.
* `tablefloat=(left|center|right)`: Places table on the desired position on the screen.
* `tablebordercolor=...`: Defines border color of the table. Color must be a valid HTML color, such as hex, rgb(...), color name (e.g. `black`).
* `tableborderwidth=...`: Defines border width. Should be a valid HTML width, such as `px` or `%`.
* `tablebgcolor=...`: Alternatively `tablebackgroundcolor`. Defines the table's background color.
* `tablewidth=...`: Defines table's width.
* `tablemaxwidth=...`: To be used with `tablewidth`. Defines the maximum width to which the table can grow (for example, when tablewidth is defined using `%`)
* `tableheight=...`: Defines table's height.
* `nomargin`: Eliminates margin from the table.

### Row level option
This must come at the first cell of the row.
* `rowbgcolor`: Alternatively `rowbackgroundcolor`. Defines background color for the row.

### Cell level option
* `-n` (where `n` is a number): horizontally spans cells. For example, `-2` will cell two cells (or, one to the right). For example,
```
||[-3] Colors||
|| R || G || B ||
```
will be rendered as
<table>
  <tbody>
    <tr>
      <td colspan="3">Colors</td>
    </tr>
    <tr>
      <td>R</td>
      <td>G</td>
      <td>B</td>
    </tr>
  </tbody>
</table>

* `|n` (where `n` is a number): Horizontally spans cells.
* `(` `:` `)`: Aligns cell contents to the left, center, right, respectively.
* `^` `=` `v`: Aligns cell contents to the top, center, bottom, respectively.
* `bgcolor=...`: Defines the cell's border color. Alternatively `backgroundcolor`. If an option provides no option name (e.g. just comes like `[#abcdef]` it will fallback to bgcolor.
* `width=...`: Defines the cell's width.
* `height=...`: Defines the cell's height.

## Parser options
To turn off (or on) categories list at the top of the page, add `Option category on` or `Option category off` to the top of the page.