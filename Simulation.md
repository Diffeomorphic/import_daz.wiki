## Simulation ##

Many modern clothes use [dForce](https://www.daz3d.com/forums/discussion/203081/dforce-start-here), which simulates draping and movement of garments in DAZ Studio. The corresponding feature in Blender is cloth simulation, which has been considerably improved in Blender 2.90.The DAZ Importer offers some basic tools for importing dForce simulations. However, these tools can only be the first step in setting up a simulation in Blender, because the simulations engines in DAZ Studio and Blender are different.
Simulation support has been discussed in the blog posts on [dForce simulations](https://diffeomorphic.blogspot.com/2021/04/dforce-simulations.html) and [Simulations moved](https://diffeomorphic.blogspot.com/2021/04/simulations-moved.html).

![panel.png](images/942980160-panel.png)
 
* [Add Softbody](Simulation_Add_Softbody): Create simulation from DAZ data.
* [Make Deflection](Simulation_Make_Deflection): Make a low-poly deflection mesh from the active mesh.
* [Make dForce Simulation](Simulation_Make_dForce_Simulation): Create simulation from DAZ data.
* [Make Collision](Simulation_Make_Collision): Add collision modifiers to selected meshes.
* [Make Cloth](Simulation_Make_Cloth): Add cloth modifiers to selected meshes.

In order for the simulation tools to work, the global Simulation option must be enabled. It is found in the Meshes section.