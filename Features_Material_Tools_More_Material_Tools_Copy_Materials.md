## Copy Materials ##

This  tool copies materials from the active mesh to the other selected meshes.

![copy-materials.png](images/1140751034-copy-materials.png)

* Match Names: If the target mesh already has materials, the new materials are copied to matching material slots. Unmatched materials are left unchanged.
* Error On Mismatch: Raise an error if the number of source and target materials are different.

![materials-copied.png](images/2303447600-materials-copied.png)

It is useful to copy materials from [palettes](Features_Material Tools_More Material Tools_Features_Material Tools_More Material Tools_.._Edit_Material_Make_Palette) to other meshes. Here we copied materials from a dark skin palette to a character with pale skin.

![no-torso.png](images/3393987738-no-torso.png)

It is only useful to copy materials between meshes with matching materials. Here we tried to copy materials from Genesis 8.1 to Genesis 8. The Torso material is unchanged because the corresponding Genesis 8.1 materials are called Body and Head.

![mismatch.png](images/2123506483-mismatch.png)

If Match Names is disabled the materials are copied by index, so the materials will be mixed up if they are ordered differently in the source and target meshes.