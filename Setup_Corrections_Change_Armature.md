## Change Armature ##
This tool changes the armature modifier of the selected meshes. It also changes bone parents and add extra bones to the armature. 

![change arma.png](images/145866863-change_arma.png)

We want to use the Basic wear armature, for the Bardot outfit as well. With the three Bardot meshes selected and the Basic wear armature active, press Change Armature.

![parmod.png](images/536508372-parmod.png)

The Bardot outfit is now parented to the same armature as the other meshes, and the target for the armature modifier is also changed.

![noskirt.png](images/109099243-noskirt.png)

We can check that the armature of the Bardot meshes has been changed by loading a pose. 

The special skirt bones have not been added to the new armature. If we need them we could use the [Merge Rigs](Setup_Corrections_Setup_Corrections_Merge_Rigs) tool instead.

If we arrange the meshes in separate collections we can change outfits by excluding the Basic Wear and Bardot collections, respectively.

![aiko double.png](images/1418922249-aiko_double.png)

Assume that we have imported two versions of Aiko, wearing the Basic wear and Bardot outfits. We want to combine both outfits so a single characters is using them.

![aiko-ghost.png](images/1246576082-aiko-ghost.png)

We will not need the body, eyelashes and hair from the Bardot collection, so let us delete those meshes first.