```javascript
API.insert(table, parameters, callback);
```

**Variable** | **Default** | **Type** | **Description**
---|---|---|---
**table**|`<MySQL-Table>`|`String`|Your MySQL-Table
**parameters**|`{}`|`Object`|Some data for the new row/entrie
**callback**|`<Callback>`|`Function`|Callback with the result

## Results
The result of your `Callback` is the count of inserted entries/rows.

## Examples
```javascript
API.remove('yourTable', {
	id:		null,
	user_id:	1337,
	number:		999,
	time_created:	'NOW()'
}, function onSuccess(count) {
	// Result
});
```