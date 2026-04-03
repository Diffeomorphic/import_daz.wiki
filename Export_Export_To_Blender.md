## Export To Blender ##

The .duf file contains information about the character shape in the form of morphs, but I have not fully understood how this is implemented, and in particular not how clothes are fitted to morphed characters. Instead of trying to reproduce the final vertex and bone locations inside Blender, these basic data are exported by a custom script to a .dbz file, which is then used in Blender to recreate the final meshes.

![export-to-blender.png](images/329762317-export-to-blender.png)

First make sure that the DAZ Studio plug-in is installed, following the instructions here. From the File menu, select Export To Blender.

![save-dbz.png](images/2577530562-save-dbz.png)

Export a .dbz file with the same name as the .duf file, and located in the same directory. Since Aiko lives in the file aiko.duf, the file name becomes aiko.dbz. If you just save the .duf file, the right file name should be suggested automatically.

![exported.png](images/1965776260-exported.png)

After a little while we receive a message that the file has been saved.