## Mute/Unmute Control Rig ##

![keep-daz-rig.png](images/2680052030-keep-daz-rig.png)

When generating an MHX or Rigify rig, there is an option to keep the original DAZ rig. MHX or Rigify then becomes the control rig that and the DAZ rig is the deform rig.

### Mute Control Rig ###

Disable the copy transforms constraints and hide the control rig, so the deform rig can be posed directly.

![mute-dialog.png](images/3193028479-mute-dialog.png)

* Shapekeys: Mute shapekeys too.
* All Constraints: Mute all bone constraints, not just copy transform.
* Bake Action: Bake visual transform to an action.

### Unmute Control Rig ###

Enable the copy transforms contstraints and unhide the control rig.

![unmute-dialog.png](images/3326671055-unmute-dialog.png)

* Clear Action: Clear the current action.
* Shapekeys: Unmute shapekeys too.
* All Constraints: Unmute all bone constraints, not just copy transform.

![unmuted-ctrl.png](images/1824294475-unmuted-ctrl.png)

Control rig not muted. The deform rig is posed with copy transforms contstraints.

![muted-ctrl.png](images/896968638-muted-ctrl.png)

Control rig is muted and hidden. The deform rig is posed directly.