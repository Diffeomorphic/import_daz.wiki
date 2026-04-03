## Categorize Objects ##

Sometimes an imported scene contains many object that are not parented to a common rig. This is especially common when we import environments. This tool creates new collections for each unparented object, and moves the object and its children to the new collection. This is useful e.g. because we can exclude collections that are not seen by the active camera, to speed up rendering.

![objects.png](https://bitbucket.org/repo/8RzgE7z/images/888827797-objects.png)

Here we have imported a scene with three objects on the top level.

![cats.png](https://bitbucket.org/repo/8RzgE7z/images/1610064168-cats.png)

After categorizing the scene contains three separate collections.