## Copy Attributes ##

The DAZ Importer stores the original vertex numbers, material groups and polygon groups as custom attributes when a mesh is imported. However, often we don't need this extra information, and it is removed by [Finalize Meshes](Features_Mesh Tools_Attributes_Features_Mesh Tools_Attributes_.._.._.._Setup_Finishing_Finalize Meshes) tool. If we want to restore the attributes, we can import a second figure with the same topology and copy the attributes from that.

![trg-attr.png](images/4036583213-trg-attr.png)

Our original mesh lacks the custom attributes.

![src-attr.png](images/3173199293-src-attr.png)

We import another mesh with the same number of vertices, edges and polygons. It has four custom attributes: DazVertex, DazGraft, DazMaterialGroup, and DazPolygonGroup.

![copy attr.png](images/2384746776-copy_attr.png)

Choose which attributes to copy.

![new attr.png](images/179340028-new_attr.png)

Now the original mesh has the selected attributes. Note that DazMaterialGroup was not selected and hence does not copied.