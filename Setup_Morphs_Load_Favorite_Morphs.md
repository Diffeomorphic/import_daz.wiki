## Load Favorite Morphs ##
Now select a different character of the same Genesis generation and the same geografts and clothes. Press Load Favorite Morphs and select the file that we just saved. All the saved morphs are loaded to the new character.

![load-favo.png](images/2127865459-load-favo.png)

The fingerprint is a string which describes the mesh topology reasonably uniquely. Morphs are ignored unless the fingerprint matches that in the one specified in the json file. However, some morphs are pure bone poses and can work even if the topology of the mesh has been changed. For such morphs it may make sense to enable the Ignore Fingerprint option. Note however that this may mess up loaded shapekeys.