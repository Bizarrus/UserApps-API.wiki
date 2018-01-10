```javascript
API.single(statement, parameters, callback);
```

**Variable** | **Default** | **Type** | **Description**
---|---|---|---
**statement**|`<MySQL-Query>`|`String`|Your MySQL-Query
**parameters**|`{}`|`Object`|Parameters for your MySQL-Query
**callback**|`<Callback>`|`Function`|Callback with the result

## Examples
```javascript
API.single('SELECT * FROM `yourTable` WHERE `id`=:id', {
	id: 1
}, function onSuccess(data) {
	// Your result
});
```
```javascript
API.single('SELECT * FROM `yourTable` WHERE `col1`=:test AND `col2`=:time', {
	test: 123,
	time: 'NOW()'
}, function onSuccess(data) {
	// Your result
});
```