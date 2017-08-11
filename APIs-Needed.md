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
Get cities for a state that were affected by the disasters

Counties
----
### Example response
```JSON
[
    "Dane",
    "Green Bay"
]
```
### /states/:state/counties
Get all counties for a state
### /states/:state/counties/:disasterId,:disasterId...
Get all counties for a state with disaster numbers

Congressional Districts
----
### Example response
```JSON
[
    "1234567",
    "7654321"
]
```
### /states/:state/districts

### /states/:state/districts/:disasterId,:disasterId...

Disaster Ids
----
### Example response
```JSON
[
    "1234567",
    "7654321"
]
```
### /states/:state/disasters?cities=city1,city2
### /states/:state/disasters?counties=county1,county2
### /states/:state/disasters?districts=district1,district2

Summary
----
### Example response
```JSON
{
  "col1": 0,
  "col2": 12
}
```
### /applicants/summary?state=CT&localeType=city|county|district&locales=locale,locale&disasters=id,id&cols=col1,col2
#### Required
- cols
- if locales are provided then localeType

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
### /applicants/export?state=CT&localeType=city|county|district&locales=locale,locale&disasters=id,id&cols=col1,col2
#### Required
- if locales are provided then localeType
- if no cols are provided then all cols will be returned in response objects

Questions
----
Will we only allow the user to select locales based on disasters selected on reports screen?
Will we only allow the user to select disasters based on locales selected on reports screen? 