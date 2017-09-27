Cities - GET /states/:state/cities
----
### Example response
```JSON
[
    "Madison",
    "Green Bay"
]
```
### GET /states/:state/cities
Get all cities for a state
### **(May be needed in future)** GET /states/:state/cities/:disasterId,:disasterId...
Get cities for a state that were affected by the disaster ids specified

----

Counties - GET /states/:state/counties
----
### Example response
```JSON
[
    "Dane",
    "Green Bay"
]
```
### GET /states/:state/counties
Get all counties for a state
### **(May be needed in future)** GET /states/:state/counties/:disasterId,:disasterId...
Get all counties for a state that were affected by disaster ids specified

----

Congressional Districts - GET /states/:state/districts
----
### Example response
```JSON
[
    "1234567",
    "7654321"
]
```
### GET /states/:state/districts
Get all congressional districts for a state
### **(May be needed in future)** GET /states/:state/districts/:disasterId,:disasterId...
Get all congressional districts for a state that were affected by disaster ids specified

----

Zip Codes - GET /states/:state/zipcodes
----
### Example response
```JSON
[
    "52205",
    "52505"
]
```
### GET /states/:state/zipcodes
Get all zip codes for a state
### **(May be needed in future)** GET /states/:state/zipcodes/:disasterId,:disasterId...
Get all zip codes for a state that were affected by disaster ids specified

----

Townships - GET /states/:state/townships
----
### Example response
```JSON
[
    "Texas City-League City",
    "Houston"
]
```
### GET /states/:state/townships
Get all townships for a state
### **(May be needed in future)** GET /states/:state/townships/:disasterId,:disasterId...
Get all townships for a state that were affected by disaster ids specified

----

Tracts - GET /states/:state/tracts
----
### Example response
```JSON
[
    "542700",
    "724500"
]
```
### GET /states/:state/tracts
Get all tracts for a state
### **(May be needed in future)** GET /states/:state/tracts/:disasterId,:disasterId...
Get all tracts for a state that were affected by disaster ids specified

----

Disaster Ids - GET /states/:state/disasters
----
### Example response
```JSON
[
    "1234567",
    "7654321"
]
```
### GET /states/:state/disasters
Get all disaster ids
### GET /states/:state/disasters?localetype=city&locales=city1,city2
Get all disaster ids for the cities specified
### GET /states/:state/disasters?localetype=county&locales=county1,county2
Get all disaster ids for the counties specified
### GET /states/:state/disasters?localetype=congrdist&locales=dist1,dist2
Get all disaster ids for the districts specified
### GET /states/:state/disasters?localetype=zipcode&locales=zipcode1,zipcode2
Get all disaster ids for the zip codes specified
### GET /states/:state/disasters?localetype=township&locales=township1,township2
Get all disaster ids for the townships specified
### GET /states/:state/disasters?localetype=tract&locales=tract1,tract2
Get all disaster ids for the tracts specified

----

Summary - GET /applicants/summary
----
Get an applicant data summary
### Query string params
|param|value|
|---|---|
|state|Restrict summary to records in this state (optional)|
|localeType|**city**, **county**, **district**, **zipcode**, **township**, or **tract** (required if locales are present)|
|locales|Comma separated list of locales specified by localeType (required if localeType is present)|
|disasters|Comma separated list of disaster ids (optional)|
|cols|Comma separated list of columns to summarize (required)|

### Example response
```JSON
{
  "col1": 0,
  "col2": 12
}
```
### Notes
- cols are required
- if locales are provided then localeType is required

----

Export - GET /applicants/export
----
Get an export of applicant data
### Query string params
|param|value|
|---|---|
|state|Restrict summary to records in this state (optional)|
|localeType|**city**, **county**, **district**, **zipcode**, **township**, or **tract** (required if locales are present)|
|locales|Comma separated list of locales specified by localeType (required if localeType is present)|
|disasters|Comma separated list of disaster ids (optional)|
|cols|Comma separated list of columns (if no cols are provided then all cols will be returned in response objects)|

### Example response
```JSON
[
  {
    "col1": 0,
    "col2": 12
  },
  {
    "col1": 2,
    "col2": 24
  }
]
```

Authorization (DRGR) - GET /user/:userId
----
```js
{
  "type": "HUD", // Grantee|HUD|Unauthorized
  "headquarters": true, // Only for HUD type
  "disasterIds": [] // List of active disaster ids for user
}
```
- Grantee and HUD users can access the app.  All others are not authorized.
- All authorized users can access the report tab.
- If the user is a HUD headquarters user, then all disaster Ids are allowed for data export, otherwise use disasterId list to limit disaster Id selection on export screen.
