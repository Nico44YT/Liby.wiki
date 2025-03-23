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


## Models and BlockStates

#### Step 1: Registering Block Models
The `onLibyModelLoaderInitialize` method is where you define and register models for blocks and items. Use the `LibyModel` utility to create and associate models with blocks.

#### Single-Texture Block Model
For a block that uses a single texture for all faces (e.g., a cube):

```java
LibyModel blockModel = LibyModel.createBlock(
    BlockRegistry.BLOCK_WITH_ITEM, 
    new Identifier("minecraft", "block/cube_all"), // Base model type (vanilla cube_all)
    new Identifier("your_fabric_mod", "block/block_with_item_texture") // Texture location
);
```

#### Multi-Texture Block Model
For a block that uses multiple textures (e.g., a custom model with different face textures):
```java
LibyModel blockModelMultipleTextures = LibyModel.createBlock(
    BlockRegistry.BLOCK_MULTIPLE_TEXTURES,
    new Identifier("your_fabric_mod", "block/custom_model"), // Base model type
    new Identifier("your_fabric_mod", "block/texture_1"),    // Texture for face 1
    new Identifier("your_fabric_mod", "block/texture_2")     // Texture for face 2
);
```

#### Step 2: Registering Block Item Models
To ensure the block's item (in inventory or as a drop) has a corresponding model:

```java
LibyModelRegistry.register(
    LibyModel.createBlockItem(BlockRegistry.BLOCK_WITH_ITEM),          // Model for BLOCK_WITH_ITEM's item
    LibyModel.createBlockItem(BlockRegistry.BLOCK_MULTIPLE_TEXTURES)   // Model for BLOCK_MULTIPLE_TEXTURES's item
);
```

#### Step 3: Registering Block States
Block states define how a block appears under different conditions, such as being powered or unpowered.

##### Simple Block State
For a block with a single appearance:
```java
LibyModelRegistry.addBlockState(
    new LibyBlockState(BlockRegistry.BLOCK_WITH_ITEM.getDefaultState(), blockModel)
);
```

##### Conditional Block States
For a block that changes appearance based on its state (e.g., a custom lamp):

```java
LibyModelRegistry.addBlockState(
    new LibyBlockState(
        BlockRegistry.CUSTOM_LAMP.getDefaultState().with(CustomLampBlock.POWER, false), // Off state
        customLampModel_off // Model for the "off" state
    )
);

LibyModelRegistry.addBlockState(
    new LibyBlockState(
        BlockRegistry.CUSTOM_LAMP.getDefaultState().with(CustomLampBlock.POWER, true),  // On state
        customLampModel_on // Model for the "on" state
    )
);
```

## Recipes

```java
public class YourFabricMod implements ModInitializer {

    public static final String MOD_ID = "your_fabric_mod";

    @Override
    public void onInitialize() {
        LibyRegistryLoader.load("group.your_fabric_mod.registry");

        createRecipes();
    }

    public void createRecipes() {
        LibyRecipeRegistry.addRecipe(
                new LibyShapedCraftingRecipe(
                        Identifier.of(MOD_ID, "dirt_to_diamond"), // Recipe ID
                        new String[]{"###",
                                     "# #",
                                     "###"}, // Pattern
                        new LibyIngredient[]{
                                LibyIngredient.createItem(Blocks.DIRT, '#') // Ingredient
                        },
                        Items.DIAMOND.liby$getId(), // Result
                        1 // Count
                )
        );
    }

    public static Identifier id(String name) {
        return Identifier.of(MOD_ID, name);
    }
}
```