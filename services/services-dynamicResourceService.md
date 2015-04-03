# baasicDynamicResourceService

Baasic Dynamic Resource Service provides an easy way to consume Baasic Dynamic Resource REST API. In order to obtain a needed routes `baasicDynamicResourceService` uses `baasicDynamicResourceRouteService`.



* * *

### baasicDynamicResourceService.routeService() 

Provides direct access to `baasicDynamicResourceRouteService`.


**Example**:
```js
baasicDynamicResourceService.routeService.get.expand(expandObject);
```


### baasicDynamicResourceService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of dynamic resources matching the given criteria.


**Example**:
```js
baasicDynamicResourceService.find('<schema-name>', {
  pageNumber : 1,
  pageSize : 10,
  orderBy : '<dateCreated>',
  orderDirection : '<asc|desc>',
  search : '<search-phrase>'
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicDynamicResourceService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the specified dynamic resource.


**Example**:
```js
baasicDynamicResourceService.get('<schema-name>', '<dynamic-resource-id>')
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicResourceService.create() 

Returns a promise that is resolved once the create dynamic resource action has been performed, this action creates a new dynamic resource item.


**Example**:
```js
baasicDynamicResourceService.create('<schema-name>', {
  id : '',
  description : '<description>'  
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicResourceService.update() 

Returns a promise that is resolved once the update action has been performed, this action updates a dynamic resource item. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicDynamicResourceRouteService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(dynamicResource);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
dynamicResource.description = '<description>';
baasicDynamicResourceService.update(dynamicResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicResourceService.patch() 

Returns a promise that is resolved once the patch action has been performed, this action patches an existing dynamic resource. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicDynamicResourceRouteService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(dynamicResource);
var uri = params['model'].links('patch').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
dynamicResource.description = '<new-description>';
dynamicResource.newField = '<newfield-value>';
baasicDynamicResourceService.update(dynamicResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicResourceService.remove() 

Returns a promise that is resolved once the remove action has been performed. This action removes a dynamic resource from the system if successfully completed. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicDynamicResourceRouteService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(dynamicResource);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicDynamicResourceService.remove(dynamicResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicDynamicResourceService.permissions.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns a list of dynamic resource permissions.


**Example**:
```js
baasicDynamicResourceService.permissions.get({id: '<dynamic-resource-id>', schemaName: '<schema-name>'})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicResourceService.permissions.update() 

Returns a promise that is resolved once the update permissions action has been performed, this action updates dynamic resource permissions.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
baasicDynamicResourceService.permissions.update(dynamicResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicResourceService.permissions.update() 

Returns a promise that is resolved once the removeByUser action has been performed. This action deletes all ACL assigned to the specified user and dynamic resource.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.					
baasicDynamicResourceService.permissions.removeByUser('<access-action>', '<username>', dynamicResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicResourceService.permissions.update() 

Returns a promise that is resolved once the removeByRole action has been performed. This action deletes all ACL assigned to the specified role and dynamic resource.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.						
baasicDynamicResourceService.permissions.removeByRole('<access-action>', '<role-name>', dynamicResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https:&#x2F;&#x2F;github.com&#x2F;Baasic&#x2F;baasic-rest-api&#x2F;wiki) for detailed information about Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

