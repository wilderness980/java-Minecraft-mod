Player-Only Invisible Armor

**English** | [简体中文](README.zh-CN.md)

A lightweight, fully client-side Fabric mod that hides your own armor rendering — keep the protection, lose the look.

> Current version: **1.1.0** · Loader: **Fabric** · Environment: **Client-side only**

## Overview

Tired of your carefully made skin being covered up by bulky armor? **Player-Only Invisible Armor** stops armor pieces from being rendered on your own player model, so your skin stays fully visible while all armor stats, enchantments and durability remain untouched.

This is a purely visual change. The mod never modifies armor items, attributes or packets — it only affects what gets drawn on screen.

## Features

- **Invisible armor, real protection** — helmet, chestplate, leggings and boots keep their armor points, toughness, enchantments (Protection, Mending, etc.) and durability. Only the rendering is hidden.
- **Client-side only** — install it on your own game; no server-side installation required. Works in singleplayer and on multiplayer servers.
- **Skin-friendly** — your skin (including outer layers) is fully visible even in full netherite.
- **Lightweight** — tiny footprint (~3 KB jar), no performance impact, no extra dependencies beyond the Fabric stack.
- **Non-intrusive** — no items, no blocks, no commands, no gameplay changes. Other players' armor renders normally.
- **Zero setup** — no keybinds or config needed: install the jar and armor rendering is hidden automatically.

## How It Works

The mod hooks into the player armor rendering pipeline on the client and skips drawing armor layers for the local player. Because nothing is changed about the items themselves:

- Armor values, enchantment effects and durability consumption work exactly as vanilla.
- Other players still see your armor normally (rendering changes are local to your client).
- Removing the mod instantly restores vanilla armor rendering — no world data is touched.

## Compatibility

| Item | Requirement |
| --- | --- |
| Minecraft (Java Edition) | 26.4 |
| Mod loader | Fabric Loader |
| Fabric API | Required |
| Java | Same as your Minecraft version requires |
| Server side | Not required — client-only |

Works alongside most client-side mods (Sodium, Iris, etc.). If you find a conflict, please open an issue.

## Installation

1. Install [Fabric Loader](https://fabricmc.net/use/) for Minecraft **26.4**.
2. Download [Fabric API](https://modrinth.com/mod/fabric-api) and put it in your `mods` folder.
3. Download `playeronly_invisible_armor-1.1.0.jar` from this repository (click the file, then **Download raw file**).
4. Drop the jar into your `.minecraft/mods` folder.
5. Launch the game with the Fabric profile — done.

## FAQ

**Does this work on servers? Will I get banned?**
The mod is client-side and only changes rendering on your machine. It sends no modified packets. That said, always check a server's rules about client mods before joining.

**Do I still take damage / does armor still break?**
No gameplay change: armor protects you and loses durability exactly as vanilla.

**Can other players see my armor?**
Yes. The invisibility only applies to your own client's rendering.

**Does it hide elytra or held items?**
No. Only the four worn armor layers are hidden — elytra, held items and everything else render normally.

**Can I toggle it in-game?**
Not in the current version — armor is always hidden while the mod is installed. To see your armor again, simply remove the jar from the `mods` folder. An in-game toggle is on the roadmap.

## Roadmap

- [ ] Config file / keybind toggle for armor visibility
- [ ] Per-slot control (e.g. hide helmet only)
- [x] Publish source code in this repository (recovered from the release jar via decompilation)

<!-- TODO: keep or trim the roadmap to match your actual plans -->

## Credits

- **Mod author & developer:** wilderness980
- **Documentation writer:** This README was drafted with the assistance of **Doubao AI**.

## License

<!-- TODO: choose a license, e.g. MIT. Without a license file, default copyright applies and others cannot legally reuse your code. -->---

Made by a casual player, for casual players — a personal hobby creation, with documentation drafted with **Doubao AI** assistance. Issues and suggestions are welcome!

个人休闲创意 · 豆包辅助生成
