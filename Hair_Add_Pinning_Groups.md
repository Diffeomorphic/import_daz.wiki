## Add Pinning Groups ##

This is a utility for mesh hair, including the hair proxy mesh that is optionally created when mesh hair is converted to hair curves. When doing cloth simulations we often want part of the mesh not to move, whereas other parts should move more or less. The extent to which a certain vertex is pinned down is controlled by a vertex group. 

![add-pinning.png](images/1454538302-add-pinning.png)

Select the hair mesh (the scalp should already be separated as another object) with the default settings, and press Add Pinning Group. This opens a curve which determines the weight assignment along the strands.

![pinning group.png](images/569130450-pinning_group.png)

A new vertex group called HairPinning is created. The weight assignments can be seen in Weight Paint mode.

![pinning 2.png](images/1930693619-pinning_2.png)

If the default weight assignment was not satisfactory, we press Add Pinning Group again. The HairPin group is now updated with new weights.