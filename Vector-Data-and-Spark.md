# Handling Vector Data in Spark

## Overview
The following class diagram shows the design for handling vector data within map algebra as a result of the transition to running map algebra within Apache Spark. At the core of vector data processing within map algebra is a map op named VectorMapOp. This is the base class to be extended by any map op that produces vector data. It is also used by any map op that makes use of vector data as an input.

The VectorDataMapOp extends the VectorMapOp because it produces (really just exposes) vector data within map algebra. The VectorDataMapOp will use the existing VectorDataProvider functionality to access data from a variety of possible sources (whether they be files in HDFS, GeoWave or in-memory).

Map ops that require vector data as input, such as the rasterize vector map op will obtain VectorRDD and VectorMetadata from a VectorMapOp vector map op in order to gain access to the actual vector data for processing.

## Diagram

