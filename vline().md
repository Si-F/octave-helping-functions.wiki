# vline(xline, varargin)

This function draws vertical lines in plots given a vector `xlines` of abscissas of the lines to draw. Each line can have its custom label but all the other properties are shared between all the lines.

It inherits all the arguments from `line()` with the addition of two new arguments in order to add labels and labels customization:
* `vline(xline, 'label', 'Text') ` adds a label with the text `Text` in the default bottom-right position.
* `vline(xline, 'label', {'A','B','C'})` if xline is a vector, the three lines will have different labels.
* `vline(xline, 'labelpos', 'top-left')` set the position of the label at the top left

And all the arguments from `line()` can be used, e.g. `vline(xline, 'color', 'r', 'linewidth', 2)`.

## Labels and positioning

As shown before, it is possible to add different labels for different lines in such way: `{'A','B','C'}`.

`labelpos` values:
* `top-left`
* `top-right`
* `bottom-left`
* `bottom-right`

