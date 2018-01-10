```javascript
API.count(statement, parameters, callback);
```

**Variable** | **Default** | **Type** | **Description**
---|---|---|---
**statement**|`<MySQL-Query>`|`String`|Your MySQL-Query
**parameters**|`{}`|`Object`|Parameters for your MySQL-Query
**callback**|`<Callback>`|`Function`|Callback with the result

## Returns
The `data` parameter on your `Callback` will return a `Numeric` value.

## Examples
```javascript
API.count('SELECT * FROM `yourTable`', {}, function onSuccess(count) {

});
```
```javascript
API.count('SELECT * FROM `yourTable` WHERE `gender`=:gender', {
	gender: 'MALE'
}, function onSuccess(count) {
	
});
```