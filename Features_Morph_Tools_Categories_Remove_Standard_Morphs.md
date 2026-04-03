## Remove Standard Morphs ##

Morphs are implemented as a complex web of drivers and shapekeys, and it is difficult to remove morphs once they have been loaded. However, it is possible to remove an entire class of standard morphs.

![standard-morphs.png](images/1473552331-standard-morphs.png)

Here we have imported face units, expressions and visemes. To the right we see the shapekeys associated with the face units.

![rem-expressions.png](images/4248204211-rem-expressions.png)

Press Remove Standard Morphs and select the morph classes to be deleted. In this case we want to remove the face units and visemes.

![standard-morphs2.png](images/2854341889-standard-morphs2.png)

Now only the expressions remain, and the shapekeys associated with face units have also been removed.

As mentioned above, removing some morphs is not straightforward, and it can happen that some drivers are messed up. This happens if we try to remove the expressions instead of face units and visemes. If this happens Blender prints error messsages in the terminal window, like this:
```
Error in PyDriver: expression failed: -1.849e-5.513e+0.0001744*g-0.0001743*h
For target: (type=Armature, name="Aiko 8", property=rEyelidLowerInner:Loc:1:01, property_index=-1)

  File "<bpy driver>", line 1
    -1.849e-5.513e+0.0001744*g-0.0001743*h
             ^^^^^^^
SyntaxError: invalid syntax
```

A safe way to remove morphs is to [Remove All Drivers](Features_Morph Tools_Categories_Features_Morph Tools_Categories_.._Drivers_Remove_All_Drivers) with Remove Properties enabled, and then import the morphs that we want to keep again.