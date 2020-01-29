# Database configuration
This program requires a database to run properly. Add your db configuration in src/main/resources/application.properties

spring.datasource.url=[YOUR DB URL]
spring.datasource.username=[YOUR USERNAME]
spring.datasource.password=[YOUR DB PASSWORD]

# Building the app
`gradlew bootJar`

Building requires Java 1.8. The jar is generated under build\libs

# Swagger documentation
Available at [YOUR HOST]/swagger-ui.html#/

# Usage
The typical usage flow goes like this:
1.	Program a dataset recording (using curl/postman)
2.	Create a player from the UI (List recordings/create a player)
3.	Control the playback from the UI (List players/control buttons)
 
## Program a dataset recording

### Single URL recording
POST to /record/start/single with JSON body

`{
  "url": [URL to record],
  "period": [recording period in seconds, 0 for a single record],
  "duration": [recording duration in seconds],
  "start": [optional, time of the first record, format YYYY-MM-DDTHH:mm:ssZ],
  "name": [recording name],
  "method": [http method to use, default GET] ,
  "headers": [optional list of headers] ,
  "body": [optional body]
}`

### Multi URL recording
POST to /api/record/start/set with body

`{
  "urlsToRecord": [Array of recording objects, see below],
  "duration": [recording duration in seconds],
  "start": [optional, time of the first record, format YYYY-MM-DDTHH:mm:ssZ],
  "name": [recording name],
  "globalParameters": [Optional array of parameters, see below]
}`

Recording object structure:
`
    {
      "url": [URL to record],
      "parameters": [Optional array of parameters, see below],
      "period": [recording period in seconds, 0 for a single record],
      "body": [optional body],
      "headers": [optional list of headers],
      "method": [http method to use, default GET]
    }
`
### Parameters
It's possible to parametrize the urls to reduce the size of the json body to write. When a parameter is detected in the url, it is replaced by all the matching values found in the json, in the local parameters array and in the globalParametersArray. If there are several parameters in the URL, one url will be recorded for every combination of parameter values.

For instance the following recording object,
`{
  "url": "http://hosttorecord.com/PARAM1?id=PARAM2",
  "period": 10,
  "parameters":[
    {
      "name" : "PARAM1",
      "values" : ["foo", "bar"]
    },
    {
      "name" : "PARAM2",
      "values" : ["123", "456"]
    }
  ]
}
`
will record the urls:
* http://hosttorecord.com/foo?id=123
* http://hosttorecord.com/bar?id=123
* http://hosttorecord.com/foo?id=456
* http://hosttorecord.com/bar?id=456

## Create a player from a recording
Open the app in a browser. Click "list recordings" and then "Create a player".

## Control the player
Open the app in a browser. Click "list players".
* Speed: delta to the offset for every second
* Offset: number of seconds since the beginning of the recording 

## Read the data from the player
The data from the recorded urls is visible at [your host]/watch/[player uuid]/url/[recorded url]
