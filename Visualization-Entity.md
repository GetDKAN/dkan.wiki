### Functionality
* Custom entity allows user to select one or more resources
* Allows user to select visualization preview using Recline or simple chart or map.

### Questions
* Recline vs not-Recline: https://github.com/ckan/ckanext-basiccharts
* How can we allow configuration without hamstringing ourselves in the future. If we add fields now and publish them what if we want to add or remove in the future? Should we just store items as a serialized array so we don't have to worry about database updates?
  * Wouldn't we have just as many problems with a serialized array? If the logic depends on a certain array structure, it will still break if the structure changes. At least with database updates, you have an easy path to bring all existing records up-to-date.
  * "Wouldn't we have just as many problems with a serialized array?" You don't have to make schema updates if there is a single field for config storage. 
* Would the entity reference between _dataset_ and _visualization_ be on the _dataset_ node or the _visualization_ entity? Or would a _visualization_ simply automatically inherit the _dataset_(s) from the _resource_(s) it uses?

### Proposed Structure
(Initial proposal by @dafeder)

* **dkan_visualization** module defines a _visualization_ entity. _Vidsualizations_ all have a hard-coded multiple-value entity reference field, which in a standard configuration points to a single or set of _resource_ nodes.
* A visualization handler module, such as **recline** or **choloropleth**, defines a complex field type with configuration widget and display handler to build a visualization based on the filefield from _resource_ with fields and display logic as necessary. Specialized handlers could be written to allow for mashups from two or more different _resources_. Structure should accommodate a later dev phase that could allow for mashups across multiple _datasets_. The field handler module is separate from the bundle, to allow for re-use in other data architectures. 
* A visualization bundle module, such as **dkan_recline** implements a single _visualization_ type, with the standard entity reference widget, with (typically) a single visualization field. This could be done either with **Features** (probably the easiest solution, since Features is already a dependency for **dkan_dataset**) or custom-coded into each bundle module.