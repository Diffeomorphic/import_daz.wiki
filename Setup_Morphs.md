## Morphs ##

![morphs.png](images/112045864-morphs.png)

* [Import Standard Morphs](Setup_Setup_Morphs_Import_Standard_Morphs): Import all standard morphs of the specified types.
* [Import Custom Morphs](Setup_Setup_Morphs_Import_Custom_Morphs): Import the selected morph files to the active mesh, or the morphs from all files in the directory. The morphs must have the same number of vertices as the active mesh. Optionally, object properties that drive the morphs can be created, and can be accessed from the Custom Morphs panel.
* [Import DBZ Morphs](Setup_Setup_Morphs_Import_DBZ_Morphs): Import DBZ or JSON file(s) (*.dbz, *.json) as morphs.
* [Import Baked Correctives](Setup_Setup_Morphs_Import_Baked_Correctives): Import all custom correctives for baked morphs.
* [Import DAZ Favorites](Setup_Setup_Morphs_Import_DAZ_Favorites): Import custom morphs marked as favorites in DAZ Studio.
* [Save Favorite Morphs](Setup_Setup_Morphs_Save_Favorite_Morphs): Save all file paths to the morphs used by the active character to an external file. 
* [Load Favorite Morphs](Setup_Setup_Morphs_Load_Favorite_Morphs): Load all morphs in the selected file.
* [Transfer Shapekeys](Setup_Setup_Morphs_Transfer_Shapekeys): Transfer all shapekeys from the active mesh to all selected meshes.

[** Standard Morphs **](Setup_Setup_Standard_Morphs)

[** Morphing Armatures **](Setup_Setup_Morphs_Morphing_Armatures)


**BODY MORPHS VS IK.** by Alessandro.

Please note that body morphs and IK are incompatible. That is, you either control bones with IK or with body morphs. So for example you can't use body morphs with a IK rig as rigify or MHX, as well you can't use tongue morphs if the tongue has IK controls. Essentially body morphs are intended for FK posing with the daz rig, you don't need them in a IK rig because you use IK controls instead.