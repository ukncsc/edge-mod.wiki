## De-duplication ##

### Overview ###
De-duplicating inboxing is available on a REST end point for bulk ingest of STIX objects. STIX packages are POSTed to the end-point which does 2 things on ingest:
1. Check the database to see if any of the incoming package's observables matching existing observables.  These are then replaced in the package with references to the existing database objects
1. Apply the same CERT validation rules that are applied on data entry and publishing to the incoming package

The response from the end-point is a JSON object. This contains all information, warnings and errors from the validation rules.  If the incoming package contains errors, it will not be inboxed.

### Ingest ###
To ingest data you need to POST the STIX package with valid headers.

#### End-Point ####
The REST end point is located at 
```
/adapter/certuk_mod/import/<username>
```
`<username>` must be replaced with a valid username within KnowledgeBase.  The package will be inboxed as if entered by that user.

#### Headers ####
For the STIX package to be accepted the HTTP request has to have the correct headers.  Below is an example of valid header values
```
Content-Type: application/xml
Accept: application/json
```
The endpoint will reject the request (http 4xx) if it is not a valid POST request with these headers.

#### Python Client 
Here is a code example of a client that streams from a file and POST's it to the endpoint.

```python
#!/usr/bin/env python
import json
import requests


def _get_file_contents(filename):
    with open(filename, 'r') as fd:
        return fd.read()


def _construct_headers():
    headers = {
        'Content-Type': 'application/xml',
        'Accept': 'application/json'
    }
    return headers


def post(endpoint_url, filename):
    data = _get_file_contents(filename)
    headers = _construct_headers()

    response = requests.post(endpoint_url, data=data, headers=headers)
    print "HTTP status: %d %s" % (response.status_code, response.reason)
    print json.dumps(response.json(), indent=4)


post("http://test-lab.breadnats.co.uk/adapter/certuk_mod/import/admin", './example_stix.xml')
```

### Response ####
The following JSON formats shows the differing responses.

202 response from a valid STIX package which has been ingested correctly.  It returns the count of ingested objects and also any validation results:

```json
{
    "count": 15,
    "duration": 192,
    "state": "success",
    "messages": [
        "Dropped 1 envelopes",
        "Merged 11 observables in the supplied package based on hashes"
    ],
    "validation_result": {
        "pss:observable-06e615d6-7c99-4509-a031-5ae40805eb18": {
            "description": {
                "status": "INFO", 
                "message": "No description"
            }, 
            "value": {
                "status": "WARN", 
                "message": "Domain value is invalid TLD"
            }
        }
    }
}
```

or (importing exactly the same package again):

```json
{
    "count": 0,
    "duration": 128,
    "state": "success",
    "messages": [
        "Dropped 1 envelopes",
        "Merged 11 observables in the supplied package based on hashes",
        "Remapped 12 observables to existing observables based on hashes",
        "Dropped 3 objects with matching idrefs"
    ],
    "validation_result": {}
}
```

400 response, An input error which will likely be from malformed data, i.e XML syntax (incorrect STIX package format).

```json
{
    "duration": 121, 
    "state": "invalid", 
    "messages": [
        "Start tag expected, '<' not found, line 1, column 1"
    ],
    "validation_result": {}
}
```

500 response, An internal error from the system.

```json
{
    "duration": 148,
    "state": "error",
    "messages": [
        "'NoneType' object has no attribute 'iteritems'"
    ]
}
```


### De-duplication filters ###

List of De-dupe filters:

1. Observables with matching hashes in the incoming package (Against all namespaces)
2. Observables with matching hashes against ones already in Edge (Against all namespaces) 
3. Incidents with matching hashes in the incoming package (Against all namespaces)
4. Incidents with matching hashes against ones already in Edge (Against all namespaces) 
5. TTPs with matching CAPEC-IDs and titles in the incoming package (SYSTEM namespace only)
6. TTPs with matching CAPEC-IDs and titles against ones already in Edge (SYSTEM namespace only)
7. Exploit Targets with matching CVE-IDs in the incoming package (SYSTEM namespace only)
8. Exploit Targets with matching CVE-IDs against ones already in Edge (SYSTEM namespace only)