### Functionality

* Custom entity allows user to select one or more resources.
* Allows user to select visualization preview using Recline or simple chart or map.

### Questions

* Recline vs not-Recline: https://github.com/ckan/ckanext-basiccharts
* How can we allow configuration without hamstringing ourselves in the future. If we add fields now and publish them what if we want to add or remove in the future? Should we just store items as a serialized array so we don't have to worry about database updates?
  * Wouldn't we have just as many problems with a serialized array? If the logic depends on a certain array structure, it will still break if the structure changes. At least with database updates, you have an easy path to bring all existing records up-to-date.
  * "Wouldn't we have just as many problems with a serialized array?" You don't have to make schema updates if there is a single field for config storage. 
* Would the entity reference between _dataset_ and _visualization_ be on the _dataset_ node or the _visualization_ entity? Or would a _visualization_ simply automatically inherit the _dataset_(s) from the _resource_(s) it uses?
* How do we handle predefined viz configurations vs. an public interactive tool like the current recline? If we use recline (or cartoDB or whatever) for both, how does that work?

#### Dan's pow

* **dkan_visualization** module defines a _visualization_ entity. _Vidsualizations_ all have a hard-coded multiple-value entity reference field, which in a standard configuration points to a single or set of _resource_ nodes.
* A visualization handler module, such as **recline** or **choloropleth**, defines a complex field type with configuration widget and display handler to build a visualization based on the filefield (or datastore!) from _resource_ with fields and display logic as necessary. Specialized handlers could be written to allow for mashups from two or more different _resources_. Structure should accommodate a later dev phase that could allow for mashups across multiple _datasets_. The field handler module is separate from the bundle, to allow for re-use in other data architectures. 
* A visualization bundle module, such as **dkan_recline** implements a single _visualization_ type, with the standard entity reference widget, with (typically) a single visualization field. This could be done either with **Features** (probably the easiest solution, since Features is already a dependency for **dkan_dataset**) or custom-coded into each bundle module.

#### Teo's pow.

* We need to clarify a little bit the recline vs not-recline issue. This could mean different things:
	* It means we need / don't need  the provided recline's visualizations. If this is the case, i don't think we need to dismiss recline alltogether, we could always have extra recline's views using other js visualization libraries other than slickgrid (recline's grid), d3 (recline's timeline), leafleat (recline's map) or flot (recline's graph).
	* It means we need / don't need the underlying structure that makes it all posible (Recline Models && Views basically). If this is the case, we need to consider an alternative js framework to handle the model <-> view mapping like angular, ember or backbone (if it comes to choosing backbone, we should stick with recline).

* I think it's a good idea to have all the configuration in a single serialized array because of the complexity of the schema tree we would need to pull something like this. We want a data structure than can hold this:
    * Resource to be used
    * Visualization:
	    * Recline Slickgrid.
	    * Recline Graph:
	        * preset option for x axis
	        * preset option for y axis
	    * Recline Leaflet:
	        * preset option for latitude column
	        * preset option for longitude column
	    * Recline Timeline.
	    * Choropleth:
	        * preset option for column to pick as the source of numeric data to color polygons
	        * color scale
	        * preset option to pick json file to use as the source of polygons.

* This should be presented to the user as chained select boxes with predefined options. 
* I think our own hook should be in place for third party modules to provide alternative visualizations.
* We kind of need a hook for third party modules to subscribe json files as sources of data for the choropleth visualization. 
