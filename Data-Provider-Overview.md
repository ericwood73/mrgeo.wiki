# Introduction

The data provider architecture provides an abstraction layer that enables MrGeo core code to read and write data without having to know the underlying data storage mechanism. Using this approach, images can be stored in HDFS or Accumulo, and it does not affect how the MrGeo code reads and writes those images. Some images can reside in HDFS and some in Accumulo and MrGeo can use them both.

The architecture abstracts the following data providers:

 * MrsImage data provider
 * Vector data provider
 * AdHoc data provider
 * IngestImage data provider

# MrsImage Data Provider

Abstracts access to MrsImages, including constructing InputFormat and OutputFormat for map/reduce jobs, reading/writing metadata and reading/writing tiles. This approach allows each specific provider to fully determine how MrsImages are stored. This means that providers can fully leverage the Hadoop InputFormat and OutputFormat capabilities provided by the technology they are abstracting.

It also allows each provider to optimize the performance of storing and retrieving images specifically as it makes sense for the underlying technology.

# Vector Data Provider

Abstracts access to vector data, including constructing InputFormat and OutputFormat for map/reduce jobs and reading/writing vector data. All vector data is converted to the MrGeo Geometry class so that MrGeo core code works with vector data consistently, regardless of the underlying data provider being used. Each type of provider can fully leverage the Hadoop InputFormats and OutputFormats available to them for optimal performance and ease of coding.

While the interface contains hooks for writing vector data and constructing a Hadoop OutputFormat, that functionality is not currently used in MrGeo nor implemented in the existing vector data providers.

# AdHoc Data Provider

This data provider is used by the MrGeo core code to persist "ad hoc" data - in other words data that is not a MrsImage or vector. It consists of a collection of persisted resources that can be dynamically added (optionally with a specific name), and those resources can be in any format. A typical usage is in a map/reduce job where the driver creates an AdHoc provider and stored its name into the map/reduce job configuration. Mappers and/or reducers can instantiate the AdHoc provider from that name and either add resources to it or use resources already stored in it.

An example use case is that when map/reducing over a set of raster operations in map algebra, MrGeo keeps track of statistics across all image tiles in the reducer. To do this, the driver creates an ad hoc data provider and configures its name into the map/reduce job. Each reducer uses the ad hoc provider's name from the job configuration to instantiate the ad hoc provider. The reducer then adds an anonymous resource to that ad hoc provider to which it writes its statistics in JSON format. When the job completes, the driver then iterates over each of the JSON resources added to that AdHoc provider by the reducers and aggregates the statistics for all of the tiles and stores the results to the MrsPyramid metadata file.

# IngestImage Data Provider
