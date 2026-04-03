## Import Baked Correctives ##

When we import a scene with Mesh Fitting set to DBZ (the default), any morph in DAZ Studio is baked into the character. This can be used to quickly add character-specific correctives for morphs.

![aivic.png](images/2379613184-aivic.png)

This is Aivic in DAZ Studio. She consists of 70% Aiko and 30% Victoria. Save the scene and export to Blender.

![currently-used.png](images/2574906440-currently-used.png)

Here are the complete list of morphs used by Aivic.

![baked.png](images/1996646812-baked.png)

When Aivic is imported into Blender with Mesh Fitting set to DBZ, the Morphs panel has a new subpanel called Baked. It consists of the morphs that are baked into the mesh. We see that this list is the same as the currently used shapes in DAZ Studio. If we use some other Mesh Fitting setting, not Baked panel is created because no morphs are baked into the character in this case.

First import expressions and JCMs as usual. Then press Import Baked Correctives to load the character-specific correctives.

![import-baked.png](images/3036508544-import-baked.png)

The dialog lets us decide which types of correctives to load. There is no reason to import JCM correctives, say, unless the basic JCM morphs are loaded.

* Expressions: Import expression correctives, located in files that start with "eJCM".
* FACS: Import FACS correctives, located in files that start with "facs".
* JCMs: Import JCM correctives, located in files that start with "pJCM".

![baked-shapekeys.png](images/4238832305-baked-shapekeys.png)

Many new shapekeys appear, some for Victoria and some for Aiko. However, there are no new sliders in the Custom Morphs panel, because the correctives are controlled by the same sliders as the main morphs.

![angry.png](images/274403208-angry.png)

Here we have set the Angry morph to one. The original Angry shapekey has been replaced by the appropriate mix of Aiko and Victoria shapekeys.

![thigh.png](images/4230477698-thigh.png)

When Aivic is posed, JCM correctives for Aiko and Victoria improve the deformations. Note that not all characters have correctives for all JCMs. E.g., Aiko has a shapekey for bending the thighs side-side but not forward, whereas Victoria has both.