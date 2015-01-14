This page provides information about each of the map algebra functions available in MrGeo, including a description of the function and the parameters passed to it.

__Quick Links__
* [Raster Math Operations](#rastermath)
* [Raster Comparison Operations](#rastercomparison)
* [Logical Raster Operations](#logicalraster)
* [Raster Functions](#rasterfunctions)

# Raster Math Operations<a name="rastermath"/>
Standard math operations in MrGeo allow users to form algebraic expressions on input images such as adding images together, subtracting one image from another, performing trigonometric functions on an image, etc... If an input value is nodata, then the output value will also be set to nodata.

The available operations are:
* Addition

    Produces an image with the same type as the input with the most specific type. For example, if one input is int16 and the other is float32, the output will be float32. If the pixel value of one of the inputs is nodata, then the output value of that pixel will be nodata.
```
# Add two images
[myImage1] + [myImage2]
# Add a constant value to every pixel of an input image
[myImage] + 1
# Add multiple images
[myImage1] + [myImage2] + [myImage3]
```
* Subtraction

    Produces an image with the same type as the input with the most specific type. For example, if one input is int16 and the other is float32, the output will be float32. If the pixel value of one of the inputs is nodata, then the output value of that pixel will be nodata.
```
# Subtract one image from another
[myImage1] - [myImage2]
# Subtract a constant value from each pixel of an image
[myIMage1] - 1.0
```
* Division

    Produces an image with the same type as the input with the most specific type. For example, if one input is int16 and the other is float32, the output will be float32. If the pixel value of one of the inputs is nodata, then the output value of that pixel will be nodata.
```
# Divide one image by another another
[myImage1] / [myImage2]
# Divide each pixel value in an image by a constant
[myIMage1] / 2.0
```
* Multiplication

    Produces an image with the same type as the input with the most specific type. For example, if one input is int16 and the other is float32, the output will be float32. If the pixel value of one of the inputs is nodata, then the output value of that pixel will be nodata.
```
# Multiply two images
[myImage1] * [myImage2]
# Multiply each pixel value in an image by a constant
[myIMage1] * 2.0
```
* Unary minus (i.e. negative number)

    Produces an image of the same type as the input where each output pixel is the negative value of the input pixel.
```
-[myImage]
[myImage] * -1.0
```
* Absolute value

    Produces an image of the same type as the input where each output pixel is the absolute value of the input pixel.
```
abs([MyImage])
```
* Sine

    Produces an image of type float32 where the output pixel is the sine of the input pixel value. The input pixel value must be an angle in radians.
```
sin([MyImage])
```
* Cosine

    Produces an image of type float32 where the output pixel is the cosine of the input pixel value. The input pixel value must be an angle in radians.
```
cos([MyImage])
```
* Tangent

    Produces an image of type float32 where the output pixel is the tangent of the input pixel value. The input pixel value must be an angle in radians.
```
tan([MyImage])
```
* isNull

    Produces an image of type byte where each pixel is set to either zero (0) if the corresponding input pixel is the nodata value defined for that image or one (1) otherwise. The output image will not contain any nodata values.
```
isNull([MyImage])
```
# Raster Comparison Operations<a name="rastercomparison"/>
These operations compare each pixel of one image with either the corresponding pixel of another image or a constant (or another expression). The result is a single band image of type byte where the value is zero (0) if the condition is false, and one (1) if it is true. If an input pixel value is nodata, then the output pixel value will be set to nodata.

* Less Than
```
[myImage1] < [myImage2]
[myImage1] lt [myImage2]
[myImage1] < 100.0
[myImage1] lt [100.0]
```
* Less Equal
```
[myImage1] <= [myImage2]
[myImage1] le [myImage2]
[myImage1] <= 100.0
[myImage1] le [100.0]
```
* Greater Than
```
[myImage1] > [myImage2]
[myImage1] gt [myImage2]
[myImage1] > 100.0
[myImage1] gt [100.0]
```
* Greater Equal
```
[myImage1] >= [myImage2]
[myImage1] ge [myImage2]
[myImage1] >= 100.0
[myImage1] ge [100.0]
```
* Equal
```
[myImage1] == [myImage2]
[myImage1] eq [myImage2]
[myImage1] == 100.0
[myImage1] eq [100.0]
```
* Not Equal
```
[myImage1] != [myImage2]
[myImage1] ^= [myImage2]
[myImage1] <> [myImage2]
[myImage1] ne [myImage2]
[myImage1] != 100.0
[myImage1] ^= 100.0
[myImage1] <> 100.0
[myImage1] ne [100.0]
```

# Logical Raster Operations<a name="logicalraster"/>
These operations compare each pixel value of one image with either the corresponding pixel value of another image or a constant value (or an expression that evaluates to an image or constant). A value of zero correlates to false, and any other value correlates to true. The output image is of type byte, and the value is zero (0) if the expression is false and one (1) if true.

It is also important to note that if either input contains a nodata value, the result will also be nodata (which is defined as a byte value 255).
* And
```
[myImage1] && [myImage2]
[myImage1] & [myImage2]
[myImage1] and [myImage2]
```
* Or
```
[myImage1] || [myImage2]
[myImage1] | [myImage2]
[myImage1] or [myImage2]
```
* Xor
```
[myImage1] xor [myImage2]
```

# Raster Functions<a name="rasterfunctions"/>
This section describes map algebra functions that produce raster output. The inputs vary by function, so they are described separately for each function.

## Con Function
Sets the output value of each pixel based on a condition and assignment expressions passed to the function. This is roughly equivalent an if/then/else type of assignment. It can also be called as an if/then/else if/then/else expression with any number of "else if" expressions. The output type will be the most specific data type of all of the input images used in the expressions passed to this operation.

### Syntax
```
# Use con like an if/then/else
#
# if (condition)
# then result = trueAssignment
# else result = falseAssignment
con(condition, trueAssignment, falseAssignment)

# Use con like an if/then/elseif/then/else
# if (condition1)
# then result = trueAssignment1
# else if (condition2)
# then result = trueAssignment2
# else result = falseAssignment
con(condition1, trueAssignment1, condition2, trueAssignment2, falseAssignment)
```

### Parameters
* condition

    Boolean image expression to evaluate
* trueAssignment

    The value to assign to the output pixel if condition evaluates to true for the input pixel. A raster expression can be used here
* falseAssignment

    The value to assign to the output pixel if condition evaluates to false for the input pixel. A raster expression can be used here.

### Examples:
```
# if the source pixel is less than 100, set the output pixel to 0, otherwise set it to 1.
# Note that if any pixel value in myImage is nodata, the output pixel will be nodata
con([myimage] < 100.0, 0, 1)

# if the source pixel is less than 100, set the output pixel to 0, else if it's less than
# 200, set it to 1, otherwise set it to 1.
# Note that if any pixel value in myImage is nodata, the output pixel will be nodata
con([myimage] < 100.0, 0, [myimage] < 200.0, 1, 2)
```
