## Remove Unused Drivers ##

It can happen that some drivers become corrupt. If we e.g. remove some shapekeys by hand, the corresponding drivers are still there, but the Python expressions has become invalid.

![messy2.png](images/3130756984-messy2.png)

Or if we delete the armature, the mesh shapekeys remain driven by rig properties of the now non-existent rig.

![messy-drivers.png](images/4083663080-messy-drivers.png)

The Remove Unused Drivers cleans things up by deleting all drivers that have become invalid.