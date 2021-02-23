Many changes have been made since 2019. All changes made after [[this|https://github.com/Solokiller/halflife-op4/commit/0acdeaea6c27c6b3e1f0ef458f58b98925bc201b]] commit are new.

## Changes

* https://github.com/ValveSoftware/halflife/issues/1042: Uses correct time base now
* https://github.com/ValveSoftware/halflife/issues/966: Auto-aim angles are reset as needed
* https://github.com/ValveSoftware/halflife/issues/856: Opposing Force uses the old Glock code which has broken prediction logic
* https://github.com/ValveSoftware/halflife/issues/847: Fixed, shock roach animates properly and does not block regen while holding secondary fire
* https://github.com/ValveSoftware/halflife/issues/1857: Opposing Force physics code seems to be replaced with vanilla Half-Life physics code
* https://github.com/ValveSoftware/halflife/issues/1076: Probably a simple fix, the weapons code has pretty messy ammo checking going on in general. Already fixed in the Half-Life SDK
* https://github.com/ValveSoftware/halflife/issues/1243: Not a code bug, missing titles.txt entry though i doubt there was supposed to be a title here at all
* https://github.com/ValveSoftware/halflife/issues/1025: Same as 1857, physics code was replaced
* https://github.com/ValveSoftware/halflife/issues/2090: Uses correct animations now
* https://github.com/ValveSoftware/halflife/issues/3036: Uses the correct filenames now (Thanks hammermaps)
* https://github.com/ValveSoftware/halflife/issues/3037: Fixed in the prebuilt version
* https://github.com/ValveSoftware/halflife/issues/3039: Fixed in the prebuilt version
* https://github.com/ValveSoftware/halflife/issues/3043: Fixed in the prebuilt version
* https://github.com/ValveSoftware/halflife/issues/3038: All data is saved and an EHANDLE is used for the sprite
* https://github.com/ValveSoftware/halflife/issues/3041: Duplicate sounds have been disabled
* https://github.com/ValveSoftware/halflife/issues/3042: Animation constants are defined properly
* https://github.com/ValveSoftware/halflife/issues/1587: ClientKill only checks if you're in a team if the gamemode is CTF
* https://github.com/ValveSoftware/halflife/issues/2897: Spectators can no longer select characters
* https://github.com/ValveSoftware/halflife/issues/3044: All uses of pev->fov in the sniper rifle class have been removed
* https://github.com/ValveSoftware/halflife/issues/3045: m_fInZoom has been replaced with m_pPlayer->m_iFOV
* Don't send EF_BRIGHTLIGHT effect flag for players to prevent nvg from lighting things up for everybody (NEEDS PUBLIC TESTING) (halflife issue [[#1858|https://github.com/ValveSoftware/halflife/issues/1858]])
* Fixed Voltigore not saving its charge beams (halflife issue [[#3049|https://github.com/ValveSoftware/halflife/issues/3049]])
* Fixed Voltigore not saving its charged bolt attack correctly (halflife issue [[#3050|https://github.com/ValveSoftware/halflife/issues/3050]])
* Play CTF backpack powerup sound at same volume for all weapons (halflife issue [[#3051|https://github.com/ValveSoftware/halflife/issues/3051]])
* Fixed repel entities precaching & spawning wrong entities (halflife issue [[#3052|https://github.com/ValveSoftware/halflife/issues/3052]])
* Fixed Pit Drone not using third alert sound (halflife issue [[#3053|https://github.com/ValveSoftware/halflife/issues/3053]])
* Fixed ropes leaking memory (halflife issue [[#3054|https://github.com/ValveSoftware/halflife/issues/3054]])
* Fixed chainsaw Pipe wrench and Knife (halflife issue [[#2590|https://github.com/ValveSoftware/halflife/issues/2590]])
* Fixed Knife and Pipe Wrench using wrong time base for swing think (halflife issue [[#2296|https://github.com/ValveSoftware/halflife/issues/2296]])

Not fixed:
* https://github.com/ValveSoftware/halflife/issues/1589: Going to need to compare sdk with op4 for this
* https://github.com/ValveSoftware/halflife/issues/1256: Probably nodes that can't connect like they do with doors
* https://github.com/ValveSoftware/halflife/issues/949: Need to know what this looked like, probably HUD_PRINTNOTIFY though
* https://github.com/ValveSoftware/halflife/issues/1279: Rework the scoreboard code with larger buffers i guess

Can't be fixed:
* https://github.com/ValveSoftware/halflife/issues/939: Looks like a problem with r_dynamic, or lightmap texture mixing/uploading not working properly
* https://github.com/ValveSoftware/halflife/issues/912: impossible to fix without adding new attachments to models
* https://github.com/ValveSoftware/halflife/issues/968: Sounds like an issue with server framerate causing elevators to move too much to get into final position, causing clipping issues with any objects standing on them, no easy fix