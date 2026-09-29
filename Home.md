<div align="center">

<img src="https://raw.githubusercontent.com/ixDarkLorD/CoolCatLib/26.1.2/core/common/src/main/resources/mod_logo.png" alt="CoolCatLib: Core" width="150">&nbsp;&nbsp;&nbsp;<img src="https://raw.githubusercontent.com/ixDarkLorD/CoolCatLib/26.1.2/canvas/common/src/main/resources/mod_logo.png" alt="CoolCatLib: Canvas" width="150">

# CoolCatLib

**Write it once, run it everywhere, and make it look purr-fect.**<br>
The foundation and the visuals for multi-loader Minecraft mods, with no Architectury API needed.

[![Minecraft](https://img.shields.io/badge/Minecraft-26.1.2%20%7C%201.21.1%20%7C%201.20.1-62B47A?style=for-the-badge)](#-versions-and-loaders)
[![Loaders](https://img.shields.io/badge/Loaders-NeoForge%20%7C%20Forge%20%7C%20Fabric-E68C37?style=for-the-badge)](#-versions-and-loaders)
[![License](https://img.shields.io/badge/License-MPL--2.0-5A6BB2?style=for-the-badge)](https://github.com/ixDarkLorD/CoolCatLib/blob/master/LICENSE)<br>
[![Core downloads](https://img.shields.io/curseforge/dt/916525?style=for-the-badge&logo=curseforge&label=Core&color=F16436)](https://www.curseforge.com/minecraft/mc-mods/coolcatlib)
[![Canvas downloads](https://img.shields.io/curseforge/dt/1716397?style=for-the-badge&logo=curseforge&label=Canvas&color=B04BD1)](https://www.curseforge.com/minecraft/mc-mods/coolcatlib-canvas)

[**Getting Started**](Getting-Started) · [**API Reference**](API-Reference) · [**Source**](https://github.com/ixDarkLorD/CoolCatLib) · [**Issues**](https://github.com/ixDarkLorD/CoolCatLib/issues)

</div>

---

## 🐾 Two mods, one toolkit

<table>
<tr>
<td width="50%" valign="top">

### 🧰 CoolCatLib: Core
`coolcatcore` · `net.ixdarklord.coolcatcore`

The purr-fect foundation. One common codebase for every loader:

- **Entrypoints** that replace per-loader setup
- **Events**, **registration** and **networking**
- **Configs** in TOML, with in-game editor screens
- **Attachments**: saved and synced data on anything
- **Containers**, item transfer and **storage menus**

[Get started →](Getting-Started)

</td>
<td width="50%" valign="top">

### 🎨 CoolCatLib: Canvas
`coolcatcanvas` · `net.ixdarklord.coolcatcanvas` · *requires Core*

The cat's whiskers of visuals:

- **Screen effects**: live, animated post-processing shaders
- **Skyboxes** from JSON or code, no code needed for packs
- **Gradient and rainbow text**, anywhere text is drawn
- **Outlines**, **panels**, **pan & zoom** views
- **Easing** curves and render helpers

[See the effects →](Canvas-Screen-Effects)

</td>
</tr>
</table>

---

## ✨ Why CoolCatLib

<table>
<tr>
<td width="33%" valign="top"><b>🌍 Truly cross-loader</b><br>Your logic lives in <code>common</code>. CoolCatLib bridges events, registries, payloads, menus and client registries to Fabric, NeoForge and Forge.</td>
<td width="33%" valign="top"><b>🧩 No boilerplate payloads</b><br>Record payloads get their <code>StreamCodec</code> derived for you, from primitives to lists, maps, optionals and records.</td>
<td width="33%" valign="top"><b>⚙️ Configs players love</b><br>Searchable screens with sliders, color pickers, undo/redo, themes and presets. Server values sync live.</td>
</tr>
<tr>
<td valign="top"><b>📎 Data on anything</b><br>Attachments on entities, block entities and item stacks, with sync policies, copy on death and change events.</td>
<td valign="top"><b>📦 Inventories done right</b><br>Slot roles, per-face access, automation-style transfer and texture-free storage menus.</td>
<td valign="top"><b>🌌 Visuals without the pain</b><br>Shader effects with per-frame uniforms, layered skies, gradient text and outlines, all animated.</td>
</tr>
</table>

---

## 🚀 Thirty-second tour

```java
// Common code: runs on Fabric, NeoForge and Forge alike.
public class MyMod implements ModConstructor {
    public static final ConfigBuilder CONFIG = Config.builder("mymod", ConfigScope.SERVER);
    public static final ConfigValue<Integer> MAX_HOMES = CONFIG.intValue("maxHomes", 3).range(0, 64).slider().build();

    @Override
    public void onConstructMod() {
        CONFIG.build();
        Network.registerServerbound(PingPayload.class, (payload, context) ->
                context.getPlayer().sendSystemMessage(Component.literal("Pong from " + payload.pos())));
        PlayerEvents.JOIN.register(player ->
                player.sendSystemMessage(ColorGradient.RAINBOW.literal("Welcome, " + player.getName().getString() + "!")));
    }
}

public record PingPayload(BlockPos pos) implements CustomPacketPayload {   // no StreamCodec needed
    public static final Type<PingPayload> TYPE = new Type<>(Identifier.fromNamespaceAndPath("mymod", "ping"));
    @Override public Type<PingPayload> type() { return TYPE; }
}
```

<details>
<summary><b>Hook it up on each loader</b></summary>

**Fabric**: `fabric.mod.json`
```json
"entrypoints": { "coolcatcore:common": ["com.example.MyMod"], "coolcatcore:client": ["com.example.MyModClient"] }
```

**NeoForge**
```java
@Mod("mymod")
public final class MyModNeoForge extends NeoForgeModEntrypoint {
    public MyModNeoForge(ModContainer container) {
        super(container);
        this.common(MyMod::new);
        this.client(() -> MyModClient::new);
    }
}
```

**Forge** (1.21.1, 1.20.1): the same with `ForgeModEntrypoint` and `FMLJavaModLoadingContext`.

Full walkthrough: [Getting Started](Getting-Started).
</details>

<details>
<summary><b>Add it to your build</b></summary>

```groovy
repositories {
    maven { url = "https://raw.githubusercontent.com/ixDarkLorD/ModResources/main/maven/" }
}
dependencies {
    api "net.ixdarklord.coolcatlib:coolcatlib-core-fabric:26.1.2-1"     // or -common, -neoforge, -forge
    api "net.ixdarklord.coolcatlib:coolcatlib-canvas-fabric:26.1.2-1"   // optional
}
```
</details>

---

## 🧭 How it fits together

```mermaid
flowchart LR
    subgraph YourMod["Your mod"]
        C["common module<br/>ModConstructor · ClientModConstructor"]
        F["fabric"]
        N["neoforge / forge"]
    end
    subgraph CCL["CoolCatLib"]
        CORE["Core<br/>events · registries · network · configs · attachments"]
        CANVAS["Canvas<br/>effects · skyboxes · text · GUI"]
    end
    F -- "coolcatcore:* entrypoints" --> C
    N -- "NeoForgeModEntrypoint / ForgeModEntrypoint" --> C
    C --> CORE
    C --> CANVAS
    CANVAS --> CORE
```

---

## 📚 Documentation

| | Guide | What you'll learn |
|:-:|---|---|
| 🏁 | [Getting Started](Getting-Started) | Dependencies, constructors and per-loader entrypoints |
| 📣 | [Events](Events) | Built-in events, phases, cancelling, and events of your own |
| 🗂️ | [Registration](Registration) | Deferred registers, creative tabs, reload listeners, client registries |
| 📡 | [Networking](Networking) | Payloads, derived codecs, sending safely |
| ⚙️ | [Configs](Configs) | Scopes, builder and annotation styles, screens, themes, startup sync |
| 📎 | [Attachments](Attachments) | Persistent and synced data on entities, block entities and stacks |
| 📦 | [Containers and Menus](Containers-and-Menus) | Slot layouts, transfer, handler lookups, block entities, storage menus |
| 🛠️ | [Platform and Utilities](Platform-and-Utilities) | Platform info, brewing, datagen, helpers |
| 🌈 | [Screen Effects](Canvas-Screen-Effects) | Post-processing shaders with live uniforms |
| 🌌 | [Skyboxes](Canvas-Skyboxes) | Layered skies from JSON or code |
| 🖋️ | [Text and Colors](Canvas-Text-and-Colors) | Gradients, rainbow and outlined text, widget outlines |
| 🪟 | [GUI](Canvas-GUI) | Draggable windows, panels, pan & zoom, animations |
| 📖 | [API Reference](API-Reference) | Every public package and class of both mods |

---

## 🧱 Versions and loaders

| Minecraft | <img src="https://img.shields.io/badge/-NeoForge-E68C37?style=flat-square" alt="NeoForge"> | <img src="https://img.shields.io/badge/-Forge-1E2D44?style=flat-square" alt="Forge"> | <img src="https://img.shields.io/badge/-Fabric-DBD0B4?style=flat-square" alt="Fabric"> | Source |
|---|:-:|:-:|:-:|---|
| **26.1 – 26.1.2** | ✅ | – | ✅ | [`26.1.2`](https://github.com/ixDarkLorD/CoolCatLib/tree/26.1.2) |
| **1.21 – 1.21.1** | ✅ | ✅ | ✅ | [`1.21`](https://github.com/ixDarkLorD/CoolCatLib/tree/1.21) |
| **1.20.1** | – | ✅ | ✅ | [`1.20.1`](https://github.com/ixDarkLorD/CoolCatLib/tree/1.20.1) |

> [!NOTE]
> These pages are written against **26.1.2**. The backports share the same API, adjusted for their Minecraft version: `ResourceLocation` instead of `Identifier`, `GuiGraphics` instead of `GuiGraphicsExtractor`, and a Forge entrypoint.

> [!TIP]
> Artifacts are `net.ixdarklord.coolcatlib:coolcatlib-<core|canvas>-<common|fabric|neoforge|forge>:<minecraft>-<build>`, and mod versions follow the same `<minecraft>-<build>` form (for example `26.1.2-1`).

---

<div align="center">

Made with 🐱 by [**ixDarkLorD**](https://github.com/ixDarkLorD) · Licensed under [MPL-2.0](https://github.com/ixDarkLorD/CoolCatLib/blob/master/LICENSE)

</div>
