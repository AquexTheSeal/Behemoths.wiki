# Official Behemoths Addon Wiki
Welcome to the official Behemoths addon wiki! This guide will walk you through creating custom content for the Behemoths mod.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Setting up the Addon](#setting-up-the-addon)
3. [Creating a Pandemonium Curse](#creating-a-pandemonium-curse)

## Prerequisites
 
 Before creating a Behemoths addon, you need:
 
 - Basic knowledge of Java and Minecraft modding
 - A Minecraft Forge mod project set up

## Setting Up the Addon

Since there isn't any special maven repository for this mod yet, you may either use [Cursemaven](https://www.cursemaven.com/) or [Modrinth Maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) to install Behemoths into your workspace.

## Creating a Pandemonium Curse

Pandemonium Curse are gameplay modifiers in the Behemoths mod that affects specific entities or game mechanics, making the game more challenging. Players can vote on which curses to activate, and these curses modify entity behavior, stats, or spawn mechanics. This section will show you how to make them.

You can also check out the [Behemoths' Cataclysm](https://github.com/AquexTheSeal/Behemoths-Cataclysm/tree/master/src/main/java/org/celestialworkshop/behemothscataclysm)'s source code if you want to!

---

1. Setup a `DeferredRegister` for Pandemonium Curses using the `BMPandemoniumCurses.PANDEMONIUM_CURSES_KEY` resource key.
```java
 public static final DeferredRegister<PandemoniumCurse> PANDEMONIUM_CURSES = DeferredRegister.create(BMPandemoniumCurses.PANDEMONIUM_CURSES_KEY, "my_mod_id");
   
 ```

---

 2.  Register your curse into your `DefferedRegister`. Make sure it is registered properly into your workspace.

  ```java
 public static final RegistryObject<PandemoniumCurse> MY_CURSE =
     PANDEMONIUM_CURSES.register("my_curse_name", () -> new PandemoniumCurse(ModEntities.MY_ENTITY.get()));
 ```

`PandemoniumCurse` **Parameter/s:**
- `EntityType<?> entityType`: Sets what entity will be displayed in the Pandemonium Voting screen.

3. Set your language files.
- Display name language key `"pandemonium_curse.my_mod_id.my_curse_name"`
- Display description language key `"pandemonium_curse.my_mod_id.my_curse_description"`

---

4. Implement Curse Behavior

You can check for if a specific Pandemonium Curse is active through the static `PandemoniumVotingSystem#hasPandemoniumCurse` which takes `Level` and `PandemoniumCurse` parameters.

**Example Implemenetation**

This example code sets every single entity's HP to 100 as they spawn if a specific curse is active.

```java
// This method triggers when an entity finalizes its spawning.
@SubscribeEvent
public static void onEntitySpawn(MobSpawnEvent.FinalizeSpawn event) {
    Mob entity = event.getEntity();
    ServerLevel level = event.getLevel().getLevel();
 
    // Check if your curse is active!
    if (PandemoniumVotingSystem.hasPandemoniumCurse(level, YourMod.MY_CURSE)) {
 
        // Implement your curse effect here
        // Example: Set entity health to 100 and heals them.
        entity.getAttribute(Attributes.MAX_HEALTH).setBaseValue(100);
        entity.setHealth(entity.getMaxHealth());
    }
}
```


