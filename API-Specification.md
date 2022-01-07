# API Guide

This page specifics the behavior of the `model-service` API.

The intended usage of this API: The `client-service` sends a request to these endpoints (hosted by `client-service`), and `client-service` returns a response. 

To launch either service, see their relevant guides.  At this time these services may only be run locally. 

Additionally, expect that this will update over time!  This is just a first pass. 

## Production Endpoints

### `POST /production/predict`
Perform a prediction using the model service. 
#### Request:
```json
{
    'fileToPredict':'<FILENAME>'
}
``` 
#### Response: 
```json
{
    'preduction':'<PREDICTION>'
}
```

## Test Endpoints

### `POST test/ping`
Ping the `model-service` and verify that it is responding to post requests. 

#### Request:
```json
{
    'ping':'ping'
}
```
#### Response: 
```json
{
    'ping':'pong'
}
```


### `POST test/predict`
This endpoint will perform the prediction using a pre-trained model that was included with our data set.

#### Request:
```json
{
    'fileToPredict':'<FILENAME>'
}
```
#### Response: 
```json
{
    'prediction':'<PREDICTION>'
}
```
 

