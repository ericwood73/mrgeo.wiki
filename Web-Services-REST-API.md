# Raster Endpoints

## PUT /mrgeo/raster/{image name}/mapalgebra

Consumes text/plain

Produces application/json

### Query Parameters

| Parameter Name | Required | Description |
| -------------- | -------- | ----------- |
| protectionLevel | No | Sets the protection level of the output image. |

### Description

Use this endpoint to execute a map algebra script that produces an image. The request content should be set to the map algebra script to execute. This endpoint submits a job to the server and returns JSON containing information about that job. The caller can then use the job endpoints to monitor progress and determine when the job completes or fails. If a protectionLevel parameter is provided, that value will be assigned to the output image's protection level.

### Response JSON

```
{
  "type":null,
  "jobId":1,
  "statusUrl":"http://localhost:8080/mrgeo/job/1",
  "jobState":
  {
    "percent":0.0,
    "message":null,
    "jobFinished":false,
    "startTime":1431948964068,
    "duration":0,"state":"Pending"
  },
  "name":"MapAlgebra job dcj_test",
  "buildPyramid":
  {
    "percent":0.0,
    "message":null,
    "startTime":null,
    "taskFinished":false,
    "duration":0,
    "state":null
  }
}
```

The most important pieces of information in the returned JSON are the jobId and statusUrl which can be used to get the ongoing progress of the job itself. Refer to the job REST endpoints for more information. The other fields contain information that is returned from the job endpoints.

## GET /mrgeo/raster/{image name}

Produces image/*

### Query Parameters

| Parameter Name | Required | Description |
| -------------- | -------- | ----------- |
| format | no | Specify png, jpg, tif, geotif, or kml. Defaults to png |
| bbox | no | Provide the bounding box in the requested SRS using comma-separated values minX,minY,maxX,maxY. Default value is the entire world. |
| width | no | The width of the image to return in pixels. Default is 600. |
| height | no | The height of the image to return in pixels. Default is 400 |
| color-scale-name | no | The name of the color scale to apply to the image. Cannot be combined with the color-scale parameter. |
| color-scale | no | Provide the explicit JSON definition for a specific color scale you wish to use. Cannot be combined with color-scale-name. More information below in the description section. |
| min | no | The minimum value of the color scale range. Defaults to 0.0. Applies when the specified color scale uses Min/Max scaling. |
| max | no | The maximum value of the color scale range. Defaults to 10.0. Applies when the specified color scale uses Min/Max scaling. |
| srs | no | The SRS to use for the output image. The image will be resampled when the SRS parameter is used if the SRS is not EPSG:4326. By default it is EPSG:4326. |
| zoom-level | no | The zoom level of the MrGeo image from which to generate the output image. If not specified, it uses the max zoom level for that image. This is only used for the kml output image type. |


### Description

Returns the image in the response content for the MrGeo image specified in the endpoint request based on the query parameters passed in.

When using color-scale, the JSON should be formatted as:
```
{
  "Scaling": "Absolute",
  "ReliefShading": "true",
  "Interpolate": "true",
  "ForceValuesIntoRange": "true",
  "NullColor" : {
    "color": "0, 0, 0",
    "opacity": "255"
  },
  "Colors: : [
    { "color": "10, 10, 10", "opacity": "255" },
    { "color": "20, 20, 20", "opacity": "255" }
  ]
}
```

# Job Endpoints

# WMS

# TMS

# Version Information

