## Make Unreal ##

I have recently started to learn Unreal Engine, and wrote a tool to simplify export to Unreal. But I'm still working on this so anything can change without notice.

![single principled.png](https://bitbucket.org/repo/8RzgE7z/images/3464488551-single_principled.png)

Import the character with the material method set to Single Principled. 

![make unreal.png](https://bitbucket.org/repo/8RzgE7z/images/464105558-make_unreal.png)

Press the Make Unreal button. This changes the character in several ways.

1. Bone names are changed.

![bone names.png](https://bitbucket.org/repo/8RzgE7z/images/399295437-bone_names.png)

2. All drivers and drv bones are removed.

3. The materials are changed.

![export fbx.png](https://bitbucket.org/repo/8RzgE7z/images/4129595759-export_fbx.png)

Export the character as an FBX file. 

1. Limit to active collection.
2. Scale = 1.
3. Smoothing = Face.

Here are comparisons of the original character, after the Make Unreal button, and after the character has been exported and reimported into Blender again.

![compare.png](https://bitbucket.org/repo/8RzgE7z/images/1869260786-compare.png)

![compare2.png](https://bitbucket.org/repo/8RzgE7z/images/1403945036-compare2.png)