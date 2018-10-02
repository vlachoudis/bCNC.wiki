# SVG support in bCNC

bCNC currently only supports subset of SVG. While this might change in future, it only support paths without transforms. This document will tell you how to prepare SVGs for bCNC.

## SVG Shape does not show in bCNC

Inkscape -> Path -> Object to path
Inkscape -> Path -> Stroke to path

## SVG Shape shows wrongly placed, rotated or sized in bCNC

Select the group and press Ctrl+Shift+G (degroup) and then Ctrl+G (group).

For some objects who have a similar problem, spirals and stars for an example, the quick way is to press Ctrl+Alt+C (stroke to path) 

### Use Inkscape plugin apply-transforms

https://stackoverflow.com/questions/13329125/removing-transforms-in-svg-files

Inkscape -> Extensions -> Modify Path -> Apply Transform