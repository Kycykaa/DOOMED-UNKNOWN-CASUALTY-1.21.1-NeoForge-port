# DoomedMatu 1.21.1 NeoForge (Unofficial Port)

I’m Kycyka, and I’m porting [DOOMED | UNKNOWN CASUALTY](https://www.curseforge.com/minecraft/mc-mods/doomed-casualty-unknown-difficult-health-system) by MatuLives from Minecraft 1.20.1 Forge to 1.21.1 NeoForge. The port is playable and still in testing. A public release is planned, but there’s no release date or public download yet.

DoomedMatu replaces Minecraft’s usual health system with injuries you have to treat individually. A fight can leave you bleeding, with a fracture, or with organ damage, and other players can help treat you.

![Displaying the mod in the game menu](https://github.com/Kycykaa/DOOMED-UNKNOWN-CASUALTY-1.21.1-NeoForge-port/blob/main/images/1.png)

## What’s changed

- **Performance:** I reduced frame drops in the health menu, the WITNESS tablet, and the finale. I also optimized rendering for Deep Maw and some of the heavier weapons. I fixed extra rendering work that caused frame drops during treatment.
- **Quality of life:** WITNESS updates another player’s vital signs while you’re viewing them and remembers your selected tab and scroll position in the injury list.
- **Create:** I added recipes for DoomedMatu items that can be crafted using Create machinery.
- **Create Aeronautics:** Vehicle collisions can cause injuries through DoomedMatu’s health system.
- **Bug fixes:** I fixed several bugs that were already present in the original Minecraft 1.20.1 Forge version.
- **Serene Seasons:** Seasonal temperatures affect the character’s body temperature, so warm clothing and heat sources matter in winter.
- **Native NeoForge support (r9.7):** The port has been rebuilt natively for NeoForge 1.21.1, completely removing the compatibility layer previously used to run legacy Forge code.
- **Ragdoll physics:** I reworked the mod's built-in ragdoll system, improving how bodies behave.

## Co-op treatment

Right-click an injured teammate to open their health panel, even if they’re unconscious. Use the same body diagram as in your own health panel to select the injured area and apply treatment without having to aim at a specific limb.

To give oral medication, such as an antiviral, select **Head** on the diagram, choose the slot containing the medication, and click **Apply**.

You can hide the hand shown in the health panel in the appearance settings. The hand stays visible during treatment minigames even when this option is enabled.

![Co-op treatment panel with a teammate’s body diagram](images/4.png)

## Translations

The port supports English, Russian, and Chinese. Some Chinese strings were added using machine translation.

If you're starting a new translation, use the English language file from the latest build of the port. That way, you won't miss any strings added since the template was uploaded. Translate the text values and leave the keys and placeholders unchanged.

The [translation template archive](translation%20template/) is available as a reference for the file structure. It may not include the latest strings.

![Language settings](https://github.com/Kycykaa/DOOMED-UNKNOWN-CASUALTY-1.21.1-NeoForge-port/blob/main/images/2.png)

## Server settings profiles

You can save custom settings as profiles and apply them when creating a new world. You can also export a profile as a TOML config for a dedicated server, so you don’t have to enter the same settings twice.
You can edit server settings profiles directly from the in-game menu: **Mods → Doomed → Config → SERVER RULES → Open Server Rules**.

![Profile settings](https://github.com/Kycykaa/DOOMED-UNKNOWN-CASUALTY-1.21.1-NeoForge-port/blob/main/images/3.png)
