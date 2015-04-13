# baasicDynamicResourceRouteService

Baasic Dynamic Resource Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Dynamic Resource Route Service to obtain a needed routes while other routes will be obtained through HAL. By convention, all route services  use the same function names as their corresponding services.



* * *

### baasicDynamicResourceRouteService.find() 

Parses find route which can be expanded with additional options. Supported items are: - `schemaName` - Name of the dynamic resource schema.- `searchQuery` - A string referencing dynamic resource properties using the phrase or BQL (Baasic Query Language) search.- `page` - A value used to set the page number, i.e. to retrieve certain dynamic resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the dynamic resource property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicDynamicResourceRouteService.find.expand({
    schemaName: '<schema-name>', 
    searchQuery: '<search-phrase>'
});
```


### baasicDynamicResourceRouteService.get() 

Parses get route which must be expanded with the name of the previously created dynamic resource schema in the system and the Id of the previously created dynamic resource. Additional expand supported items are:- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicDynamicResourceRouteService.find.expand({
    schemaName: '<schema-name>', 
    id: '<schema-id>'
});               
```


### baasicDynamicResourceRouteService.create() 

Parses create route, this URI template doesn't expose any additional properties.


**Example**:
```js
baasicDynamicResourceRouteService.create.expand({});              
```


### baasicDynamicResourceRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicDynamicResourceRouteService.parse(
	'<route>/{?embed,fields,options}'
).expand(
	{embed: '<embedded-resource>'}
);
```


### baasicDynamicResourceRouteService.permissions.get() 

Parses get permissions route; this URI template should be expanded with the Id of the dynamic resource and name of the dynamic resource schema.


**Example**:
```js
baasicDynamicResourceRouteService.permissions.get.expand({
    id: '<dynamic-resource-id>', 
    schemaName: '<schema-name>'
});               
```


### baasicDynamicResourceRouteService.permissions.update() 

Parses update permissions route; this URI template should be expanded with the Id of the dynamic resource and name of the dynamic resource schema.


**Example**:
```js
baasicDynamicResourceRouteService.permissions.update.expand({
    id: '<dynamic-resource-id>', 
    schemaName: '<schema-name>'
});
```


### baasicDynamicResourceRouteService.permissions.deleteByUser() 

Parses deleteByUser permissions route which can be expanded with additional options. Supported items are:- `schemaName` - Name of the dynamic resource schema.- `id` - Id of the dynamic resource.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified user and dynamic resource item.- `user` - A value which uniquely identifies user for which ACL policy needs to be removed.


**Example**:
```js
baasicDynamicResourceRouteService.permissions.deleteByUser.expand({
    schemaName: '<schema-name>', 
    id: '<dynamic-resource-id>', 
    accessAction: '<access-action>', 
    user: '<username>'
});
```


### baasicDynamicResourceRouteService.permissions.deleteByRole() 

Parses deleteByRole permissions route which can be expanded with additional options. Supported items are:- `schemaName` - Name of the dynamic resource schema.- `id` - Id of the dynamic resource.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified role and dynamic resource item.- `role` - A value which uniquely identifies role for which ACL policy needs to be removed.


**Example**:
```js
baasicDynamicResourceRouteService.permissions.deleteByRole.expand({
    schemaName: '<schema-name>', 
    id: '<dynamic-resource-id>', 
    accessAction: '<access-action>', 
    role: '<role-name>'
});
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - [URI Template](https://github.com/Baasic/uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

