# Design Principles
**Primary: support minimalist play**

I’ve been using VTTs for 20 years now and know that too much automation can negatively impact the game (sometimes to the point of distraction). I want to make sure that someone that just wants a map, dice, and a place for notes is my happiest customer. 
1. Simple Manual Entry to quickly note a power and support the dice rolls needed. This works easiest/fastest to market and also doesn’t change how Hero Gamers manage their characters. 
2. Import (read only) HDC files. Basically, get the read process down. I also think the character editor should be separate but share the data file for the character. That way whether it’s HeroDesigner or something else we can support it. 
3. Build a character editor as a reliable web/mobile app. This could include partnering with Dan Simon to move HD to the web/mobile.

# Hero 6E Basic
Will be a FREE ($0) system for FoundryVTT that will only include content from the Hero System 6E Basic Rulebook. You will be able to add skills, maneuvers, talents, powers etc from any Hero book, so you can do more than just what's in Hero Basic. The core functionality of the system will be present:
Combat Status
* Dice Rolling (including counting BODY)
* Speed Chart/Turn Tracking
* Character input will be manual (type it in, drag/drop skills/perks/talents/powers) with no power calculation
* Currently Available:[ https://foundryvtt.com/packages/fvtt-hero-system-6](https://foundryvtt.com/packages/fvtt-hero-system-6)

# Hero 6E Complete 
Will be a PAID ($TBD) system for FoundryVTT will include content from 6E1 and 6E2, and will be built on Hero 6E Basic with the following additions:
## Required Features
* HeroDesigner Import (minimum: custom export format; optimal: HDC upload)
* Support for Content Packs (e.g., Star Hero, Fantasy Hero, Grimoire, etc.) via the Hero Games Store
* END tracking when Power/STR used
* Charges tracking with Power with charges used
* END Reserve
* Autofire support
* BODY/STUN/END bars
* Vehicle/Computer/Minion Character Sheets
* Attack Roll Dialog
  * Manual
    * Specify damage, AP, Penetrating, Explosive, etc.
  * Hit Location
    * Called Shot
    * Special Locations
    * By Creature Type
## Optimal Features
* Support for Complete Adventures via the Hero Games Store
* Vehicle/Computer/Minion Character Sheets
* Critical Success calculation
  * System config options
  * Maximize effect
  * Formula option
* Heroic Action Point support (tracking at a minimum)
* Stunt Point calculation (Legendsmiths mechanic)
* Asset Tracking (support for NOVA6/Fate style assets)
* One-click effect application to target
  * Select target, click on effect result from chat
  * Present user with default options (e.g., raw damage vs defenses)
  * Support overrides easily
# Possible Features
* Automatic creation of attack roll macros when certain objects dragged to the hot bar
* Alternate Character Sheets optimized for skill vs power builds (or other preferences)
* AOE tool (including explosions)
* Breaking Things: is it possible to create breakable objects in Foundry
* Integration with other online services
* Targeting Automation (OCV vs DCV, effect automatically applied vs defenses)
  * This should be a system config option...for games that allow post-roll manipulation of results, targeting automation may not be appropriate.