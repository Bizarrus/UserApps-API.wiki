```javascript
API.setConnection(domain, secured);
```

**Variable** | **Default** | **Type** | **Description**
---|---|---|---
**domain**|`<YourDomain>`|`String`|The Endpoint for the connection
**secured**|`true`|`Boolean`|Is the connection secured with `HTTPS/SSL`?

## Examples
```javascript
API.setConnection('api.example.tld', true);
```
**Result:** The `API` will connect to `https://api.example.tld/`
```javascript
API.setConnection('sudomain.myapp.tld', false);
```
**Result:** The `API` will connect to `http://sudomain.myapp.tld/`