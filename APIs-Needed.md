Cities
----
### GET /states/:state/cities
Get all cities for a state
### GET /states/:state/cities/:disasterId,:disasterId...
Get cities for a state that were affected by the disasters

County
----
/states/:state/counties
/states/:state/counties/:disasterId,:disasterId...

Congressional District
----
/states/:state/districts
/states/:state/districts/:disasterId,:disasterId...

Disaster Ids
----
/states/:state/disasters?cities=city1,city2
/states/:state/disasters?counties=county1,county2
/states/:state/disasters?districts=district1,district2

Summary
----
/summary?state=CT&localeType=city|county|district&locales=locale,locale&disasters=id,id&cols=col1,col2

Questions
----
Will we only allow the user to select locales based on disasters selected on reports screen?
Will we only allow the user to select disasters based on locales selected on reports screen? 