### Morphing Armatures ###

In DAZ Studio it is possible to create morphs that change both the character mesh and armature, so called ERC (Enhanced Remote Control) morphs. This corresponds to morphs that change the rest pose of an armature, which is not supported by Blender. The DAZ Importer adds some support for morphing armatures. For more information see the blog posts on [Morphing Armatures](Setup_Morphs_Setup_Morphs_https:__diffeomorphic.blogspot.com_2021_09_morphing-armatures.html) and [Morphing Armatures and Rendering](https://diffeomorphic.blogspot.com/2021/11/morphing-armatures-and-rendering.html).

![load-erc.png](images/3927953380-load-erc.png)

To make the armature morphable, enable the global setting ERC Morphs when the morph is loaded. 

![morph armature.png](images/2778777335-morph_armature.png)

* Morph Armature: Update the morphable armature.
* Auto Morph Armature: Automatically update morphable armatures on frame change.

### Morph Armature ###

![jekyll-to-hyde-mesh.png](images/4214834906-jekyll-to-hyde-mesh.png)

Here is a monster morph at 0%, 50% and 100%. 

![jekyll-to-hyde-rig.png](images/3165947718-jekyll-to-hyde-rig.png)

And here the same morph after Morph Armature has been pressed.

### Auto Morph Armature ###

Automatically update morphing armatures on frame change. There are some caveats to be aware of.

* Morphing armatures do not work if the DAZ Importer is disabled, e.g. on a render farm. To make auto-morphing work even when the DAZ Importer is disabled, we must load the file morph_armature.py into the text editor and register it. See the post on [Morphing Armatures](Setup_Morphs_Setup_Morphs_https:__diffeomorphic.blogspot.com_2021_09_morphing-armatures.html) for details.
* Morphing armatures are not updated during render. To render an animation with morphing armatures, use the Render Frames utility. 

### Render Frames ###

![render frames.png](images/3252530930-render_frames.png)

Render a range of frames as still images, to overcome problems with morphing armatures and rendering. This button is located in the Utilities panel.

![render frames.png](images/2619742596-render_frames.png)

* Open GL: Open GL rendering
* All Armatures: Auto morph all visible armatures instead of just the visible ones

**ERCs vs IK. note by Alessandro.**

ERC morphs are morphing the figure armature other than the geometry. Most morphs under “Actor“ are ERC, most morphs under “Pose Controls“ aren't, at least DAZ originals while PAs tend to do some confusion. Blender doesn’t support morphed armatures but Thomas uses some tricks to make it happen.

The thing is, ERC morphs are incompatible with IK, same as body morphs, so they are not intended for MHX or rigify. If we want ERC morphs then we have to use the daz rig. The intended workflow is to bake Actor morphs into dbz, not to import them in blender, though this is possible via ERCs.