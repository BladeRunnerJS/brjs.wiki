## Objective
At the moment the way to get services in brjs is using the ServiceRegistry. However this does not support asynchronous services. In order to do so it is necessary to use [service-box](https://github.com/BladeRunnerJS/service-box). 

Also, there are cases where the services depend on each other and they should be created in a certain order. To avoid that the class ServicePopulator was created. 

## Service populator
ServicePopulator will populate the service-box with factories that return the services and also have information on their dependencies. This way the services can be automatically created in order if necessary without the user knowing about it.

## Problem
In order to support backwards compatibility the old ServiceRegistry has been turned into an adapter that simply redirects each call to another in service-box.

This raises two issues:
- `ServicePopulator.populate` has to be called before any service can be used, since it stores all the services in the service-box.
- Since the old ServiceRegistry is used synchronously, it is necessary to force a synchronous resolution of the dependencies so that we can ensure that the services are initialized when they are called. Internally this is done by forcing the promises to return their value, which can make the code crash if we try to force this on a service that cannot be resolved synchronously.

## Solution
It is necessary to ensure that both of the methods above are called. This is done as follows:

```javascript
var servicePopulator = require('br/servicepopulator/ServicePopulator');
var serviceBox = require('br/servicebox/serviceBox');
var syncResolve = require('syncResolve');

```

It is important that the following lines are invoked **before** any service is required:
```javascript
// During the setUp
servicePopulator.populate();
syncResolve(function() {
	return serviceBox.resolveAll();
});
```
Since the tests need a clean set up it is important to remove all services and its factories:
```javascript
// During the tearDown
serviceBox.factories = {};
serviceBox.services = {};
```