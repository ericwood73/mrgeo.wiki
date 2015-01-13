##_MrsPyramid Format_

MrsPyramid is the data storage format for imagery within MrGeo.


MrsPyramid is based on the Tile Mapping System (TMS) concept described in [_Tile-Based Geospatial Information Systems - Principles and Practices_, John T. Sample & Elias Ioup](http://www.springer.com/computer/database+management+%26+information+retrieval/book/978-1-4419-7630-7)

<p align="center"><img src="images/TMS-picture.png" alt="TMS Tiling Scheme" width=400px/></p>

A MrsPyramid consists of metadata and a series of MrsImage levels.  Levels 

<img src="images/TMS-picture.png" alt="TMS Tiling Scheme" width=400px/>

Ingested images are reprojected and stored as WGS-84 (EPSG:4326).  They are also resized to the next highest (smaller pixel-size) zoom level.  Images created through map-algebra will always use the highest zoom level of any input imagery.

Images can be any combination of pixel types, number of bands, and sample types (banded, interleaved, etc.).  _However, as of now, mapalgebra can only operate on a single band (band 1) of a multi-band image._

Think of a MrsImage as the result of a map/reduce operation.  It is a collection of key/value pairs, with the key being the tile-id, and the value being a Raster. 

**_Gotcha:_ HDFS MrsImages are immutable!  Because they are stored as Hadoop MapFiles, the HDFS version of a MrsImage cannot be changed after it is created!**

Each MrsImage is broken into tiles, based on the zoom level of the image.
This design decision allows fast, efficient serving of tiles in addition to efficient mapping/reducing.
A particular tile x & y for any MrsImage at the same zoom level & tile size has the same geographic area!
This means it is trivial to find the same area in multiple images; they have the same tile id.

**_Gotcha:_  The TMS scheme has pixel (0, 0) being at the lower-left corner (-180°, -90°).  Rasters, on the other hand, have (0, 0) defined as the upper-left corner.  This can lead to upside down images!**


