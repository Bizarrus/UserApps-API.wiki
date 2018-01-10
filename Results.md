```javascript
API.fetch(statement, parameters, callback);
```

**Variable** | **Default** | **Type** | **Description**
---|---|---|---
**statement**|`<MySQL-Query>`|`String`|Your MySQL-Query
**parameters**|`{}`|`Object`|Parameters for your MySQL-Query
**callback**|`<Callback>`|`Function`|Callback with the result

## Returns
The `data` parameter on your `Callback` will return `null` if no rows/entries found or an `Array` with `Objects` with the result.

## Examples
```javascript
API.fetch('SELECT * FROM `yourTable`', {}, function onSuccess(data) {
	if(data === null) {
		// Empty results...
		return;
	}

	data.forEach(function(result) {
		// Your result
	});
});
```
```javascript
API.fetch('SELECT * FROM `yourTable` WHERE `gender`=:gender', {
	gender: 'MALE'
}, function onSuccess(data) {
	if(data === null) {
		// Empty results...
		return;
	}

	data.forEach(function(result) {
		// Your result
	});
});
```