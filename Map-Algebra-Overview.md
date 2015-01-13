Map algebra is a language used within MrGeo to perform algebraic operations on inputs (e.g. images ingested into MrGeo) to produce an output. The operations will be performed for each pixel of the inputs, utilizing the Hadoop cluster to distribute the computations.

It includes raster math operations like addition, subtraction, division, multiplication, trigonometric functions as well as more complex operations like slope and cost distance. A map algebra script can be as simple as executing a single function on a single input, or it can make use of multiple inputs or chain a series of operations together to execute more complicated computations.

Map algebra can be executed on the command line or through a request to a web service once the MrGeo WAR is deployed to a web server.

For developers needing additional capability, new map algebra functions can be written using Java and included via a plugin mechanism.

Please refer to (TBD) for information on available map algebra functions.