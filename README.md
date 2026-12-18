# Magnificent Desolation

A modular Kerbal Space Program planet mod in a desolate but beautiful multiple-star system.

<img width="1196" height="539" alt="image" src="https://github.com/user-attachments/assets/637ff5d2-3e9f-4f76-a7c1-ac456a750fe4" />

Magnificent Desolation is a modular planet pack taking place in a system orbiting around an intermediate-mass black hole. Other stars are only a few dozen to hundred astronomical units distant--much closer than interstellar distances, but a fair bit further than typical interplanetary distances, and with higher delta-v requirements to boot.

Current modules are:
* MagDes_Core (Auox the black hole, and all of the stars (but without planets.)
* MagDes_Haun (The main home system, beginner-friendly orange dwarf system.)
* MagDes_Ada (A red dwarf star with a compact system of planets.)

MagDes is intended as a System Replacer that removes the Kerbol System, but in future there may be an interstellar destination patch that makes it an additional system visitable from Kerbin by interstellar travel.

## System Layout

Auox central cluster:
* Macula (Lone M-dwarf)
* Kareen (Lone K-dwarf)
* Kona (Lone Solar analog G-dwarf)

Leve (Green sodium-rich white dwarf)

Ada System:
* Ada (Ultracool M-dwarf)
* Ve'Eel (Small, largely molten planet)
* Ve'Lic (Small, partially molten planet)
* Ve'Gor (Small planet)
* Wilma (Tidally locked desert world)
* The Synestia (Aftermath of recent giant impact)

Rengal System:
* Remi (Binary M-dwarf)
* Revo (Binary M-dwarf)

Pentus (Superhot white dwarf with a debris disk)

Haun System: 
* Haun (K-dwarf) 
* Irecula (small planet)
* Revel (Martian Venusian hybrid)
* Ollmi (Named for the Goddess of Wine)
   * Olimar (Minor moon)
* Meir (A super-earth water world ideal for inner system gravity assists.)
    * Ripley (Triaxial Ellipsoid Moon, alt homeworld.)
	* Neih (A Moon analogue with a twist)
* Limnus (Scarred, ringed homeworld)
    * Phenom, Otempta, and Trendle, the exceptionally small single-biome moonlets.
	* Pheber (large asteroid)
	* Phenix (Recycled moon)
* Egress (a gas giant planet ideal for gravity assists to other stars.)

<img width="947" height="921" alt="image" src="https://github.com/user-attachments/assets/f5be2914-a7e3-4344-92ce-dcf5edbce7c3" />

## Installation Guide:
* Optional: start from a stock unmodified install.
* Install the mod's dependencies, then MagDes_Core and MagDes_Haun as well as any of the optional modules (presently MagDes_Ada is the only such module).
* Optional: open the game to make sure it works and has been installed correctly.
* Install the recommended mods and any other mods you wish to play with.
* Play the game!

## Dependencies: 
* KSP Community Fixes: https://github.com/KSPModdingLibs/KSPCommunityFixes/releases
    * ***IMPORTANT:*** The stock maneuver planner tool **breaks the game.** When KSP Community Fixes is installed, MagDes will turn off the stock maneuver planner entirely, thus fixing the bug.
* Kopernicus: https://github.com/Kopernicus/Kopernicus/releases
	* Must install Kopernicus release-256 or later.
    * HarmonyKSP: https://github.com/KSPModdingLibs/HarmonyKSP/releases
	* ModuleManager: https://ksp.sarbian.com/jenkins/job/ModuleManager/163/artifact/ModuleManager.4.2.3.dll
	* ModularFlightIntegrator: https://ksp.sarbian.com/jenkins/job/ModularFlightIntegrator/40/artifact/ModularFlightIntegrator-1.2.10.0.zip
	* KSPTextureLoader: https://github.com/Phantomical/KSPTextureLoader/releases
* Kopernicus Expansions: https://github.com/VabienArt/KopernicusExpansion-Continueder/releases
    * Do NOT install KopernicusExpansionExamples
* Scatterer: https://github.com/LGhassen/Scatterer/releases
    * DO NOT install StockScattererConfigs.

## Included Mods:
* ScientificRevolution: https://github.com/StollD/SciRev
* VertexMitchellNetravaliHeightmap: https://github.com/jamespglaze/VertexColorMapEmissive
* VertexColorMapEmissive: https://github.com/jamespglaze/VertexColorMapEmissive
* VertexHeightOblateAdvanced: https://github.com/jamespglaze/VertexHeightOblateAdvanced
* FarAndNearScience: https://github.com/HazelOlivia/FarAndNearScience

## Recommended Mods:
* E.V.E. True Volumetric Clouds V5: https://www.patreon.com/blackrack/posts/true-volumetric-139879553
    * Only the paid version, version 5, is currently supported.
	* you must install StockVolumetricClouds, which is included.
	* DO NOT install StockScattererConfigs.
* Distant Object Enhancement: https://github.com/net-lisias-ksp/DistantObject/releases
    * Since we use Scatterer lens flares for planets, we recommend turning off the planet flare feature as it can result in some z-fighting and other unpleasant visual behavior.
* Transfer Window Planner: https://forum.kerbalspaceprogram.com/topic/84005-112x-transfer-window-planner-v1800-april-11/
    * To avoid spurious relativistic delta-v bug, make sure the transfer time range in days is not "0", which it may default to in some cases, and which will cause TWP to try to find transfers that take arbitrarily short amount of time, using arbitrarily high delta-v.  
* ParallaxContinued: https://github.com/Gameslinx/Parallax-Continued/releases
    * MagDes' ParallaxContinued support Requires you also install AdvancedPQSTools: https://github.com/CharonSSS/AdvancedPQSTools/releases
	* Do not install the Stock system configuration and textures.
* Better Time Warp: https://forum.kerbalspaceprogram.com/topic/154935-112x-bettertimewarpcontinued-customizable-time-warp-and-lossless-physics-warp/
* Tilt'Em: https://forum.kerbalspaceprogram.com/topic/231670-112-tiltem-continued-working-planetary-axial-tilt
    * Note: Tilt'Em Continued was made in part using an LLM.
* KSP3DRings: https://forum.kerbalspaceprogram.com/topic/232124-1125-mariutils/
* Singularity: https://github.com/LGhassen/Singularity/releases


## Installation Troubleshooting:
If the mod fails to load properly, it has almost certainly been installed incorrectly. Until the game sees a public release, it must be installed manually, which some users may struggle with. Here's some general tips for troubleshooting manual mod installs:
* Make sure there are no folders in GameData that have a version number in their name and make sure there are no nested GameData folders.)
    * Incorrect Example: "Kerbal Space Program/GameData/Kopernicus-1.12.1-257/GameData/Kopernicus/..." is incorrect.
    * Correct Example:   "Kerbal Space Program/GameData/Kopernicus/..." is correct.
    * To clarify a point above: ModuleManager has a version number in its file name; that is good and fine.
