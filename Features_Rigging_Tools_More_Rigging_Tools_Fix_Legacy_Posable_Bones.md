## Fix Legacy Posable Bones ##

Driven bone can be made posable with [Make All Bones Posable](Features_Rigging Tools_More Rigging Tools_Features_Rigging Tools_More Rigging Tools_.._.._.._Setup_Finishing_Make_All_Bones_Posable), so the bone is both controlled by morphs and freely posable on top of that. This is implemented by adding an extra bone for each driven bone. The details how this is done has changed compared to previous releases. In version 1.6.x the posable bone was parented to the driven bone, but in version 1.7 the posable bone has copy location and copy rotation constraints instead. 

Fix Legacy Posable Bones converts a rig with the old type of posable bones to modern posable bones.