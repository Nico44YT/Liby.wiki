## Registering Tags on Startup
Here's how to set up block registrations and associate them with tags on startup using `LibyTagRegistry`.

```java
@LibyAutoRegister
public class BlockRegistry {
    public static final LibyBlockRegister REGISTER = new LibyBlockRegister(YourFabricMod.MOD_ID);

    public static Block BASIC_BLOCK = REGISTER.registerBlock("basic_block", new Block(AbstractBlock.Settings.create()));
    public static Block BLOCK_WITH_ITEM = REGISTER.registerBlock("block_with_item", new Block(AbstractBlock.Settings.create()), new Item.Settings());

    public static void register() {
        // Associate blocks with a tag
        // Parameters:
        // 1. Tag Identifier: Points to the tag's namespace and path (e.g., "minecraft:mineable/pickaxe").
        // 2. Source: The name of the source, helpful for debugging or identifying the source mod.
        // 3. Blocks: The list of blocks to associate with the tag.
        LibyTagRegistry.addBlocks(
            new Identifier("minecraft", "mineable/pickaxe"), 
            "Your Fabric Mod", 
            BASIC_BLOCK, 
            BLOCK_WITH_ITEM
        );
    }
}

```
For Items it's nearly the same.
```java
package group.your_fabric_mod.registry;

@LibyAutoRegister
public class ItemRegistry {
    public static final LibyItemRegister REGISTER = new LibyItemRegister(YourFabricMod.MOD_ID);

    public static Item BASIC_ITEM = REGISTER.registerItem("basic_item", new Item(new Item.Settings()));

    public static void register() {
        LibyTagRegistry.addItems(
            new Identifier("minecraft", "fishes"), 
            "Your Fabric Mod", 
            BASIC_ITEM
        );
    }
}
```