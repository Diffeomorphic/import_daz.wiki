## DAZ Importer. ##

The DAZ Importer is a Blender add-on for importing native DAZ Studio files (*.duf, *.dsf) into Blender. It also contains some tools to make the assets more animation friendly. 


### Links to download pages ###

[Stable version 5.2.0](https://www.dropbox.com/scl/fi/30jlo03jzd5a3fq647efc/import_daz-5.2.0.zip?rlkey=wp2ku7h4c16lq8kabxe62gt8b&st=28l2987m)

[Previous releases](Previous_Releases) 

[Repository](https://github.com/Diffeomorphic/import_daz)

[Development version as a zip file](https://github.com/Diffeomorphic/import_daz/archive/refs/heads/master.zip)
 
[Stand-alone documentation](https://www.dropbox.com/scl/fi/p3dkh2zci2ffda8w4wkts/import_daz_wiki.pdf?rlkey=awngxzow98xrcmxaxph9he8l8&st=8r05k9e6)

[Old BitBucket bug tracker](https://drive.google.com/file/d/1qniRVyN9XqAF47SWUD-gfDWnRGGJyEg2/view)


### Quick instructions ###

* Save the zip file somewhere on your computer.
* Copy the Scripts folder from to_daz_studio to one of the DAZ directories.
* In DAZ Studio, set up menus.
* In DAZ Studio, save the DAZ root paths.
* In Blender, install the DAZ Importer add-on. The MHX Runtime System and DAZ HD Morphs add-on can also be installed.
* In the Global Settings dialog, Load Root Paths.
* Save the DAZ scene as a .duf file.
* Export To Blender with the provided add-on to a .dbz (Daz-Blender-Zipped) file with the same name as the .duf file.
* In Blender, import the .duf file with Mesh Fitting set to DBZ File.


### Documentation / Tutorials ###

* [Installation Guide](Installation_Guide)
    * [Copy Scripts folder to DAZ Studio](Install_Copy_Scripts_folder_to_DAZ_Studio)
    * [Setting up menus](Install_Setting_up_menus)
    * [Save the DAZ root paths](Install_Save_the_DAZ_root_paths)
    * [Installing the Blender add-ons](Install_Installing_the_Blender_add-ons)
    * [Setting up the DAZ root paths](Install_Setting_up_the_DAZ_root_paths)
    * [Installing diffeo-HD](Install_Installing_diffeo-HD)
* [Export from DAZ Studio](Export_from_DAZ_Studio)
    * [Save Scene in DAZ Studio](Export_Save_Scene_in_DAZ_Studio)
    * [Export To Blender](Export_Export_To_Blender)
    * [High-resolution Export To Blender](Export_High-resolution_Export_To_Blender)
    * [Special considerations for Poser, Genesis and Genesis 2 figures](Export_Special_considerations_for_Poser,_Genesis_and_Genesis_2_figures)
* [Import into Blender](Import_Into_Blender)
    * [Easy Import](Import_Easy_Import_DAZ)
    * [Import DAZ Manually](Import_Import_DAZ_Manually)
    * [Trouble-shooting](Import_Trouble-shooting)
* [Global Settings](Global_Settings)
    * [Material methods](Material_Methods)
* [Setup Tab](Setup)
    * [Corrections Panel](Setup_Corrections)
    * [Materials Panel](Setup_Materials)
    * [Morphs Panel](Setup_Morphs)
    * [Finishing Panel](Setup_Finishing)
    * [Rigging Panel](Setup_Rigging)
    * [Utilities Panel](Utilities)
* [Runtime Tab](Runtime)
    * [Posing Panel](Posing)
    * [Locks And Limits Panel](Locks_And_Limits)
    * [Morphs Panel](Morphs)
* [Features](Features)
    * [Rigging Tools](Rigging_Tools)
    * [Simple IK Tools](Simple_IK)
    * [MHX Tools](MHX)
    * [Rigify Tools](Rigify)
    * [Pose Tools](Pose_Tools)
    * [Object Tools](Object_Tools)
    * [Material Tools](Material_Tools)
    * [Shell Tools](Shell_Editor)
    * [Mesh Tools](Mesh_Tools)
    * [Morph Tools](Morph_Tools)
    * [Hair Tools](Hair_Tools)
    * [Visibility Tools](Visibility_Tools)
    * [HD Tools](HD_Tools)
    * [Simulation Tools](Simulation)
    * [Export Tools](Export_Tools)
* [List of tools ordered by feature](Feature_Tool_List)
* [List of Blog Posts](https://diffeomorphic.blogspot.com/p/list-of-blog-posts.html)
* Scripting Documentation
    * [DAZ Importer Functions](Scripting_DAZ_Importer_Functions)
    * [DAZ Importer Operators](Scripting_DAZ_Importer_Operators)
    * [Sample Scripts](https://github.com/Diffeomorphic/daz_importer_scripts)


#### [License information](License_information) ####

#### [Acknowledgements](Acknowledgements) ####

**WHICH VERSION OF BLENDER TO USE.** by Alessandro.

Unfortunately Blender 3.3 introduces the volumetric bug with iray skins, but this is by design so not considered a bug by the blender team. Thus the only LTS blender version fully compatible with diffeomorphic and daz studio is 2.93, though there are workarounds. See the discussion below including a custom blender build by Mike Fischer.

**note.** Version 5.x of the importer is compatible with blender 3.x 4.x 5.x, but not with blender 2.x, so blender 3.2 is better for the iray skin to use an up to date version of the importer.

https://bitbucket.org/Diffeomorphic/import_daz/issues/1168/

Essentially blender from version 3.3 doesn’t support multiple volumetric materials in the same mesh. This is a new "feature" introduced in blender 3.3 by Brecht Van Lommel and never fixed since. This is also not mentioned in the blender docs though it is a reported and confirmed issue. As a workaround you can merge udims so to have a single skin material. Or use the “sss skin” option in the global settings that will use sss instead of volumes, though this way the skin is approximated compared to iray and may require to be fixed by hand.

https://projects.blender.org/blender/blender/issues/101061