# DoomedMatu 1.21.1 NeoForge (Unofficial Port)

I’m Kycyka, and I’m porting [DOOMED | UNKNOWN CASUALTY](https://www.curseforge.com/minecraft/mc-mods/doomed-casualty-unknown-difficult-health-system) by MatuLives from Minecraft 1.20.1 Forge to 1.21.1 NeoForge. The port is playable and still in testing. This repository is a development showcase; there’s no public download at the moment.

DoomedMatu replaces Minecraft’s usual health system with injuries you have to treat individually. A fight can leave you bleeding, with a fracture, or with organ damage, and other players can help treat you.

<!-- Add a windowed screenshot showing Minecraft 1.21.1 and NeoForge here. -->

## What’s changed

- **Performance:** I reduced frame drops in the health menu, the WITNESS tablet, and the finale. I also optimized rendering for Deep Maw and some of the heavier weapons. I fixed extra rendering work that caused frame drops during treatment.
- **Quality of life:** WITNESS updates another player’s vital signs while you’re viewing them and remembers your selected tab and scroll position in the injury list.
- **Create:** I added recipes for DoomedMatu items that can be crafted using Create machinery.
- **Create Aeronautics:** Vehicle collisions can cause injuries through DoomedMatu’s health system.
- **Bug fixes:** I fixed several bugs that were already present in the original Minecraft 1.20.1 Forge version.
- **Serene Seasons:** Seasonal temperatures affect the character’s body temperature, so warm clothing and heat sources matter in winter.

## Translations

**Supported languages:** English, Russian, and Chinese. Some Chinese strings were added using machine translation.

All translatable text is collected in a single language file. You can edit it to revise a translation or use it as a template for a new language.

<!-- Add the language menu screenshot here. -->

## Server settings profiles

You can save custom settings as profiles and apply them when creating a new world. You can also export a profile as a TOML config for a dedicated server, so you don’t have to enter the same settings twice.
You can edit server settings profiles directly from the in-game menu: **Mods → Doomed → Settings**.
<!-- Add the server settings profiles screenshot here. -->
