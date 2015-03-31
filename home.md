## Dynamic-Resource Module

Baasic AngularJS Dynamic-Resource services and their functions can be found bellow. For further details please check the [API documentation](../../../baasic-rest-api/wiki)

### SDK Documentation
* [Baasic App. Settings SDK Documentation](../../../baasic-sdk-angularjs-app-settings/wiki)
* [Baasic Articles SDK Documentation](../../../baasic-sdk-angularjs-articles/wiki)
* [Baasic Core SDK Documentation](../../../baasic-sdk-angularjs-core/wiki)
* [Baasic Key Value SDK Documentation](../../../baasic-sdk-angularjs-key-value/wiki)
* [Baasic Membership SDK Documentation](../../../baasic-sdk-angularjs-membership/wiki)
* [Baasic Security SDK Documentation](../../../baasic-sdk-angularjs-security/wiki)
* [Baasic Value Set SDK Documentation](../../../baasic-sdk-angularjs-value-set/wiki)

#### baasicDynamicResourceService

Baasic Dynamic-Resource Service provides an easy way to consume Baasic Dynamic-Resource REST API.

Here are a few examples on how to use the `baasicDynamicResourceService`:

```javascript
var id = "4MKkskdd1213mmkk";
baasicDynamicResourceService.get(id)
    .success(function(data) {
        // data variable contains a single dynamic-resource object that match the key/id
    });
```

```javascript
var options = { searchQuery: "<search-phrase>", page: 4, rpp: 3 };
baasicDynamicResourceService.find(options)
    .success(function(data) {
        // data variable contains a collection of dynamic-resource objects that match the filtering parameters
    });
```

For functions such as `update` and `remove` that don't use `baasicDynamicResourceRouteService` for obtaining route templates, routes can be obtained from dynamic-resource (HAL enabled) objects like this:

```javascript
var params = baasicApiService.removeParams(dynamicResourceObject);
var uri = params["model"].links('delete').href;
// i.e. if the dynamicResourceObject had the following id: "4MKkskdd1213mmkk"
// the uri would yield "/resources/4MKkskdd1213mmkk"
```

For more information please visit the [dynamicResourceService](services-dynamicResourceService) documentation.

#### baasicDynamicSchemaService

Baasic Dynamic-Schema Service provides an easy way to consume Baasic Dynamic-Schema REST routes. `baasicDynamicSchemaService` functions are not bound to particular dynamic-resource items but are meant to be used on schema resources directly.

For more information please visit the [dynamicSchemaService](services-dynamicSchemaService) documentation.

#### RouteServices

Baasic Dynamic-Resource Route Services (`baasicDynamicResourceRouteService`, `baasicDynamicSchemaRouteService`) provide Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](../../../uritemplate-js) by providing it with an object that contains URI parameters. For example `baasicDynamicResourceService` uses `baasicDynamicResourceRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.

URI templates can be expanded manually like this:

```javascript
var params = { searchQuery: "<search-phrase>", page: 4, rpp: 3 };
var uri = baasicDynamicResourceRouteService.find.expand(params);
// uri will yield "/resources/?searchQuery=<search-phrase>&page=4&rpp=3"
```

For more information please view the routing service documentaton:
 * [dynamicResourceRouteService](services-dynamicResourceRouteService)
 * [dynamicSchemaRouteService](services-dynamicSchemaRouteService)