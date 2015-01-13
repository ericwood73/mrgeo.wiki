This page provides information about the overall syntax for map algebra and each of the map algebra functions available in MrGeo, including a description of the function and the parameters passed to it.

## Syntax

### Inputs
When using a MrsPyramid image as an input, the image name should be surrounded in square brackets as in:
```
[myimage] + 1
```
which produces an image in which each pixels is one larger than the corresponding pixel from the "myimage" input image.

### Assignment
You can use variable assignment to retain intermediate results and subsequently pass those results into subsequent operations. For example:
```
s1 = [myimage] + 1
d1 = s1 / 2
```
