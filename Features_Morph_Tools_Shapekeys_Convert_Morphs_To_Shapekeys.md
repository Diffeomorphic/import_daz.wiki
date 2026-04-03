## Convert Morphs To Shapekeys ##

Facial expressions in the Genesis 3 and Genesis 8 characters are face rig poses. This works quite well in Blender, but may become a problem if you want to export the character to some other application. This button converts standard morphs into shapekeys which may be used elsewhere.

![convert-standard.png](images/4187583519-convert-standard.png)

In the morph selector, we enable the Afraid and Angry morphs.

![standard-converted.png](images/722677373-standard-converted.png)

Two new shapekeys appear in the list. 

Note that there is a difference between the converted shapekeys and the original morphs. Driven bones can be both translated and rotated, which makes the vertices move along straight lines and arcs, respectively, but shapekeys always move vertices along straight lines. This may lead to problems at intermediate values, e.g. the eyes may poke through half-way closed lids. The problem is even more articulated for many body morphs. This is discussed in the blog post on [Unwinding Actions](http://diffeomorphic.blogspot.com/2020/12/unwinding-actions.html). If you want to convert morphs to shapekeys in order to export them to other applications, consider baking actions instead.