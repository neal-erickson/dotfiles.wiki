Copy the whole file into clipboard (OSX)

`:%w !pbcopy`

Yank whole file:

`ggyG`

Delete from current line to EOF:

`dG`

Search and replace, globally, with confirmation:

`:%s/search/replace/gc`

- % indicates all lines, leave out for only current line, or send line range e.g. `14,20`
- `g` means global/repeated (not just first)
- `c` means confirm before changing

Insert into multiple lines at once:

- `Ctrl-V` for visual block mode
- Select range with motions
- `Shift-i` (I)
- Type whatever to prepend (will not always preview)
- `Esc` will insert

