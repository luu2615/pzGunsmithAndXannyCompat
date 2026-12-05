# Gunsmith - Xanny Arms Compatibility [B42]

A Project Zomboid Build 42 compatibility patch adding **Gunsmith** (`weapongunsmith`) crafting support for **Xanny Arms** (`XannyArmsCore` + `XannyArmsGunPack`).

## Features

- **129 Firearm Crafting Recipes**: Covers all Xanny Arms firearms across Gunsmith tiers:
  - Revolvers (`Gunsmith:1`, `GSmith.WeaponPartsRevolver`)
  - Standard Handguns (`Gunsmith:2`, `GSmith.WeaponPartsHandgun`)
  - Heavy Magnum Pistols / Desert Eagle (`Gunsmith:4`, `GSmith.WeaponPartsHandgun`)
  - Shotguns & Civilian Bolt-Action Rifles (`Gunsmith:4`, `GSmith.WeaponPartsShotgun` / `GSmith.WeaponPartsRifle`)
  - SMGs / 9mm Carbines (`Gunsmith:5`, `GSmith.WeaponPartsAuto`)
  - Assault Rifles (`Gunsmith:6`, `GSmith.WeaponPartsAuto`)
  - Belt-Fed LMGs & Anti-Materiel Rifles (`Gunsmith:8`, `GSmith.WeaponPartsAuto` / `GSmith.WeaponPartsRifle`)
- **376 Attachment & Magazine Recipes**:
  - **Magazines** scaled by capacity (`<=15`, `16–35`, `36–49`, `50+` rounds)
  - **Optics** split into 1x Red Dots/Holos (`Gunsmith:2`), Magnified Scopes (`Gunsmith:5`), and Thermal/Night Vision (`Gunsmith:7`)
  - **Suppressors** gated at `Gunsmith:8` (`3x AttachmentPartsMuzzle`)
  - **Rails, Handguards, Stocks, Grips, Underbarrels, and Peripherals**
- **Localized Recipe Names**: Includes `Translate/EN/Recipes.json` so all 505 recipes display clean `Assemble <Item Name>` labels in the B42 crafting menu.

## Requirements

- Project Zomboid **Build 42** (`versionMin=42.0`)
- [Gunsmith](https://steamcommunity.com/sharedfiles/filedetails/?id=weapongunsmith) (`weapongunsmith`)
- Xanny Arms Core (`XannyArmsCore`)
- Xanny Arms (`XannyArmsGunPack`)

## Notes

- Xanny Arms attachments still follow Xanny Arms' native `MountOn` weapon compatibility rules.
- All recipes respect Gunsmith's `SandboxVars.GSmith.AllowWeaponCraft` setting and `NeedToBeLearn = true` research/scrapping progression.
