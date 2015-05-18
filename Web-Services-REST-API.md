# Raster Endpoints

## Map Algebra

PUT /mrgeo/raster/{image name}/mapalgebra

Consumes text/plain

Produces application/json

### Query Parameters

| Parameter Name | Required | Description |
| -------------- | -------- | ----------- |
| protectionLevel | No | Sets the protection level of the output image. |

### Description

Use this endpoint to execute a map algebra script that produces an image. The request content should be set to the map algebra script to execute. This endpoint submits a job to the server and returns JSON containing information about that job. The caller can then use the job endpoints to monitor progress and determine when the job completes or fails. If a protectionLevel parameter is provided, that value will be assigned to the output image's protection level.

## Response JSON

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

# Job Endpoints

# WMS

# TMS

# Version Information

