# Curse Polling

###OLD
Due to what we poll at this point in time for curse mods polling can take up to 1 - 2 hours providing the file name doesn't change. say for [Dark Menagerie](http://minecraft.curseforge.com/mc-mods/224039-dark-menagerie/files) it would be "Dark Menagerie Beta 2" (it is the name you specify if you are uploading a file through the site. Not with ForgeGradle" it won't be dark_menagerie-1.7.10-beta-2.0.jar. We poll the file name you specify. Each time you change it we have to update the regex for polling of your mod to work again. The mod project can not be marked as experimental and must have a beta or release for polling to start working. here is the [Code we check](https://github.com/SinZ163/NotEnoughMods/blob/master/NEMP/NEMP_Class.py#L340-L371)

###New
Here is information on how we poll Curse mods. 
<br />
We poll using the widget that is made by a curse team member named citricsquid. The project must have a beta or a release and must not be marked as experimental as they do not sync across sites. The Widget polls curse.com. We poll the file name you entered. If it isn't in the mod's json file, then Renol will not know about it. Due to the way the widget api polls curse.com, it has a one hour caching period before it resets and updates. Data between CurseForge and curse.com is also cached for one hour, so the total delay can be up to two hours.

Example: In the case of [Dark Menagerie](http://minecraft.curseforge.com/mc-mods/224039-dark-menagerie/files), RWTema set the file name to be "Dark Menagerie Beta 2". The regex for retrieving the mod version would be "Dark Menagerie (?P<version>.+)". 

```json
    "DarkMenagerie": {
     "function": "CheckCurse",
      "active": false,
     "curse": {
          "id": "224039",
          "name": "dark-menagerie",
          "regex": "Dark Menagerie (?P<version>.+)"
        }
     },
```
Now i will explain what that code block Represents.

`"DarkMenagerie"` is the name of the mod.

`"function": "CheckCurse",` tells Nemp to use the *CheckCurse* parser for this mod.

`"active": false,` tells nemp if it should actively check that mod.

`"curse": {` starts the curse block.

`"id": "224039"` tells the *CheckCurse* function the id of the mod.

`"name": "dark-menagerie",` tells the *CheckCurse* function the name of the mod.

`"regex": "Dark Menagerie (?P<version>.+)"` tells the *CheckCurse* Function how to find the version, using a Regular Expression, or regex. <http://regex101.com/> is a good place to test these, as the site also runs on Python. **NOTE:** Unlike the other nemp parsers, *CheckCurse* will **always** be `?P<version>` as it uses the API to determine if its a version or dev.