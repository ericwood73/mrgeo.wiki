# Raster endpoints

## Running Map Algebra

This endpoint initiates a map algebra script that the caller includes in the body of the request. It responds with JSON within which is contained a job id. The caller can use that job id with the job status endpoint to get progress updates and job status in order to determine when it is completed (or failed). After the map algebra is complete, the caller can use the WMS, TMS or raster retrieval endpoints to get the resulting image.

## Retrieving an Image

