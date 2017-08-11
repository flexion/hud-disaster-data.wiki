Cities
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
### GET /states/:state/cities/:disasterId,:disasterId...
Get cities for a state that were affected by the disaster ids specified

Counties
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
### GET /states/:state/counties/:disasterId,:disasterId...
Get all counties for a state that were affected by disaster ids specified

Congressional Districts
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
### GET /states/:state/districts/:disasterId,:disasterId...
Get all congressional districts for a state that were affected by disaster ids specified

Disaster Ids
----
### Example response
```JSON
[
    "1234567",
    "7654321"
]
```
### GET /states/:state/disasters?cities=city1,city2
Get all disaster ids for the cities specified
### GET /states/:state/disasters?counties=county1,county2
Get all disaster ids for the counties specified
### GET /states/:state/disasters?districts=district1,district2
Get all disaster ids for the districts specified

Summary
----
### Example response
```JSON
{
  "col1": 0,
  "col2": 12
}
```
### GET /applicants/summary?state=CT&localeType=city|county|district&locales=locale,locale&disasters=id,id&cols=col1,col2
Get an applicant data summary
### Notes
- cols are required
- if locales are provided then localeType is required

Export
----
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
### GET /applicants/export?state=CT&localeType=city|county|district&locales=locale,locale&disasters=id,id&cols=col1,col2
Get an export of applicant data
### Notes
- if locales are provided then localeType is required
- if no cols are provided then all cols will be returned in response objects

Questions for Paul
----
Will we only allow the user to select locales based on disasters selected on reports screen?
Will we only allow the user to select disasters based on locales selected on reports screen?
