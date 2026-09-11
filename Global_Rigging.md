## Rigging ##

![rigging.png](images/1794557790-rigging.png)

* Armature: Create armatures for imported figures. Can be disabled if you only want meshes to be imported.
* Quaternions: Use quaternions for ball-and-socket joints (shoulders and hips).
* Connect Close: Connect bones to their parent if the head is close to the parent's tail.
* Location Locks: Add location locks to bones as in DAZ Studio.
* Location Limits: Add location locks to bones as in DAZ Studio. Only for the DAZ Studio orientation method.
* Rotation Locks: Add rotation locks to bones as in DAZ Studio.
* Rotation Limits: Add rotation limits to bones as in DAZ Studio. Only for the DAZ Studio orientation method.
* Bones Inherit Scale: Bones inherit scale from their parents (Blender default). Disable to mimic behaviour in DAZ Studio.
* Display Rotation Limits: Display rotation limits as IK limits.

For more info, see the blog posts on [DAZ Studio bones](http://diffeomorphic.blogspot.com/2020/08/daz-studio-bones.html) and [Rotation locks and limits](http://diffeomorphic.blogspot.com/2020/08/rotation-locks-and-limits.html).

**ABOUT SETTINGS FOR IK ANIMATION.** by Alessandro.

The quaternions option is mandatory for ik animation, we can’t animate free joints with euler. It makes no sense to use a ik rig without quaternions it will never work in animation. That is, euler is only good for the daz rig if we animate with fk without a ik rig. Same with limits we have to turn limits off to animate with ik, otherwise snapping doesn’t work. Limits are only good to animate the daz rig with fk without a ik rig.

Please note that in the MHX panel you get limits controls as well. The difference is that the limits in the global settings will or will not import the daz limits at all, while the limits in the MHX panel will switch them on and off.

It is also added a "driver rotation" mode for quaternions to help avoiding jcm popping during animation. Essentially "native euler" will behave the same as daz studio, while "swing and Y twist" should avoid most popping, but driven deformations will be different than daz studio. So it is a trade-off, between best deformations and less popping.

**update.** In version 5.3 the rotation mode for quaternions is always set to "swing and Y twist" and the option is removed, as we discovered this is the intended feature in blender. Daz studio doesn't suffer corrective pops because it always uses eulers, but this way it suffers gimbal locks.

ref. https://github.com/Diffeomorphic/import_daz/issues/85

<img width="221" height="346" alt="rigging_new" src="https://github.com/user-attachments/assets/c5692375-58be-43a8-b1ba-bbb08e7433cc" />
