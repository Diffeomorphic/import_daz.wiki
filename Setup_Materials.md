## Materials ##

![materials.png](images/1504428848-materials.png)

* [Import DAZ Materials](Setup_Setup_Materials_Import_DAZ_Materials): Load materials from a native DAZ file to the active mesh.
* [Save Local Textures](Setup_Setup_Materials_Save_Local_Textures): Save copies of all used textures in a local textures folder, and change all paths to relative. The blend file must be saved first.
* [Resize Textures](Setup_Setup_Materials_Resize_Textures): Replace selected textures with lower resolution copies to conserve memory. Local copies of the textures must have been saved first.
* [Merge Materials](Setup_Setup_Materials_Merge_Materials): For all selected meshes, merge materials that are deemed identical (same textures etc.)
* [Change Colors](Setup_Setup_Materials_Change_Colors): For all selected meshes, change the color of all materials with textures.

This section changes some material settings. Everything can of course be changed in the compositor (for Cycles materials) or in the material and texture contexts. However, meshes imported from DAZ Studio often have many materials - a Genesis 8 character has sixteen - and updating each of those manually would be tedious.

More tools for handling materials can be found by enabling the [Material Tools](Setup_Setup_.._Features_Material_Tools) feature.

**FIXING BLENDER UNPACK. note by Alessandro Padovani.**

As noted by CookItOff the blender unpack tool has issues with daz textures because it can't unpack the content folder path. A workaround is to first save local textures with diffeomorphic then pack/unpack.

https://bitbucket.org/Diffeomorphic/import_daz/issues/1635/

https://projects.blender.org/blender/blender/issues/100361