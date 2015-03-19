# baasicDynamicSchemaService

Baasic Dynamic Schema Service provides an easy way to consume Baasic Dynamic-Schema REST routes. `baasicDynamicSchemaService` functions are not bound to particular dynamic resource schema items but are meant to be used on dynamic resources directly.



* * *

### baasicDynamicSchemaService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of dynamic resource schemas.


**Example**:
```js
baasicDynamicSchemaService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : "name",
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


### baasicDynamicSchemaService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the dynamic resource schema.


**Example**:
```js
baasicDynamicSchemaService.get("name")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicSchemaService.create() 

Returns a promise that is resolved once the create action has been performed.


**Example**:
```js
baasicDynamicSchemaService.create({
  schema : {
    type : "object",
    properties : {
      id : {
        title : "Unique Identifier Field",
        readonly : true,
        hidden : true,
        type : "string"
      },
      description : {
        type: string
      }
    }
  },
  name : "name",
  description : "test",
  enforceSchemaValidation : true
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicSchemaService.update() 

Returns a promise that is resolved once the update dynamic resource schema action has been performed.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.description = "updated description";
baasicDynamicSchemaService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicSchemaService.remove() 

Returns a promise that is resolved once the remove action has been performed. If the action is successfully completed the resource is permanently removed from the system.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicDynamicSchemaService.remove(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicDynamicSchemaService.generate() 

Returns a promise that is resolved once the generate schema action has been performed. Success response returns a schema generated based on json input.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicDynamicSchemaService.generate({
  id : "Unique identifier is handled automatically by the Baasic back - end",
  description : "Dynamic Resource Schema"
})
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

