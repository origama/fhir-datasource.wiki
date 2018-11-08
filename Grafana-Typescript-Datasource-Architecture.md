@todo : 
 * add the grafana request template
 * add the grafana response template for each request
 * add the grafana flow : method => request => expected response
 * add the datarequest fact: backend object is developed to manage HTTP REST API
 * add more detail on each method

Grafana interact with our Datasource by following object:
 - Datasource
 - QueryCtrl
 - ConfigCtrl
 - AnnotationQueryCtrl
 - QueryOptionsCtrl

These object are identified here using **Bridge Objects** term.
A **Bridge Object**, is a grafana defined interface that you need to implement to interact with grafana system.

During installation, on bootstrapping phase, it search for module.ts/js and plugin.json to link itself with the new ( our datasource ) datasource plugin

To provide this mapping you need to export in module.ts/js:

```typescript
import { FhirDatasource } from './datasource';
import { FhirDatasourceQueryCtrl } from './query_ctrl';
import { FhirDatasourceAnnotationsQueryCtrl } from './annotations_query_ctrl';
import { FhirDatasourceConfigCtrl } from './config_ctrl';


class GenericQueryOptionsCtrl {
  templateUrl = 'partials/query.options.html';
}

export {
  FhirDatasource as Datasource,
  FhirDatasourceQueryCtrl as QueryCtrl,
  FhirDatasourceConfigCtrl as ConfigCtrl,
  FhirDatasourceAnnotationsQueryCtrl as AnnotationsQueryCtrl,
  GenericQueryOptionsCtrl as QueryOptionsCtrl,
};
```

all *Ctr Object must have a templateUrl member that link the controller to the related view as showed by GenericQueryOptionsCtrs as example.


# Datasource Interface
Datasource interface ( Bridge Object ) is the main object that store and share data between our components.
It has some method that must implemented:
 - constructor(instanceSettings, $q, backendSrv, templateSrv)
 - query(options) : Defer/promise A+
 - testDatasource() : Defer/promise A+
 - getTagKeys(options) : Defer/promise A+
 - getTagValues(options) : Defer/promise A+

## Costructor
it is invoked by definition panels ( when you create a datasource ). All member are stored by grafana using the costructor.

## testDataSource
it is invoked when you click save and test ( when you create a datasource).
the deferred returned can return an object like:
``` javascript
{ status: "success", message: "Data source is working", title: "Success" };
```
## query

## getTagKeys

## getTagValues