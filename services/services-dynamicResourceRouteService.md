# baasicDynamicResourceRouteService

Baasic Dynamic Resource Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](https://github.com/Baasic/uritemplate-js) by providing it with an object that contains URI parameters. For example `baasicDynamicResourceRouteService` uses `baasicDynamicResourceRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.



* * *

### baasicDynamicResourceRouteService.find() 

Parses find route which can be expanded with additional options. Supported items are: - `schemaName` - Name of the dynamic resource shema.- `searchQuery` - A string referencing resource properties using the phrase or query search.- `page` - A value used to set the page size, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicDynamicResourceRouteService.find.expand({schemaName: "schemaName", searchQuery: "searchTerm"});               
```


### baasicDynamicResourceRouteService.get() 

Parses get route which must be expanded with the resource name of the previously created dynamic resource shema in the system and the Id of the previously created dynamic resource shema. Additional expand supported items are:- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicDynamicResourceRouteService.find.expand({schemaName: "schemaName", id: "uniqueID"});               
```


### baasicDynamicResourceRouteService.create() 

Parses create route, this URI template doesn't expose any additional properties.


**Example**:
```js
baasicDynamicResourceRouteService.create.expand({});              
```


### baasicDynamicResourceRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [github](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicDynamicResourceRouteService.parse("route/{?embed,fields,options}").expand({embed: "embeddedResource"});
```


### baasicDynamicResourceRouteService.permissions.get() 

Parses get permissions route; this URI template should be expanded with the Id of the dynamic resource shema and the dynamic resource shema name.


**Example**:
```js
baasicDynamicResourceRouteService.permissions.get.expand({id: "resourceId", schemaName: "schemaName"});               
```


### baasicDynamicResourceRouteService.permissions.update() 

Parses update permissions route; this URI template should be expanded with the Id of the dynamic resource shema and the dynamic resource shema name.


**Example**:
```js
baasicDynamicResourceRouteService.permissions.update.expand({id: "resourceId", schemaName: "schemaName"});               
```


### baasicDynamicResourceRouteService.permissions.deleteByUser() 

Parses deleteByUser permissions route which can be expanded with additional options. Supported items are:- `schemaName` - Name of the dynamic schema resource.- `id` - Id of the dynamic resource shema.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified user and article resource.- `user` - A value which uniquely identifies user for which ACL policy needs to be removed.


**Example**:
```js
baasicDynamicResourceRouteService.permissions.deleteByUser.expand({schemaName: "schemaName", id: "resourceId", accessAction: "read", user: "username"});               
```


### baasicDynamicResourceRouteService.permissions.deleteByRole() 

Parses deleteByUser permissions route which can be expanded with additional options. Supported items are:- `schemaName` - Name of the dynamic schema resource.- `id` - Id of the dynamic resource shema.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified role and article resource.- `role` - A value which uniquely identifies role for which ACL policy needs to be removed.


**Example**:
```js
baasicDynamicResourceRouteService.permissions.deleteByRole.expand({schemaName: "schemaName", id: "resourceId", accessAction: "read", role: "roleName"});               
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

