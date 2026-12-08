# Void Nexus upgrade costs v2 — Codex handoff

Base: 0g_lazy at 8a701b8dc27973f28d84f0fe863a8d5073cf9304. Project targets GTNH 2.9.0; repository audit identifies GT5-Unofficial 5.09.54.265. This draft has not been compiled or tested in-game. Apply the owner's local coding-standard skill before accepting the implementation.

## Scope and decisions

- U1–U28 material rebalancing. U17–U24 common costs: Hexanite ingot ×1, Shirabon ingot ×2, manifested psionics ingot ×3, replacing white/black dwarf ingots.
- U14 gold and silver nanites remain ×8 each; reduction to ×1 was suggested but not approved. U26/U27 retain MagMatter nanites; U28 retains Universal Collapser. Owner clarified MAX/Planck circuits are obtainable early UXV.
- U18 blank planar keystone: reject a dimension NBT tag, including zero. Verify semantics against the installed version. U28: four items registered as circuitUXV, mixed types allowed, Cosmic Mainframe is NEI representative, not an exact consumption requirement.
- Preserve all other exact item/meta and existing required-NBT subset matching. Material matching and display share the same UpgradeMaterial definition. Existing identity-based reservations and all-or-nothing consumption remain. No changes to power, stage requirements, structure, upgrades' effects or saved bitmask.
- U9 blood infuser replaces curative vat; U13 BEC IO controller replaces proposed parallel core; U17 advanced alchemical construct replaces proposed ancient furnace. These substitutions were proposed in prior review, verify with owner if questionable.

## Review unresolved references before merge

Use exact installed dev/source jars and check displayed name, item, meta, NBT, quantities, and earliest obtainable stage. Upstream source or quest data alone is not proof of the installed build.
- U3/U7–U10/U17–U24 magic items. Especially U8 Thaumcraft blockWoodenDevice@5 (arcane bore), Automagy:focusCrafting@0 (registry key not fully verified), ThaumicTinkerer:animationTablet@0; U10 TaintedMagic:ItemFocusTaint@0 (localized name); U17 Thaumcraft:blockTube@2 and blockMetalDevice@3 (candidate metadata, not verified against jar); U18 ThaumicTinkerer:skyPearl@0 and blank key NBT; U21 WarpTheory:item.warptheory.cleanser@0 and ItemResource@14; U22 ItemEldritchObject@3 (primordial pearl).
- Check ThaumicHorizons, WarpTheory and Automagy availability in the full modpack and dev environment. Do not replace unresolved materials silently. Missing inputs must fail closed and log the affected upgrade.
- Verify new named GT/Botania entries against pinned dependencies, especially U18 EOH_Infinite_Energy_Casing and U21 SpaceTimeContinuumRipper against their original exact block+meta identities. U12 star fuel meta; U13 BEC IO controller; U15 creative essentia cell; U23 void metal block; U26 SGCraft controller crystal.
- Check U14 gold/silver and six-phased copper nanite earliest production, U15 creative cell production, U25–U28 endgame progression; distinguish recipe voltage from actual acquisition. No claim of completed recursive phase audit.

## Local acceptance tests

1. Apply owner's local skill. Review diff, simplify if appropriate, check Spotless and Checkstyle, compile using cached dependencies (e.g. gradlew.bat check --offline). Record actual results.
2. Start full GTNH pack. Verify all 28 material definitions resolve and NEI displays correct counts and layout (including 7-cost slots plus controller), localization and U28 alternatives note. Current NEI uses one representative circuit; optional improvement: cycle actual registered alternatives if supported without desynchronizing matching. Check missing optional mods fail closed.
3. U1 free; successful purchase consumes exact quantities including overstack counts spread over buses; insufficient any material consumes nothing. Existing exclusions for ME/crafting/debug buses remain. Test simultaneous overlapping reservations do not double-spend.
4. U3 correct rod/cap with additional vis NBT accepted; wrong rod/cap rejected. U18 blank key accepted, bound key rejected including zero dimension ID. U28 four identical or mixed circuitUXV items across buses accepted, three or wrong ore tier rejected.
5. Existing saved upgrades remain purchased after reload. Confirm unchanged power and effects. Do not merge until owner review and actual checks pass.

Upstream evidence: GT5-Unofficial 5.09.54.265 ProcessingPlate.java, MaterialsInit.java, NaniteChain.java, BECRecipes.java; repository docs/gt-recipe-audit.md and associated external audit. Additional sources: GTNewHorizons/ThaumicHorizons registration and ItemKeystone; BloodMagic BloodRune; Botania ModItems/ModBlocks; SGCraft registration; Tainted-Magic ItemRegistry; GT-New-Horizons-Modpack quest JSONs. Exact dependency versions of external mods must be rechecked locally.
