# Experimental Oslo terrain slope integration

The **Clean Blueprint + Slopes** generation mode builds on the existing Clean Blueprint
mode and supports Countered's Terrain Slopes **v1.0.1** for **Minecraft Java 1.21.1 / NeoForge**.

- Install the mod, its required Architectury API and MidnightLib dependencies in the game.
- In Arnis choose Minecraft Version 1.21.1 and Clean Blueprint + Slopes.
- Generate a new test world using the same world scale, rotation and elevation settings.
- For ordinary vanilla-compatible output choose Clean Blueprint instead.

The integration uses the fractional interpolated DEM elevation and emits the closest
one-eighth-block surface height using the mod's registered slope block states. Integer
heights remain normal vanilla blocks. The first implementation handles 22 natural
materials and skips mapped roads, paths, buildings, water, bridge/tunnel footprints,
steep cliffs and a one-column safety buffer around protected geometry. Concrete
road slopes are not part of this version.

The mode is deliberately limited to Java 1.21.1. Other formats and versions fall back
to ordinary Clean Blueprint. Arnis's pre-generated LOD cache options are disabled for
the layered mode; Minecraft's LOD mods can build their own caches from the world.

This creates worlds that require the mod in Minecraft. Do not open a layered world in
a vanilla profile or remove the mod without a backup. This does not modify existing
world saves. The original Clean Blueprint branch is maintained independently.

The workflow tests block states, preservation of mapped surfaces and fractional
height arithmetic, then builds the Windows executable. Actual in-game testing is
required, particularly at road edges, slopes and tile seams.

## Terrain smoothing

- **Terrain & Nature → Terrain Smoothing Strength:** 0–24, default 8. Start at 8; try 16 or 24 for a stronger effect.
- CLI: `--slope-smoothing 8`. Zero disables the extra smoothing pass, but retains the fractional rotation fix.
- The pass uses the floating-point elevation grid before object generation or rotation, preserving linear grades, water and nearby shore cells, and sharp steps. It does not change the horizontal location of roads or building outlines. Their surface heights are derived from the filtered ground, so they still meet the terrain; their blocks remain protected from slope conversion.
- The rotation now bilinearly samples fractional coordinates and heights in the slopes mode instead of rounding them to whole blocks. This is particularly important at -30.34°.
- One World CLI projects retain the first generation's smoothing strength (old manifests default to 0). Generate a separate test world before adopting a new strength. The existing GUI One World version restriction still applies. Road surfaces still use whole blocks.
