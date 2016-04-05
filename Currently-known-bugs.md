* FIXED IN LATEST SOURCE, BUGGED IN LATEST RELEASE. The king of the hill cap point prefab does not work, as the cap trigger wasn't connected to the cap point entity.

* Texture bugs, which make lighting horrible. No hardcoded fix, but there is a very easy solution done in Hammer that can be found [here](https://github.com/baldengineers/easytf2_mapper/wiki/Texture-bug). We will ask for some more info on the alignment of textures from Valve, or try to work this out.

* When creating prefabs that have entities, some brackets may be cut off from the end of an entity segment. It is caused by an error in createPrefab, and will be taken care of before the next release.
