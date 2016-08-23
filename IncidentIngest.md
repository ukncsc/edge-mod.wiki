## Incident Data Ingest ##

### Overview ###

Incident Data from RTIR can be ingested on a REST end point. CSV files outputted from RTIR can be POSTed to the end point which will 

* Extract information from the CSV file and inbox using the DeDupe inbox processor
* Return a JSON object containing all information, warnings and errors from the validation rules

### End-Point ###

The REST end point is located at: 
````
/adapter/certuk_mod/import/incident_ingest/<username>
````
````<username>```` must be replaced with a valid username within KnowledgeBase. The file will be ingested as if entered by that user.

### Headers ###
For the CSV file to be accepted the HTTP request must have the correct headers:
````
Content-Type: text/csv
Accept: application/json
````
The endpoint will reject the request (http 4xx) if it is not a valid POST request with these headers.

The example python client from the [De-Dupe Wiki](https://github.com/certuk/edge-mod/wiki/De-Depulication/) can be used to ingest incident data into the end point (HTTP headers and end point will need changing)


### Validation Rules ###

Validation done on each incident will be:
* Values for: ID, Status, Created and Resolved exist. If not, the Incident won't be inboxed
* Incidents that have fields with missing values will be indicated in the validation result 
* The column headers in the CSV file need to match those from the RTIR system for the information to be extracted


#### Response ####

The following JSON formats show the difference responses

202 response from a valid CSV file which has been ingested correctly. It returns the count of ingested objects and also any validation results

````javascript
{
  "count": 1,
  "duration": 142,
  "state": "success",
  "messages": [
    "pss:incident-12061a51-7c3f-4890-b865-5677dc85794d - RTIR 535"
  ],
  "validation_result": {
    "pss:incident-12061a51-7c3f-4890-b865-5677dc85794d": {
      "external_id": {
        "status": "INFO",
        "message": "no value provided for external_id"
      }
    }
  }
}
````

Ingesting the same CSV file again:

````javascript
{
  "count": 0,
  "duration": 34,
  "state": "success",
  "messages": [
    "Remaped 1 incidents to existing incidents bashed on hashes"
  ],
  "validation_result": {}
}
````
400 response, an input error on trying to parse a timestamp

````javascript
{
  "count": 0,
  "duration": 66,
  "state": "invalid",
  "messages": [
    "unable to parse date format"
  ],
  "validation_result": {}
}
````


**NOTE:** 

Files will need to have a .csv extension to be correctly parsed by the end point. If files have an .xlsx or .xsl extension, they will need converting before importing.