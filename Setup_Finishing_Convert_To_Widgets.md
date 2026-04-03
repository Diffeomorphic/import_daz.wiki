## Convert To Widgets ##

This tool works with the Genesis 8.1 Face Controls, so those must be added in DAZ Studio first.

![controls-daz.png](images/1691007379-controls-daz.png)

Import the character into Blender, merge rigs and load the FACS Units morphs.

![conv-widgets.png](images/2736235624-conv-widgets.png)

Select the face control mesh and press Convert To Widgets. This splits the mesh into connected pieces which are used as custom shapes for the face control bones.

![conwid-options.png](images/3671390942-conwid-options.png)

Some face control bones control the FACS morphs, but others don't seem useful in a Blender context. The useful bones will be put on the Used Layer, and the useless ones on the Unused Layer. There is also the option to delete the unused bones.

![wid-pose.png](images/1739901780-wid-pose.png)

Now we can control the FACS morphs by moving the face control morphs. We can tell that the final morph values change even though the raw sliders remain at zero, cf. On Raw and Final Slider Values.

![slider-pose.png](images/2681964973-slider-pose.png)

Alternatively, we can still control the FACS Units with the sliders.