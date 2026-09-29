This page sets up a multi-loader mod (a `common` module plus one module per loader, as with Architectury Loom) on CoolCatLib: Core, and optionally Canvas.

## 1. Add the dependency

CoolCatLib is published on the ModResources Maven:

```groovy
repositories {
    maven { url = "https://raw.githubusercontent.com/ixDarkLorD/ModResources/main/maven/" }
}
```

The artifacts are `net.ixdarklord.coolcatlib:coolcatlib-<mod>-<module>:<minecraft>-<build>`, where `<mod>` is `core` or `canvas`, and `<module>` is `common`, `fabric`, `neoforge` or `forge`:

```groovy
// common/build.gradle
dependencies {
    api "net.ixdarklord.coolcatlib:coolcatlib-core-common:26.1.2-1"
    api "net.ixdarklord.coolcatlib:coolcatlib-canvas-common:26.1.2-1"   // only if you use Canvas
}

// fabric/build.gradle (neoforge/build.gradle is the same with -neoforge)
dependencies {
    api "net.ixdarklord.coolcatlib:coolcatlib-core-fabric:26.1.2-1"
    api "net.ixdarklord.coolcatlib:coolcatlib-canvas-fabric:26.1.2-1"
}
```

On Minecraft versions that are still remapped (1.21.1, 1.20.1), use Loom's `modApi` instead of `api`.

Then declare the dependency in your mod's metadata. Versions are `<minecraft>-<build>`:

```json
// fabric.mod.json
"depends": {
  "coolcatcore": ">=26.1.2-1",
  "coolcatcanvas": ">=26.1.2-1"
}
```

```toml
# neoforge.mods.toml (mods.toml on Forge)
[[dependencies.mymod]]
modId = "coolcatcore"
type = "required"
versionRange = "[26.1.2-1,)"
ordering = "AFTER"
side = "BOTH"
```

## 2. Write your constructors

Everything starts from constructor classes in your **common** module. There's one per side, and each is optional:

| Interface | Runs | Methods |
|---|---|---|
| `ModConstructor` | Both sides | `onConstructMod()`: create and `register()` your `DeferredRegister`s, register payloads, events, configs and reload listeners. `onCommonSetup()`: after registries are filled (NeoForge/Forge common setup; on Fabric, right after construction). |
| `ClientModConstructor` | Client only, so it may use client classes | `onConstructMod()`: key mappings, menu screens, tooltip components, client events. `onClientSetup()`. |
| `ServerModConstructor` | Dedicated server only | `onConstructMod()`, `onServerSetup()`. |
| `DataGenerationConstructor` | Datagen runs only | `onGatherData(DataGenerationContext context)`: add providers with `context.addProvider(...)`. |

All of them are in `net.ixdarklord.coolcatcore.api.core`.

```java
public class MyMod implements ModConstructor {
    public static final String MOD_ID = "mymod";

    @Override
    public void onConstructMod() {
        MyRegistries.BLOCKS.register();
        MyRegistries.ITEMS.register();
        MyConfigs.init();
        MyPayloads.register();
        ServerTickEvents.END.register(server -> { /* every server tick */ });
    }
}

public class MyModClient implements ClientModConstructor {
    @Override
    public void onConstructMod() {
        MenuScreenRegistry.register(MyRegistries.CRATE_MENU, CrateScreen::new);
        ClientTickEvents.END.register(minecraft -> { /* every client tick */ });
    }
}
```

> Payloads, key mappings, menu screens and tooltip components must be registered in `onConstructMod()`: NeoForge collects them through registration events that fire before common setup.

## 3. Hook them up per loader

### Fabric

No Java class is needed; list your constructors as entrypoints in `fabric.mod.json`:

```json
"entrypoints": {
  "coolcatcore:common": ["com.example.mymod.MyMod"],
  "coolcatcore:client": ["com.example.mymod.MyModClient"],
  "coolcatcore:server": ["com.example.mymod.MyModServer"],
  "coolcatcore:datagen": ["com.example.mymod.MyModData"],
  "fabric-datagen": ["net.ixdarklord.coolcatcore.api.core.fabric.FabricDataGenerationEntrypoint"]
}
```

`FabricDataGenerationEntrypoint` runs every `coolcatcore:datagen` constructor of the mod being generated. You only need it for datagen.

### NeoForge

Extend `NeoForgeModEntrypoint` with your `@Mod` class:

```java
@Mod(MyMod.MOD_ID)
public final class MyModNeoForge extends NeoForgeModEntrypoint {
    public MyModNeoForge(ModContainer container) {
        super(container);
        this.common(MyMod::new);
        this.client(() -> MyModClient::new);
        this.server(() -> MyModServer::new);
        this.dataGeneration(MyModData::new);
    }
}
```

Client and server constructors are given as a *supplier of a factory*, so their classes are never loaded on the other side. The entrypoint also exposes `container`, `modEventBus` and `modId` for any NeoForge-specific setup you still need.

### Forge (1.21.1 and 1.20.1)

Same idea, with `ForgeModEntrypoint` and Forge's loading context:

```java
@Mod(MyMod.MOD_ID)
public final class MyModForge extends ForgeModEntrypoint {
    public MyModForge(FMLJavaModLoadingContext context) {
        super(context);
        this.common(MyMod::new);
        this.client(() -> MyModClient::new);
    }
}
```

## 4. Next steps

- Register content: [[Registration]].
- React to the game: [[Events]].
- Talk between client and server: [[Networking]].
- Add settings players can edit in game: [[Configs]].
- Store data on players, entities and items: [[Attachments]].
- Make things look good: [[Canvas Screen Effects]], [[Canvas Skyboxes]], [[Canvas Text and Colors]], [[Canvas GUI]].
