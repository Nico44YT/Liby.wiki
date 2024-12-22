## Special Item Models (3D Item Model, 2D GUI Texture)
To register custom item models, such as 3D models for in-hand usage or 2D textures for GUI representation, you need to integrate with the `LibyModelLoaderEntrypoint`. Below are the steps for setup and implementation.

### Step 1: Implement `LibyModelLoaderEntrypoint`
First, modify your client entrypoint class to implement the `LibyModelLoaderEntrypoint` interface.

```java
package group.your_fabric_mod.client;

import net.fabricmc.api.ClientModInitializer;
import nazario.liby.api.registry.auto.LibyRegistryLoader;
import nazario.liby.api.models.LibyModelLoaderEntrypoint;

public class YourFabricModClient implements ClientModInitializer, LibyModelLoaderEntrypoint {

    @Override
    public void onInitializeClient() {
        // Automatically load registry entries from the specified package
        LibyRegistryLoader.load("group.your_fabric_mod.registry", LibyEntrypoints.CLIENT);
    }

    @Override
    public void onLibyModelLoaderInitialize() {
        // Register special item models here
    }
}
```

### Step 2: Add Entrypoint to `fabric.mod.json`
In your `fabric.mod.json` file, you must declare the `liby_model_loader` entrypoint alongside the standard `client` and `main` entrypoints. This tells Fabric where to find the `onLibyModelLoaderInitialize` method for model registration.

```json
"entrypoints": {
    "client": [
        "group.your_fabric_mod.client.YourFabricModClient"
    ],
    "main": [
        "group.your_fabric_mod.YourFabricMod"
    ],
    "liby_model_loader": [
        "group.your_fabric_mod.client.YourFabricModClient"
    ]
},
```

### Step 3: Register Special Models
Inside the `onLibyModelLoaderInitialize` method, use the `liby$registerItemConvertible` method to register your custom item models. For example, to create a 3D in-hand model similar to the Trident:

```java
@Override
public void onLibyModelLoaderInitialize() {
    // Register a custom 3D model for the Trident item when held in hand
    // The ModelIdentifier specifies the model's namespace and path (e.g., "custom_trident_in_hand")
    // ModelTransformation.Mode determines when this model is NOT applied (e.g., in GUI mode).
    this.liby$registerItemConvertible(
        ModItems.TRIDENT, 
        new ModelIdentifier(YourFabricMod.MOD_ID, "custom_trident_in_hand", "inventory"), 
        ModelTransformation.Mode.GUI
    );
}
```

### Explanation of Code:
`liby$registerItemConvertible`: Associates an item with a custom model and specifies the transformation modes where this model should be excluded.
* First Argument (`ModItems.TRIDENT`): The item being customized.
* Second Argument (`ModelIdentifier`): Points to the custom model resource (e.g., "modid:custom_trident_in_hand#inventory").
* Third Argument (`ModelTransformation.Mode.GUI`): Excludes the custom model in specified transformation modes (in this case, GUI).
This setup allows you to define both in-hand 3D models and GUI-specific 2D textures with ease. Use additional transformation modes in the array to fine-tune when the custom model is applied.






