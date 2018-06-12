## Escape Sequences
`^[` refers to the `ESC` character (ASCII 27).

Sequence | Function
---------|----------
`^[D`    | linefeed (`LF`)
`^[E`    | newline (`CRLF`)
`^[M`    | reverse linefeed
`^[[`    | control sequence introducer (CSI)

### CSI Sequences
Sequence | Function
---------|----------
`^[[A`   | move cursor up
`^[[B`   | move cursor down
`^[[C`   | move cursor right
`^[[D`   | move cursor left
`^[[E`   | move cursor to next line
`^[[F`   | move cursor to previous line
`^[[G`   | move cursor to column
`^[[H`   | move cursor to row, column
`^[[J`   | erase display
`^[[K`   | erase line
`^[[S`   | scroll up
`^[[T`   | scroll down
``^[[` ``| (see `^[[G`)
`^[[a`   | (see `^[[C`)
`^[[d`   | move cursor to row
`^[[e`   | (see `^[[B`)
`^[[f`   | (see `^[[H`)
`^[[m`   | set graphics attribute (SGR)

#### SGR Parameters
Parameter| Function
---------|----------
`0`      | all attributes off
`1`      | bold
`2`      | faint (simulated with color)
`4`      | underline (simulated with color)
`5`      | blink
`7`      | invert colors
`8`      | conceal text
`21`     | bold off
`22`     | faint off
`24`     | underline off
`25`     | blink off
`27`     | invert off
`28`     | reveal (conceal off)
`30-37`  | set foreground color
`39`     | default foreground color
`40-47`  | background color
`49`     | default background color