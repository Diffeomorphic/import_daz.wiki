## HD Tools ##

![hdmesh.png](images/2047708552-hdmesh.png) 

* [Make Multires](Features_Features_HD_Tools_Make_Multires): Convert HD mesh into mesh with multires modifier, and add vertex groups and extra UV layers.
* [Bake Maps](Features_Features_HD_Tools_Bake_Maps): Bake normal/displacement maps for the selected HD meshes. Only available for meshes with multires modifiers, if the blend files has been stored and local textures have been saved.
* [Load Baked Maps](Features_Features_HD_Tools_Load_Baked_Maps): Load baked normal/displacement maps for the selected meshes.
* [Load Normal Maps](Features_Features_HD_Tools_Load_Normal_Maps): Load normal maps (from the HD Morphs DAZ add-on) to active material.
* [Load Scalar Disp Maps](Features_Features_HD_Tools_Load_Scalar_Disp_Maps): Load scalar displacement maps (from the HD Morphs DAZ add-on) to active material.
* [Load Vector Disp Maps](Features_Features_HD_Tools_Load_Vector_Disp_Maps): Load vector displacement maps (from the HD Morphs DAZ add-on) to active material.
* [Add Driven Value Nodes](Features_Features_HD_Tools_Add_Driven_Value_Nodes): Add driven value nodes.

Instead of exporting our DAZ Studio scene with the Export To Blender script, we can use script Export HD To Blender. When the duf file is imported into Blender with Mesh Fitting set to DBZ, two meshes are created: the usual mesh at base resolution, and a HD (high resolution or high density) mesh at high resolution. More info about HD meshes can be found in the following blog posts:

[High resolution meshes](http://diffeomorphic.blogspot.com/2020/09/high-resolution-meshes.html)

[HD meshes and geografts](http://diffeomorphic.blogspot.com/2020/09/hd-meshes-and-geografts.html)

[Baking normal maps](http://diffeomorphic.blogspot.com/2020/09/baking-normal-maps.html)

[HD meshes and geografts revisited](http://diffeomorphic.blogspot.com/2020/09/hd-meshes-and-geografts-revisited.html)

The HD Morphs DAZ add-on is a Blender add-on created by Xin, and it offers many features not available in the DAZ Importer. In particular, it can bake HD expressions stored in dhdm files to normal, scalar displacement, or vector displacement maps, which can be loaded by the DAZ Importer. Xin's add-on currently only seems to be available here.

**FACETING ARTIFACT FOR HD FIGURES** by Alessandro

Unfortunately the multires modifier doesn't smooth weightmaps for the HD mesh, thus causing some faceting artifacts. This is a limitation of multires, not a bug in the addon. One way to fix this is to smooth the weightmaps by hand in weight paint mode. This is the same Xin does in his HD addon, so there's no need of this step if you use the Xin addon.

![hd-faceting.png](images/2076106076-hd-faceting.png)

ref. https://bitbucket.org/Diffeomorphic/import_daz/issues/2440/

steps:

1. select the mesh and go to weight paint mode
1. weights > smooth

![smooth.jpg](images/2876667133-smooth.jpg)

**HOW TO EXPORT A HD FIGURE WITH GEOGRAFTS** by Alessandro

It is important to follow exactly the steps below, otherwise the import process may fail.

1. in daz studio save the scene as duf, if you didn't already
1. select the main figure then enter the geometry editor
1. save the dbz as HD without HD uvs, because HD uvs are not needed for multires
1. exit the geometry editor