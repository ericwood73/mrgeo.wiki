# Running Map Algebra in Python

MrGeo includes python bindings that make it simple to execute MrGeo map algebra functionality within a python script. This is still in development mode and as such, is not yet hosted in pypi but that will coming soon.

## Install pymrgeo

## Configuration

Make sure that pyspark is accessible by python. The easiest way to do that is to set the PYTHONPATH environment variable to include "$SPARK_HOME/python:$SPARK_HOME/python/lib" so that python can find pyspark.

## MrGeo Python Syntax

The following is a boilerplate python script for running MrGeo map algebra:

<pre>
#!/usr/bin/python

from pymrgeo import MrGeo

# Initialize MrGeo context
print("Initializing")
mrgeo = MrGeo()

mrgeo.start()

# Map Algebra code goes here...

elev = mrgeo.load_image("aster-30m")
result = elev.slope(elev)
result.save("aster-slope-30m")

mrgeo.stop()
</pre>

The MrGeo functions available in python are the same as those in the [map algebra reference](Map-algebra-reference). The syntax is different in that within python, you invoke a raster-based operation in an object-oriented way using a raster variable. That raster variable can be created either by assigning it to "load_image" call as shown in the above sample script, or by assigning it to a raster operation, which is also demonstrated in the above script with the "slope" call.

Also of note in using python is that the arithmetic operations (+, -, /, *, and ^ for power) can all be invoked as infix operations on a raster variable - for example:

<pre>
myImage = mrgeo.load_image("my-image")
myNewImage = myImage + 1
</pre>

Also be sure to run the "save" method for any results you wish to save.
