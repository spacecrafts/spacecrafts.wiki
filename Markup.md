This is the draft and documentation of a simple special purpose markup language used in the game source to describe tooltip and information content.

The markup has five concepts:
* directives `!x`: control how the following block is interpreted
* substitutes `{y}`: identify non textual content through "keys"
  (the keys `{0}`-`{9}` can be used for parameter keys what allows to define templates)
* formatting `+z+`, `*z*`, `_z_`, `` `z` ``: change the text rendering of the enclosed text 
* linkage [`:label`]`:target:`: target is a key name, label the text to show
* escaping: "Escaping" is done by doubling the character in question.
  `::` = `:`, `++` = `+`, `__` = `_` and so forth.
  Alternatively `{ ` ... ` }` with white-space on the inside can be used to mark text that should stay as it is. `{ do not interpret + here  }`

## Directives
* can have options stated directly after the directive (until the end of the line)
* tabs separate "columns" (the meaning of column depends on the directive)
* empty lines separate "rows" (meaning depends on directive)
* a directive starting at the beginning of the line ends at the next directive or letter at the beginning of a subsequent line.
* a directive starting in the middle of the line ends with the end of the line or the next tab 

### Table `!#`

    !# [options]

###### Column Width
Width is given in pixel if no unit is specified or `%`. `*` stands for the _rest_.

    !# 100 * 50%

Creates a table with 3 columns: 

1. 100px, 
2. rest of the available width
3. half of the total width.

A sample table

    !# 50% 50%
    	+Header 1+	+Header 2+

    	row 1 1		row 1 2

    	row 2 1		row 2 2
    	with _more_ 	also here
    	lines		{:D}

###### Horizontal Alignment
Horizontal alignment is given in the options as well:

* left: `!# <50% <50%` (also the default)
* right: `!# 50%> 50%>`
* centre: `!# <50%> <50%>`

Different columns can of course have different alignments.

###### Vertical Borders
Columns can also get vertical divider lines via options:

    !# | 50%> | 50% |

This renders a table with two columns, first right aligned, second left aligned with vertical lines left to the first, right to the second and between them. To get stronger dividers use more `|`s:

    !# | 50%> || 50% |


### Bullets `!*`

    !* A B C
    !A foo
    !B bar

### Headings `!=`

## Formatting

* Headings `+text+`
* **bold** `*text*`
* _italic_ `_text_`
* `mono` `` `text` ``

For mattings can **not** be nested.

Maybe use separation of layout and content with placeholders marking positoons.

```
!#
!   |   A   |    B  |   C  |

!A 50%

whatever

!B 30%

whatever

!C 20%

whatever
!
```
(`!` ends the block)

This does not read as nice in the markup but does scale/nest well.
One also can use wildcards for "all further rows/columns"
Also it allows to set options for the block at the block directive and those meant for the cells at the placeholders/marker directives.