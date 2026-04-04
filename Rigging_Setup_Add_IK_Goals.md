## Add IK Goals ##

IK goals and winders are useful for quickly posing long flexible object with many links, such as chains, rope, tails, etc. IK goals are best suited for chains that are fixed at both ends, whereas winders work best for chains with one free end, such as a whipping tail. From DAZ Studio we import a chain with the root bone at the center.
 
![chain.png](images/1949028982-chain.png)

We want to control the chain with an IK goal.

![add-ik-goals.png](images/4272676078-add-ik-goals.png)

Select the bones that should belong to the IK chain, and select Add IK goals. 

![ik-options.png](images/3188390886-ik-options.png)

* Pole Targets: Add a pole target to the IK chain.
* Hide Bones: Hide the bones in the chain, except the first bone and the IK target. 
* Lock Bones: Lock location and rotation for the bones in the chain, except the first bone and the IK target. 
* Disable Bones: Disable the bones in the chain, except the first bone and the IK target.

![chain1.png](images/3212481917-chain1.png)

A new bone (the cube) appears at the end, and we can pose the entire chain by moving and rotation this bone, and the first bone in the chain.

![pole-target.png](images/3276936310-pole-target.png)

If Pole Targets is enabled, there is an additional pole target (also a cube) which controls the midpoint of the chain. You may want to change the pole angle in the IK constraint of the last bone in the chain.

![hide.png](images/1328423766-hide.png)

If Hide Bone is enabled, only the first bone and the IK goal are visible.

![lock.png](images/276361195-lock.png)

If Lock Bones is enabled, the location and rotation channels of the intermediate bones are locked.

![disable.png](images/3615011118-disable.png)

If Disable Bones is enabled, intermediate bones can not be selected, which we can see in the outliner.