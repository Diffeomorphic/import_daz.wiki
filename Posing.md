## Posing Panel ##
 
![posing.png](images/976700621-posing.png)

* [Import Pose](Posing_Import_Pose): Import a pose from a DAZ pose preset file.
* [Import Expression](Posing_Import_Expression): Import an expression from a DAZ pose preset file.
* [Import Pose Library](Posing_Import_Pose_Library): Import poses from DAZ pose preset files and save as a pose library. **note.** This is renamed as "Import Asset" as blender moved to asset libraries.
* [Import Action](Posing_Import_Action): Import poses from DAZ pose preset files and save as an action.
* [Import Pose From Scene](Posing_Import_Pose_From_Scene): Import a pose from a DAZ scene file.
* [Clear Pose](Posing_Clear_Pose): Reset all poses and morphs, including bones on hidden layers.
* [Clear Morphs](Posing_Clear_Morphs): Reset all morphs of all types. 
* [Disable Drivers](Posing_Disable_Drivers): Temporarily disable all drivers to improve performance
* [Prune Action](Posing_Prune_Action): Remove F-curves which only contain trivial transformations (0 or 1) from the active action.
* [Impose Locks And Limits](Posing_Impose_Locks_And_Limits): Modify the current pose so all bone lock and limit constraints are respected.
* [Bake Pose To FK Rig](Posing_Bake_Pose_To_FK_Rig):
* [Save Pose Preset](Posing_Save_Pose_Preset): Save the active pose or action to a pose preset file, which can be opened in DAZ Studio.
* [Transfer Eye To Gaze](Posing_Transfer_Eye_Gaze): 
* [Transfer Gaze To Eye](Posing_Transfer_Eye_Gaze):

**IMPORTING POSES TO IK RIGS.** by Alessandro

Please note that daz poses are FK so when we load a daz pose the rig goes to FK mode, we will be able to use FK controls but not IK controls. To switch to IK or FK we use snap, in this case “snap IK all“ after importing the pose. The addon doesn’t automatically snap because usually we want to import multiple FK poses before going back to IK.

**note.** To import poses to MHX it is necessary to disable "forearm follows hand" in the rig properties, otherwise the pose is not imported correctly.

![snap.jpg](https://bitbucket.org/repo/d6jezKE/images/1351582747-snap.jpg)


**EXPORTING TO GAME ENGINES.** by Alessandro

As for games, the blender fbx exporter bakes bones and shapekeys when you export an action, so there’s no need to convert morphs to shapekeys first.

steps:

1. import a daz figure with jcms and morphs

2. animate body and face

3. export to fbx

4. import back the fbx, you will see that jcms and morphs work fine because bones and shapekeys are baked, there are no drivers

Also you need dual quaternion to support the blender “preserve volume“ feature in the armature modifier, that's necessary to correctly import daz figures. This is an issue with unreal itself, if you can’t get dual quaternion then your only option is to disable preserve volume in blender and/or use extra shapekeys. Or you may also try the prebend workflow that doesn’t need jcms and also works without "preserve volume".

Note that fbx doesn't support dual quaternion too, so the blender fbx exporter bakes without "preserve volume".

https://forums.unrealengine.com/t/dual-quaternion-support/144831

https://diffeomorphic.blogspot.com/2023/01/using-pre-bended-figures-also-works-for.html

**HIERARCHY POSES.** by Alessandro

In version 5.0 has been added some support for hierarchy poses, so we can select the top hierarchy and load the full daz pose, or select any node in the hierarchy. What doesn't work is offsets so we may have to adjust the position of the children.

![hpose.jpg](https://bitbucket.org/repo/d6jezKE/images/492848411-hpose.jpg)

https://bitbucket.org/Diffeomorphic/import_daz/issues/2592/