# baasicDynamicResourceService

Baasic Dynamic Resource Service provides an easy way to consume Baasic Dynamic Resource REST API.



* * *

### baasicDynamicResourceService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of dynamic resources.


**Example**:
```js
baasicDynamicResourceService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : "dateCreated",
  orderDirection : "desc",
  search : "searchTerm"
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicDynamicResourceService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the dynamic resource.


**Example**:
```js
baasicDynamicResourceService.get("schemaName", "resourceId")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicResourceService.create() 

Returns a promise that is resolved once the create dynamic resource action has been performed.


**Example**:
```js
baasicDynamicResourceService.create({
  id : "",
  description : "test"  
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicResourceService.update() 

Returns a promise that is resolved once the update action has been performed.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.description = 'updated description';
baasicDynamicResourceService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicResourceService.patch() 

Returns a promise that is resolved once the patch action has been performed.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.description = 'updated description';
existingResource.newField = 'new field added';
baasicDynamicResourceService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicResourceService.remove() 

Returns a promise that is resolved once the remove action has been performed. If the action is successfully completed the dynamic resource is permanently removed from the system.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicDynamicResourceService.remove(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicDynamicResourceService.permissions.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns a list of permissions.


**Example**:
```js
baasicDynamicResourceService.permissions.get({id: "uniqueId", schemaName: "schemaName"})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicResourceService.permissions.update() 

Returns a promise that is resolved once the update permissions action has been performed.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
baasicDynamicResourceService.permissions.update(existingResource)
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
baasicDynamicResourceService.permissions.removeByUser("read", "userName", existingResource)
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
baasicDynamicResourceService.permissions.removeByRole("read", "role name", existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

