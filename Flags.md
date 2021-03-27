Read first: https://github.com/Angeschossen/LandsAPI#implementing-lands \
Example code snippets are taken from the plugin ChestProtect.

### RoleFlag
These need to be used for actions that involve players.
There are two categories of RoleFlags:
* ACTION: This should be used for physical actions, like block breaking etc.
* MANAGEMENT: This should be used for administrational actions, like trusting players etc.
```
        try {
            landsIntegration.registerFlag(new RoleFlag(ChestProtect.getPlugin(), RoleFlag.Category.MANAGEMENT, "chestprotect_lock", true, false))
                    .setIcon(new ItemStack(Material.CHEST))
                    .setDisplayName("Displayname for GUI menu")
                    .setDescription("Description for GUI menu");
        } catch (FlagConflictException | IllegalArgumentException e) {
            e.printStackTrace(); // conflict or invalid name
        }
```
Class: https://github.com/Angeschossen/LandsAPI/blob/master/src/main/java/me/angeschossen/lands/api/flags/types/RoleFlag.java 


### LandFlag
These need to be used for natural flags, like snow melting etc.
```
        try {
            landsIntegration.registerFlag(new LandFlag(ChestProtect.getPlugin(), "object_break"));
        } catch (FlagConflictException | IllegalArgumentException e) {
            e.printStackTrace(); // conflict or invalid name
        }
```
Class: https://github.com/Angeschossen/LandsAPI/blob/master/src/main/java/me/angeschossen/lands/api/flags/types/LandFlag.java


### Getting a flag
```
Flag flag = Flags.get("chestprotect_lock");
```