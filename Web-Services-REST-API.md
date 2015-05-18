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
| color-scale-name | no | The name of the color scale to apply to the image. This can be set to any of the XML file names stored in /mrgeo/color-scales in HDFS without the .xml extension. The default color scales available after installing MrGeo are "AspectColorScale", "brewer-gree-log", "rainbowish", "rainbow-transparent", and "rainbow". This parameter is not used when the output format is tif or geotif. |
| min | no | The minimum value of the color scale range. Defaults to 0.0. Applies when the specified color scale uses Min/Max scaling. |
| max | no | The maximum value of the color scale range. Defaults to 10.0. Applies when the specified color scale uses Min/Max scaling. |
| srs | no | The SRS to use for the output image. The image will be resampled when the SRS parameter is used if the SRS is not EPSG:4326. By default it is EPSG:4326. |
| zoom-level | no | The zoom level of the MrGeo image from which to generate the output image. If not specified, it uses the max zoom level for that image. This is only used for the kml output image type. |

### Description

The HTTP response contains the requested MrGeo image in the specified format based on the query parameters in the HTTP request. When tif/tiff or geotif/geotiff formats are requested, the resulting image contains the raw pixel values from the MrGeo image rather than color scaled pixel values.

# Job Endpoints

## GET /mrgeo/job

Produces application/json

### Query Parameters

| Parameter Name | Required | Description |
| -------------- | -------- | ----------- |
| pagesize | no | Defines the number of jobs to return for each page. Default value is 20. |
| start | no | Specifies the index of the first job to display. Defaults to 1 to show the first page. |

### Description

Returns JSON containing job status information for one page of jobs. The caller controls the page size using the "pagesize" request parameter.

### Response Content

The response JSON looks like:

```
{
  "nextURL": "http://localhost:8080/mrgeo/job?pagesize=1&start=3",
  "jobInfo": [
    {
      "type": null,
      "jobId": 1,
      "statusUrl": "http://localhost:8080/mrgeo/job/1",
      "jobState": {
        "jobFinished": true,
        "startTime": 1431965590281,
        "percent": 100,
        "message": null,
        "duration": 16225,
        "state": "Complete"
      },
      "name": "MapAlgebra job dcj_test",
      "buildPyramid": {
        "taskFinished": true,
        "startTime": 1431965606506,
        "percent": 100,
        "message": null,
        "duration": 18164,
        "state": "Complete"
      }
    },
    {
      "type": null,
      "jobId": 2,
      "statusUrl": "http://localhost:8080/mrgeo/job/2",
      "jobState": {
        "jobFinished": true,
        "startTime": 1431965614082,
        "percent": 100,
        "message": null,
        "duration": 14251,
        "state": "Complete"
      },
      "name": "MapAlgebra job dcj_test",
      "buildPyramid": {
        "taskFinished": true,
        "startTime": 1431965628333,
        "percent": 100,
        "message": null,
        "duration": 16126,
        "state": "Complete"
      }
    }
  ],
  "prevURL": null
}
```

# WMS

# TMS

# Version Information

