# API Guide

This page specifics the behavior of the `model-service` API.

The intended usage of this API: The `client-service` sends a request to these endpoints (hosted by `client-service`), and `client-service` returns a response. 

To launch either service, see their relevant guides.  At this time these services may only be run locally. 

Additionally, expect that this will update over time!  This is just a first pass. 

## Production Endpoints

### `POST /production/predict`
Perform a prediction using the model service.  

Invalid file names should error out with a 5xx error code.  File paths should point to a bird picture in the `data/valid` directory. 

The model service will return the three classes with the highest confidence value. 
#### Request:
```json
{
    "fileToPredict":"<FILEPATH>"
}
``` 
#### Response: 
```json
{
    "results" : {
        "0" : {
            "species" : "<SPECIES_NAMES>",
            "confidence" : "<CONFIDENCE>",
            "filePath" : "PATH"
 
        },
        "1" : {
            "species" : "<SPECIES_NAMES>",
            "confidence" : "<CONFIDENCE>",
            "filePath" : <PATH> 
        },
        "2": {
            "species" : "<SPECIES_NAMES>",
            "confidence" : "<CONFIDENCE>", 
            "filePath" : "PATH"
        },
    }
}

{
    "results" : {
        "0" : {
            "species" : "CARDINAL",
            "confidence" : "99", 
        },
        "0" : {
            "species" : "AMERICAN COOT",
            "confidence" : "01", 
        },
        "0" : {
            "species" : "EMPEROR PENGUIN",
            "confidence" : "01", 
        },
    }
}
```

### `POST /production/get_valid_files`
Return a list of n random valid file objects to the `client_service`. Eventually:  return some images with this as well. 

Model-Service:  Index the entire list of files in the `data/valid` dir.  Grab n random file paths, send them back.  You can either scan the image dirs directly or use `data/valid_birds.csv`.

#### Request:
```json
{
    "numberOfFiles" : "<NUMBER_OF_FILES_TO_REQUEST>"
}
``` 
#### Response: 
```json
{
    "0" : {
        "path":"<PATH>"
    },
    "1" : {
        "path":"<PATH>"
    },
    "2" : {
        "path":"<PATH>"
    },
    "3" : {
        "path":"<PATH>"
    },
    "4" : {
        "path":"<PATH>"
    },
    "n" : {
        "path":"<PATH>"
    }

}
```
```
{}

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
    "fileToPredict":"<FILEPATH>"
}
```
#### Response: 
```json
{
    "results" : {
        "0" : {
            "species" : "CARDINAL",
            "confidence" : "99",
            "filePath"  : <PATH> 
        },
        "0" : {
            "species" : "AMERICAN COOT",
            "confidence" : "01", 
            "filePath" : <PATH>
        },
        "0" : {
            "species" : "EMPEROR PENGUIN",
            "confidence" : "01", 
            "filePath" : <PATH>
        },
    }
}
```

### `POST /test/get_valid_files`
Return a list of 5 predefined file objects.

#### Request:
```json
{
    "numberOfFiles" : "<NUMBER_OF_FILES>"
}
``` 
#### Response: 
```json
{
    "0" : {
        "path":"<PATH>"
    },
    "1" : {
        "path":"<PATH>"
    },
    "2" : {
        "path":"<PATH>"
    },
    "3" : {
        "path":"<PATH>"
    },
    "4" : {
        "path":"<PATH>"
    },
}
```
 

