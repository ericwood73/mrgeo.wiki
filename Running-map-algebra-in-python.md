# Running Map Algebra in Python

MrGeo includes python bindings that make it simple to execute map algebra functionality within a python script. The python bindings provide functions corresponding to all of the functionality described in the [map algebra reference](Map-algebra-reference) with the same parameters.

## Install pymrgeo

We are working on a pip installer. Coming soon...

## Configuration

### Running against MrGeo installed on the same machine

Make sure that pyspark is accessible by python. The easiest way to do that is to set the PYTHONPATH environment variable to include "$SPARK_HOME/python:$SPARK_HOME/python/lib" so that python can find pyspark.

Also make sure that MrGeo is installed and configured properly.

### Running against a remote MrGeo instance

Coming soon...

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

The map algebra syntax in python is object-oriented as shown in the above sample. An image is initially loaded by calling the MrGeo.load_image function which returns a MrGeo raster object. That object can then be used to invoke any of the raster map algebra functions (like "slope" in the above example). The raster functions also return raster objects which can be used to call other raster functions.

Also of note in using python is that the arithmetic operations (+, -, /, *, and ^ for power) can all be invoked as infix operations on a raster variable - for example:

<pre>
myImage = mrgeo.load_image("my-image")
myNewImage = myImage + 1
</pre>

Also be sure to run the "save" method for any results you wish to save.