* Make sure there are no nested GameData files (which can happen if you accidentally drag a mod folder into another mod folder rather than the GameData folder.)
* If you are starting from an existing modded KSP install rather than a fresh stock install, make sure you first delete any existing copies of the mod's prerequisites, and then install them again fresh, to be sure you are up to date.
* If that fails, start from scratch with a stock unmodified KSP install. (Especially if that's not what you started with at first)
* Check that you have all of the dependencies, and all of those mod's dependencies as well.
* Check that you do **NOT** have any of the following installed:
    * KopernicusExpansionExamples.
    * StockScattererConfigs.
    * ParallaxStockTerrainTextures, ParallaxStockScatterTextures, or ParallaxStockPlanetTextures
    * Visual mod packs for the stock system.
    * Planet mods for the stock system (i.e., OPM, MPE, etc)
    * Or really _any_ planet mods other than MagDes.

 If all else fails, you can reach out to us for support. Include your Kopernicus logs, your KSP.log, and the log file located in /AppData/LocalLow/Squad/Kerbal Space Program/Player.log

## Developer Commentary

A new science experiment part has been added, the Developer Commentary Record. Based on the Voyager golden record, it is a nice decorative part for any craft, but its science definitions are fourth-wall-breaking commentary by the developers. The experiment produces no science points. The part *will* work on its own, but we recommend you install (Resurfaced)[https://forum.kerbalspaceprogram.com/topic/225920-resurfaced-backwards-compatible-pbr-stockalike-shaders-for-ksp-v12ksp-1125/] for better PBR rendering of the gold material.

## Known Issues:
* Star lens flares can be a bit janky up close, and behave totally incorrectly in the Remi/Revo system
* Ripley Homeswap crashes the game on KSC load unless Tilt ‘Em is installed.

## Settings Options
The settings can be found in GameData/MagDes_Core/SETTINGS.cfg. Of particular note is the homeworld swap option. At present, two options are available: Limnus (which is quite Kerbin-like, broadly speaking), and Ripley, the airless Mars-mass moon of Meir which is so close to its parent planet that it is stretched into a triaxial ellipsoid. In many ways it is 'easy' mode, although its high axial tilt and inclined orbit makes maneuvers a little more challenging to plot.

## Science
Where relevant, some combinations of situation, experiment, and planet, are given "Dichotomies" using FarAndNearScience. This means that, for example, a slowly rotating planet could have different definitions for day time versus night time when landed, or a tidally locked planet could have "nearside" or "farside" biomes in the SpaceHigh situation (even when SpaceHigh doesn't normally do biomes). While the flavor text is not yet figured out entirely for these situations, these additional situations are implemented into the gameplay, which means more science is available. We are interested in feedback as to how much science you are getting from missions that engage in this mechanic, for the purposes of balance.

## Homeworld Lore
By default, we imagine that each homeworld option represents a mutually exclusive alternate timeline and a different way that a civilization could have come across the Auox system. But it's not out of the question that these homeworlds could be concurrent and coexist at the same time. (a narrative playthrough swapping between them, or a multiplayer game with different players on different homeworlds, might be interesting). Each homeworld has its own lore.

Here's the short version:
* **Limnus**: A second-generation space colony. People from a colony in another star system colonized this world after their generation ship crashed into Limnus. Limnus is an only marginally habitable world with a scarred past and a fraught future. Much lore exists, but is best saved for the in-game science definition text.
* **Ripley**: You play as a person-like AI called PIFIA. Her directive is to learn as much as possible about the Auox system, in hopes of one day returning that information to the homeworlds of her two 'parent' AIs. You start with probes; crewed parts are a mid-game development, and your astronauts are like a more benevolent version of Borg drones.

## Credits
### Developers:
* Lead Developer - Wolf (AKA Exo's Lab), Creator of [Minor Planets Expansion](https://forum.kerbalspaceprogram.com/topic/192848-112x-planet-pack-minor-planets-expansion/)
* Co-Developer - Luna Rose (Whirligig Girl), [Creator of Whirligig World](https://forum.kerbalspaceprogram.com/topic/166563-112x-whirligig-world-planetary-system-an-absurd-homeworld-in-an-alien-solar-system-01392-maintenance-prerelease/)
* Writer and Contributor - Nik Proxima, Creator of [Proxima: A Human Exploration of Mars](https://www.alternatehistory.com/forum/threads/proxima-a-human-exploration-of-mars.520416/)
* NearFarScience Plugin Programmer - Hazel Olivia
### Playtesters:
* Beverly
* Lima Baldwin
* Vee (Alaygrounds)
* Mythmars
* Hazel Olivia

## Tools:
MagDes's art assets were painted mostly by hand using the drawing software Krita, Glimpse, and FireAlpaca, using manual drawing tablets. It has been supplemented by procedurally generated noise PQSMods added in runtime by KSP, and by the erosion simulation features in the software Wilbur.

## AI Policy:
We have not and will not use any generative AI in the direct development of MagDes.

The configuration work and the art/textures will be made by us, and mostly directly by hand too. The biggest part of that is because making it ourselves is the fun part.

However: We feel the need to clarify that, as many of you are already aware, generative AI as a tool for programming mods is becoming very prolific in video game modding circles, and Kerbal Space Program is no exception. For instance, KittopiaTech (which is vital for the real time editing of modded planets in-game) has been rebooted using Claude. While we haven't switched to this new version yet, as Kopernicus continues to update that may become the only usable version. Magnificent Desolation may end up using tools that were themselves created in part by AI, or provide (hand-written) support patches for mods that were themselves created in part by AI.

We are doing our best to remain flexible and minimize our interface with these tools on ethical grounds, and again:
## absolutely *no* texture or config included within Magnificent Desolation itself has been or will be created by use of AI tools.

No animals were harmed in the making of this planet mod.
