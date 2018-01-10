Following Methods are available:

## Global Operations
**Method** | **Description** | **Details**
---|---|---|
_API._**setConnection**_(domain, secured);_|Set the Endpoint for connection|[Informations](https://github.com/Bizarrus/UserApps-API/wiki/API:-setConnection)
_API._**getEndpoint**_();_|Returns the current Endpoint as `String`|_Not Available_
_API._**canAccess**_();_|Returns `Boolean` value if the current Endpoint is accessible by the AppServer|_Not Available_


## Database Operations
**Method** | **Description** | **Details**
---|---|---|
_API._**single**_(statement, parameters, callback);_|Get a single result from an `table`|
_API._**fetch**_(statement, parameters, callback);_|Get a list result from an `table`|
_API._**count**_(statement, parameters, callback);_|Count results from an `table`|
_API._**update**_(table, reference, parameters, callback);_|Update entries/rows from an `table`|
_API._**remove**_(table, parameters, callback);_|Remove entries/rows from an `table`|
_API._**insert**_(table, parameters, callback);_|Insert a new entrie/row on an `table`|