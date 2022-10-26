This is the changelog from Steam Half-Life: Opposing Force to Half-Life: Opposing Force Updated version 1.0.0.

Fixes for bugs introduced in beta builds are not included in this list.

See the full changelog for Half-Life Updated for changes shared with the base game: https://github.com/SamVanheer/halflife-updated/wiki/Full-changelog

## Weapons

* Fixed bugs causing zoomed in weapons to restore player state incorrectly (halflife issues [#3044](https://github.com/ValveSoftware/halflife/issues/3044) and [#3045](https://github.com/ValveSoftware/halflife/issues/3045))
* Play CTF backpack powerup sound at same volume for all weapons (halflife issue [#3051](https://github.com/ValveSoftware/halflife/issues/3051))
* Fixed NPC fired 556 and 762 bullets not creating bullet decals half the time (halflife issue [#383](https://github.com/ValveSoftware/halflife/issues/383) and Updated issue [#163](https://github.com/SamVanheer/halflife-updated/issues/163))

### Knife

* Fixed chainsaw Knife (halflife issue [#2590](https://github.com/ValveSoftware/halflife/issues/2590))
* Fixed Knife using wrong time base for swing think (halflife issue [#2296](https://github.com/ValveSoftware/halflife/issues/2296))

### Pipe Wrench

* Fixed Pipe Wrench playing miss sounds multiple times (halflife issue [#3041](https://github.com/ValveSoftware/halflife/issues/3041))
* Fixed Pipe Wrench playing the wrong animations for primary attacks (halflife issue [#3042](https://github.com/ValveSoftware/halflife/issues/3042))
* Fixed chainsaw Pipe Wrench (halflife issue [#2590](https://github.com/ValveSoftware/halflife/issues/2590))
* Fixed Pipe Wrench using wrong time base for swing think (halflife issue [#2296](https://github.com/ValveSoftware/halflife/issues/2296))
* Fixed pipe wrench big swing attack not cancelling when the wrench is unequipped (halflife issue [#3253](https://github.com/ValveSoftware/halflife/issues/3253))

### Barnacle Grapple

* Fixed Barnacle Grapple playing ladder sounds (halflife issue [#1025](https://github.com/ValveSoftware/halflife/issues/1025))

### Glock

* Fixed Glock using old pre-SDK 2.0 code which broke some prediction functionality (halflife issue [#856](https://github.com/ValveSoftware/halflife/issues/856))
* Fixed Glock being able to reload when full (actually caused by outdated code noted by #856) (halflife issue [#1076](https://github.com/ValveSoftware/halflife/issues/1076))

### Desert Eagle

* Fixed Desert Eagle using wrong time base for underwater attack check (halflife issue [#1042](https://github.com/ValveSoftware/halflife/issues/1042))

### MP5

* Fixed MP5 shooting animations sometimes playing a deploy animation [#78](https://github.com/SamVanheer/halflife-op4-updated/issues/78)

### Shotgun

* Fixed CTF backpack powerup causing glitches with Shotgun reload (halflife issue [#3234](https://github.com/ValveSoftware/halflife/issues/3234))

### Displacer

* Changed Displacer room type from float to int

### Shock Rifle

* Fixed Shock Rifle only using idle animations when holding down secondary attack key and ammo regen being blocked by doing so (halflife issue [#847](https://github.com/ValveSoftware/halflife/issues/847))

### Spore launcher

* Fixed Spore grenades not saving properly, causing some of them to bounce around forever after loading a save game (halflife issue [#3038](https://github.com/ValveSoftware/halflife/issues/3038))
* Removed unnecessary sequence change in Spore grenade (halflife issue [#3074](https://github.com/ValveSoftware/halflife/issues/3074))
* Fixed CTF backpack powerup causing glitches with Spore Launcher reload (halflife issue [#3234](https://github.com/ValveSoftware/halflife/issues/3234))

### M249

* Fixed M249 belt body not syncing between client and server (halflife issue [#3237](https://github.com/ValveSoftware/halflife/issues/3237))

## Items

* Fixed Long Jump powerup not working (halflife issue [#1857](https://github.com/ValveSoftware/halflife/issues/1857))

## NPCs

### General

* Fixed "suspicious" keyvalue not being saved (makes certain friendly NPCs hostile) [#31](https://github.com/SamVanheer/halflife-op4-updated/issues/31)
* Fixed repel monster entities precaching & spawning wrong entities (halflife issue [#3052](https://github.com/ValveSoftware/halflife/issues/3052))

### Specific NPCs

* Fixed friendly grunts using wrong death sound filenames (thanks hammermaps) (halflife issue [#3036](https://github.com/ValveSoftware/halflife/issues/3036))
* Fixed Shock Troopers not playing death sounds (halflife issue [#3037](https://github.com/ValveSoftware/halflife/issues/3037))
* Fixed Voltigores not playing death sounds (halflife issue [#3039](https://github.com/ValveSoftware/halflife/issues/3039))
* Fixed Voltigore not saving its charge beams (halflife issue [#3049](https://github.com/ValveSoftware/halflife/issues/3049))
* Fixed Voltigore not saving its charged bolt attack correctly (halflife issue [#3050](https://github.com/ValveSoftware/halflife/issues/3050))
* Fixed Pit Drone not using third alert sound (halflife issue [#3053](https://github.com/ValveSoftware/halflife/issues/3053))
* Fixed Cleansuit scientist using wrong skill value to heal characters [#33](https://github.com/SamVanheer/halflife-op4-updated/issues/33)
    * Note: cleansuit scientists in vanilla Opposing Force cannot heal characters
* Made cleansuit scientist smell carcasses, meat and garbage like regular scientists
* Fixed Black Ops Osprey not interpolating (halflife issue [#3228](https://github.com/ValveSoftware/halflife/issues/3228))
* Fixed Black Ops Osprey crashing if it has no valid target (halflife issue [#3259](https://github.com/ValveSoftware/halflife/issues/3259))
* Fixed Black Ops Osprey teleporting to world origin if it isn't moving at all (halflife issue [#3260](https://github.com/ValveSoftware/halflife/issues/3260))
* Fixed Black Ops Osprey not firing trigger targets Resolves (halflife issue [#3261](https://github.com/ValveSoftware/halflife/issues/3261))
* Fixed Black Ops Osprey engine damage effects showing on wrong engine (halflife issue [#3263](https://github.com/ValveSoftware/halflife/issues/3263))
* Fixed Black Ops Apache not firing trigger targets (halflife issue [#3262](https://github.com/ValveSoftware/halflife/issues/3262))
* Fixed npc_gonome trying to play non-existent sounds [#64](https://github.com/SamVanheer/halflife-op4-updated/issues/64)
* Fixed human grunts being able to drop weapons in the intro map
* Fixed Engineer not shutting off his blow torch properly [#81](https://github.com/SamVanheer/halflife-op4-updated/issues/81)

## User Interface

* Refactored hud color usage to use RGB_YELLOWISH & RGB_HUD_COLOR constants
* Fixed player info bar in CTF gamemode showing incorrect health for dead players (halflife issue [#3243](https://github.com/ValveSoftware/halflife/issues/3243))
* Fixed CTF time remaining text displaying on non-CTF maps (halflife issue [#842](https://github.com/ValveSoftware/halflife/issues/842))

## Other

* Fixed not being able to commit suicide using the `kill` command when not in a CTF team (halflife issue [#1587](https://github.com/ValveSoftware/halflife/issues/1587))
* Fixed spectators being able to choose characters and subsequently interact with flags and some other items (halflife issue [#2897](https://github.com/ValveSoftware/halflife/issues/2897))
* Don't send `EF_BRIGHTLIGHT` effect flag for players to prevent night vision goggles from lighting things up for everybody (NEEDS PUBLIC TESTING) (halflife issue [#1858](https://github.com/ValveSoftware/halflife/issues/1858))
* Fixed ropes leaking memory (halflife issue [#3054](https://github.com/ValveSoftware/halflife/issues/3054))
* Fixed CBaseEntity::Instance(entvars_t*) crashing the game if given a null pointer (halflife issue [#3056](https://github.com/ValveSoftware/halflife/issues/3056))
* Fixed incorrect header include guard in CRopeSample.h [#29](https://github.com/SamVanheer/halflife-op4-updated/issues/29)
* Fixed FL_FAKECLIENT flag being cleared in some places (halflife issue [#3256](https://github.com/ValveSoftware/halflife/issues/3256))

## Project changes

* Added `fgd/halflife-op4.fgd`

## Code cleanup

* Removed void from functions taking no arguments (clang-tidy modernize-redundant-void-arg)
* Used override specifier where needed (clang-tidy modernize-use-override)
* Removed workarounds for conflicts between server & client code

## Game installation

### Maps
* Fixed "Temporal paradox" Xen map displaying a map title (halflife issue [#963](https://github.com/ValveSoftware/halflife/issues/963))
* Fixed Pit Worm's Nest boss death script unlocking the bridge too soon, which could cause players to get stuck with no way to progress (halflife issue [#3043](https://github.com/ValveSoftware/halflife/issues/3043))
* Fixed LD and HD Revolver models not playing the reload sound (halflife issue [#2351](https://github.com/ValveSoftware/halflife/issues/2351))