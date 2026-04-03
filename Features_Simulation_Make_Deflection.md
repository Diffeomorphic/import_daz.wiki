## Make Deflection ##

This tool creates a low-poly mesh that fits the character mesh and has the same armature modifier. It can be used e.g. as a collision object for simulations. For Genesis 8, the deflection mesh has 506 vertices, 1512 edges, and 1008 faces.

![make deflection.png](images/1900855211-make_deflection.png)

* Offset (mm): Offset the surface from the character mesh.
* Quads: Convert the deflector into a majority-quad mesh.
* Subsurf: Smooth the deflection mesh with a subsurf modifier.
* Shrinkwrap: Shrinkwrap the deflection mesh to the original mesh.

![deflection.png](images/3883660836-deflection.png)

Often we only need part of the deflection mesh, e.g. in a hair simulation it may be enough to keep the head and shoulders. In that case we can delete unused parts of the deflection mesh to reduce its size even further.

The creation of the deflection mesh relies on vertex numbers, so if those have been changed, e.g. by merging geografts, there may be problems. However, if you only have added vertices to the original mesh, e.g. by joining the eyelashes, the deflection mesh is created correctly.

![deflection coll.png](images/1037468620-deflection_coll.png)

The deflection object is added to a separate collection. That can be used when making a [dForce Simulation](Features_Simulation_Features_Simulation_._Make_dForce_Simulation).

![use def coll.png](images/1387729136-use_def_coll.png)

As collision connection, choose the deflection collection.

![using defl.png](images/840436635-using_defl.png)