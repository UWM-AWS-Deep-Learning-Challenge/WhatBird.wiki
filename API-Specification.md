# API Guide

This page specifics the behavior of the `model-service` API.

The intended usage of this API: The `client-service` sends a request to these endpoints (hosted by `client-service`), and `client-service` returns a response. 

To launch either service, see their relevant guides.  At this time these services may only be run locally. 

Additionally, expect that this will update over time!  This is just a first pass. 

## Production Endpoints

### `POST /production/predict`
Perform a prediction using the model service.  Invalid file names should error out with a 5xx error code. 
#### Request:
```json
{
    "fileToPredict":"<FILENAME>"
}
``` 
#### Response: 
```json
{
    "prediction":"<PREDICTION>"
}
```

### `POST /production/get_valid_files`
Return a list of 5 random valid file objects to the `client_service`. Eventually:  return some images with this as well. 

#### Request:
```json
{
}
``` 
#### Response: 
```json
{
    "validFiles":
        {
            "0":{
                    "fileName":"<FILENAME>",
                    "species":"<SPECIESNAME>"
                },
            "1":{
                    "fileName":"<FILENAME>",
                    "species":"<SPECIESNAME>"
                },
            "2":{
                    "fileName":"<FILENAME>",
                    "species":"<SPECIESNAME>"
                },
            "3":{
                    "fileName":"<FILENAME>",
                    "species":"<SPECIESNAME>"
                },
            "4":{
                    "fileName":"<FILENAME>",
                    "species":"<SPECIESNAME>"
                },
        }
}
```

## Test Endpoints

### `POST /test/ping`
Ping the `model-service` and verify that it is responding to post requests. 

#### Request:
```json
{
    "ping":"ping"
}
```
#### Response: 
```json
{
    "pong":"pong"
}
```


### `POST /test/predict`
This endpoint will return an arbitrary prediction. Eventually return an arbitrary image. 

#### Request:
```json
{
    "fileToPredict":"<FILENAME>"
}
```
#### Response: 
```json
{
    "prediction":"(arbitrary prediction)"
}
```

### `POST /test/get_valid_files`
Return a list of 5 predefined file objects.  Eventually return a images as well. 

#### Request:
```json
{
}
``` 
#### Response: 
```json
{
    "validFiles":
        {
            "0":{
                    "fileName":"<FILENAME>",
                    "species":"<SPECIESNAME>"
                },
            "1":{
                    "fileName":"<FILENAME>",
                    "species":"<SPECIESNAME>"
                },
            "2":{
                    "fileName":"<FILENAME>",
                    "species":"<SPECIESNAME>"
                },
            "3":{
                    "fileName":"<FILENAME>",
                    "species":"<SPECIESNAME>"
                },
            "4":{
                    "fileName":"<FILENAME>",
                    "species":"<SPECIESNAME>"
                },
        }
}
```
 

