Welcome to the CoolCatLib wiki. CoolCatLib is two library mods for Minecraft modders:

| Mod | Mod id | Package | What it gives you |
|---|---|---|---|
| [**CoolCatLib: Core**](https://www.curseforge.com/minecraft/mc-mods/coolcatlib) | `coolcatcore` | `net.ixdarklord.coolcatcore` | Write it once, run it everywhere: a cross-loader layer (entrypoints, events, registration, networking, platform info), plus configs with in-game screens, data attachments, containers, menus and more. |
| [**CoolCatLib: Canvas**](https://www.curseforge.com/minecraft/mc-mods/coolcatlib-canvas) | `coolcatcanvas` | `net.ixdarklord.coolcatcanvas` | Visuals: full-screen shader effects, custom skyboxes, animated gradient text, outlines, GUI widgets and render helpers. Requires Core. |

With Core, a mod's logic lives in one common module and runs on Fabric, NeoForge and Forge, **without Architectury API**.

## Versions

| Minecraft | Loaders | Branch |
|---|---|---|
| 26.1 – 26.1.2 | NeoForge, Fabric | [`26.1.2`](https://github.com/ixDarkLorD/CoolCatLib/tree/26.1.2) |
| 1.21 – 1.21.1 | NeoForge, Forge, Fabric | [`1.21`](https://github.com/ixDarkLorD/CoolCatLib/tree/1.21) |
| 1.20.1 | Forge, Fabric | [`1.20.1`](https://github.com/ixDarkLorD/CoolCatLib/tree/1.20.1) |

This wiki is written against **26.1.2**. The backports have the same API, with the differences that version of Minecraft brings: `ResourceLocation` instead of `Identifier`, `GuiGraphics` instead of `GuiGraphicsExtractor`, and a Forge entrypoint. See [[Getting Started]].

## Pages

**Start here**
- [[Getting Started]]: add the dependency and set up your mod's entrypoints.

**CoolCatLib: Core**
- [[Events]]: cross-loader events and making your own.
- [[Registration]]: registries, creative tabs, reload listeners, key mappings, menu screens and tooltips.
- [[Networking]]: payloads, record payloads without a codec, and sending.
- [[Configs]]: typed configs in TOML with in-game editor screens, syncing and themes.
- [[Attachments]]: data attached to entities, block entities and item stacks, saved and synced.
- [[Containers and Menus]]: slot containers, item transfer, handler lookups, block entities and storage menus.
- [[Platform and Utilities]]: platform info, brewing recipes, datagen helpers and utilities.

**CoolCatLib: Canvas**
- [[Screen Effects|Canvas Screen Effects]]: full-screen post-processing shaders.
- [[Skyboxes|Canvas Skyboxes]]: custom skies from JSON or code.
- [[Text and Colors|Canvas Text and Colors]]: gradients, rainbow text and outlines.
- [[GUI|Canvas GUI]]: draggable windows, panels, animations and render helpers.

**Reference**
- [[API Reference]]: every public API package and class of both mods.
