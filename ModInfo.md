By including a file named `ModTheSpire.config` at the root of a mod's .jar file, the mod can tell ModTheSpire some information about itself:

* **name** Specify the name to be displayed in game (in the mod list and credits).
* **author** The mod author's name to display in the launcher and in-game credits. Separate with a comma (`,`) for multiple authors.
* **description** The mod's description to display in the launcher.
* **mts_version** The minimum version of ModTheSpire the mod supports.

Example file:
```
name=Example Mod
author=kiooeht
description=An example mod to be an example.
mts_version=2.3.0
```