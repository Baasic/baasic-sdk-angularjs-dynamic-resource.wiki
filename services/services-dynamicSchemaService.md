# baasicDynamicSchemaService

Baasic Dynamic Schema Service provides an easy way to consume Baasic Dynamic-Schema REST routes. `baasicDynamicSchemaService` functions are not bound to particular dynamic resource schema items but are meant to be used on dynamic resources directly. In order to obtain a needed routes `baasicDynamicSchemaService` uses `baasicDynamicSchemaRouteService`.



* * *

### baasicDynamicSchemaService.routeService() 

Provides direct access to `baasicDynamicSchemaRouteService`.


**Example**:
```js
baasicDynamicSchemaService.routeService.get.expand(expandObject);
```


### baasicDynamicSchemaService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of dynamic resource schemas matching the given criteria.


**Example**:
```js
baasicDynamicSchemaService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : '<name>',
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


### baasicDynamicSchemaService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the specified dynamic resource schema.


**Example**:
```js
baasicDynamicSchemaService.get('<schema-name>')
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicSchemaService.create() 

Returns a promise that is resolved once the create action has been performed, this action creates a new dynamic resource schema item.


**Example**:
```js
baasicDynamicSchemaService.create({
  schema : {
    type : 'object',
    properties : {
      id : {
        title : '<unique-identifier-field>',
        readonly : true,
        hidden : true,
        type : 'string'
      },
      description : {
        type: string
      }
    }
  },
  name : '<schema-name>',
  description : '<description>',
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

Returns a promise that is resolved once the update dynamic resource schema action has been performed, this action updates a dynamic resource schema item. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicDynamicSchemaRouteService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(dynamicSchemaResource);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
dynamicSchemaResource.description = '<description>';
baasicDynamicSchemaService.update(dynamicSchemaResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicDynamicSchemaService.remove() 

Returns a promise that is resolved once the remove action has been performed. This action removes a dynamic resource schema item from the system if successfully completed. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicDynamicSchemaRouteService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(dynamicSchemaResource);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicDynamicSchemaService.remove(dynamicSchemaResource)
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
  id : '<schema-Id>',
  description : '<description>'
})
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

