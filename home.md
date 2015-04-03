## SDK Documentation
* [Baasic App. Settings SDK Documentation](../../../baasic-sdk-angularjs-app-settings/wiki)
* [Baasic Articles SDK Documentation](../../../baasic-sdk-angularjs-articles/wiki)
* [Baasic Core SDK Documentation](../../../baasic-sdk-angularjs-core/wiki)
* [Baasic Key Value SDK Documentation](../../../baasic-sdk-angularjs-key-value/wiki)
* [Baasic Membership SDK Documentation](../../../baasic-sdk-angularjs-membership/wiki)
* [Baasic Security SDK Documentation](../../../baasic-sdk-angularjs-security/wiki)
* [Baasic Value Set SDK Documentation](../../../baasic-sdk-angularjs-value-set/wiki)

## Dynamic-Resource Module

Baasic AngularJS Dynamic-Resource services and their functions can be found bellow. For further details please check the [API documentation](../../../baasic-rest-api/wiki)

##### baasicDynamicResourceService

Baasic Dynamic-Resource Service provides an easy way to consume Baasic Dynamic-Resource REST API.

* `get` - Gets a single dynamic resource item by Id
* `find` - Finds dynamic resource items by given criteria
* `create` - Creates a new dynamic resource item
* `update` - Updates a dynamic resource item
* `patch` - Patches an existing dynamic resource
* `remove` - Deletes a dynamic resource
* `permissions.*`
 * `get` - Gets dynamic resource permissions
 * `update` - Updates dynamic resource permissions
 * `removeByUser` - This action deletes all ACL assigned to the specified user and dynamic resource
 * `removeByRole` - This action deletes all ACL assigned to the specified role and dynamic resource
* `routeService` - Provides direct access to `baasicDynamicResourceRouteService`

Here are a few examples on how to use the `baasicDynamicResourceService`:

```javascript
var id = "73a22b5d-e5ef-44f2-9c81-a3fb01063f86";
baasicDynamicResourceService.get(id)
    .success(function(data) {
        // data variable contains a single dynamic-resource object that match the key/id
    });
```

```javascript
var options = { searchQuery: "myQuery", page: 1, rpp: 10 };
baasicDynamicResourceService.find(options)
    .success(function(data) {
        // data variable contains a collection of dynamic-resource objects that match the filtering parameters
    });
```

For functions such as `update` and `remove` that don't use `baasicDynamicResourceRouteService` for obtaining route templates, routes can be obtained from dynamic-resource (HAL enabled) objects like this:

```javascript
var params = baasicApiService.removeParams(dynamicResourceObject);
var uri = params["model"].links('delete').href;
// i.e. if the dynamicResourceObject had the following id: "73a22b5d-e5ef-44f2-9c81-a3fb01063f86"
// the uri would yield "/resources/73a22b5d-e5ef-44f2-9c81-a3fb01063f86"
```

##### baasicDynamicSchemaService

Baasic Dynamic-Schema Service provides an easy way to consume Baasic Dynamic-Schema REST routes. `baasicDynamicSchemaService` functions are not bound to particular dynamic-resource items but are meant to be used on schema resources directly.

* `get` - Gets a single dynamic resource schema item by Id
* `find` - Finds dynamic resource schema items by given criteria
* `create` - Creates a new dynamic resource schema item
* `generate` - Generates a schema based on json input
* `update` - Updates a dynamic resource schema item
* `remove` - Deletes a dynamic resource schema item
* `routeService` - Provides direct access to `baasicDynamicSchemaRouteService`

##### RouteServices

Baasic Dynamic-Resource Route Services (`baasicDynamicResourceRouteService`, `baasicDynamicSchemaRouteService`) provide Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](../../../uritemplate-js) by providing it with an object that contains URI parameters. For example `baasicDynamicResourceService` uses `baasicDynamicResourceRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.

Here is a list of all the `baasicDynamicResourceRouteService` functions:

* __baasicDynamicResourceRouteService__
 * `get`, `find`, `create`
 * `permissions.*` - `get`, `update`, `removeByUser`, `removeByRole`
 * `parse` - Provides direct access to the `uriTemplateService`

* __baasicDynamicSchemaRouteService__
 * `get`, `find`, `create`, `generate`
 * `parse` - Provides direct access to the `uriTemplateService`

URI templates can be expanded manually like this:

```javascript
var params = { searchQuery: "myQuery", page: 1, rpp: 10 };
var uri = baasicDynamicResourceRouteService.find.expand(params);
// uri will yield "/resources/?searchQuery=myQuery&page=1&rpp=10"
```