# The Art of Stances Wiki

**The Art of Stances** is a Skyrim Custom Skill and Stance Gameplay Mod Built with **[Custom Skills Framework](https://www.nexusmods.com/skyrimspecialedition/mods/41780)** and **SKSE**.

The mod adds a dedicated Stances skill tree, native SKSE-powered stance behavior, and lightweight XP progression through valid player kills.

## What This Wiki Covers

This wiki documents the two important parts of the project:

1. **How the mod works**  
   Runtime stance behavior, Custom Skills Framework integration, XP awards, forms, configuration, and compatibility goals.

2. **How the CSF mesh was made**  
   The workflow and reusable formula for spacing any number of skill nodes in one Custom Skills Framework mesh.

## Pages

- [Getting Started](Getting-Started)
- [How It Works](How-It-Works)
- [How To Use](How-To-Use)
- [CSF Mesh Creation Guide](CSF-Mesh-Creation-Guide)
- [Configuration](Configuration)
- [Compatibility](Compatibility)
- [Developer Notes](Developer-Notes)
- [Build and Source](Build-and-Source)
- [End-to-End Examples](End-to-End-Examples)
- [Troubleshooting](Troubleshooting)
- [FAQ : General](FAQ-General)
- [FAQ : Mesh Creation](FAQ-Mesh-Creation)

## Core Design

```text
Custom Skills Framework = custom skill tree and progression UI
The Art of Stances.esp = records, globals, perks, and stance data
Stances SKSE DLL = native stance runtime and XP awards
StancesSKSE-derived code = stance implementation included with permission
INI = small player-facing configuration
```

## Credit

Portions of the SKSE stance implementation are based on Styyx's `StancesSKSE` project and are included with permission from Styyx.

Permission message:

```text
oh yeah, then go ahead and use the code as you wish
```

The permission screenshot is archived in this wiki package at:

```text
images/styyx-permission.png
```
