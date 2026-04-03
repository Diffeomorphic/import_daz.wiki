## Add Visibility Drivers ##

![add-vis.png](images/3576502191-add-vis.png)

Now select the armature and press Add Visibility Drivers. A dialog appears where we can choose which meshes to add visibility drivers for.

![vis1.png](images/2585236459-vis1.png)

* Single Group: Control the visibility of all selected meshes with the same property.
* Group Name: The name of the single group, if enabled.
* Add Collections: Move each selected mesh to a new collection 
* All: Select all meshes in the list below
* None: Unselect all meshes in the list below.
* List of meshes that are children of the active armature.

Disable Single Group and add visibility drivers for the three meshes in the Bardot outfit.

![vis2.png](images/3490597725-vis2.png)

We see in the outliner that the viewport and render visibility have turned purple, indicating that these properties are driven. The meshes have also been moved to new collections.

![vis3.png](images/1167827023-vis3.png)

A new panel appears in the DAZ Importer tab. We can hide the Bardot skirt and top by disabling the corresponding checkboxes. It is also a good idea to disable the corresponding collections. This will completely exclude the hidden meshes from the scene, which speeds up performance. If we just disable the visibility, the meshes are invisible but still included in the scene, and Blender still take them into account.

![vis4.png](images/1957982158-vis4.png)

When the Aiko mesh is selected, we see that the vertices hidden by the basic wear outfit are masked out.

![vis5.png](images/1289472484-vis5.png)

With the armature selected, we again press Make Visibility Drivers. This time we use a Single Group with the Group Name Basic Wear, and add the shorts and tank top to it.

![vis6.png](images/1839551107-vis6.png)

Visibility drivers have been added to the two meshes. They have also both been move to a new collection.

![vis7.png](images/126771234-vis7.png)

We can now toggle the visibility of the basic wear outfit on and off. The underlying skin is hidden when Aiko wears the clothes, so it can not poke through, but it is visible when she has undressed.