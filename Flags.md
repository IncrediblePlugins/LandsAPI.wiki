Read first: https://github.com/Angeschossen/LandsAPI#implementing-lands
Example code snippets are taken from the plugin ChestProtect.

### Creating a new Flag
```
        try {
            landsIntegration.registerFlag(new RoleFlag(ChestProtect.getPlugin(), RoleFlag.Category.MANAGEMENT, "chestprotect_lock", true, false))
                    .setWarState(true)
                    .setIcon(new ItemStack(Material.CHEST));
        } catch (FlagConflictException | IllegalArgumentException e) {
            e.printStackTrace(); // conflict or invalid name
        }
```

### Getting a flag
```
Flag flag = Flags.get("chestprotect_lock");
```