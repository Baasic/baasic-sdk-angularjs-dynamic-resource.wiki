# baasicDynamicSchemaRouteService

Baasic Dynamic Schema Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](https://github.com/Baasic/uritemplate-js) by providing it with an object that contains URI parameters. For example `baasicDynamicResourceService` uses `baasicDynamicResourceRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.



* * *

### baasicDynamicSchemaRouteService.find() 

Parses find route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing resource properties using the phrase or query search.- `page` - A value used to set the page size, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicDynamicSchemaRouteService.find.expand({searchQuery: "<search-phrase>"});               
```


### baasicDynamicSchemaRouteService.get() 

Parses get route which must be expanded with the dynamic resource schema name of the previously created resource in the system. Additional expand supported items are:- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicDynamicSchemaRouteService.find.expand({name: "<schema-name>"});               
```


### baasicDynamicSchemaRouteService.generate() 

Parses create route; this URI template doesn't expose any additional properties.


**Example**:
```js
baasicDynamicSchemaRouteService.create.expand({});              
```


### baasicDynamicSchemaRouteService.create() 

Parses create route; this URI template doesn't expose any additional properties.


**Example**:
```js
baasicDynamicSchemaRouteService.create.expand({});              
```


### baasicDynamicSchemaRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicDynamicSchemaRouteService.parse("route/{?embed,fields,options}").expand({embed: "<embedded-resource>"});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

