| Fixed? | Bug report | Notes |
| ------ | ---------- | ----- |
| Yes | https://github.com/ValveSoftware/halflife/issues/917 | |
| No | https://github.com/ValveSoftware/halflife/issues/1587 | Op4 checks if you're on a CTF team before letting you kill yourself |
| Yes | https://github.com/ValveSoftware/halflife/issues/2088 | |
| No | https://github.com/ValveSoftware/halflife/issues/1589 | Going to need to compare sdk with op4 for this |
| Yes | https://github.com/ValveSoftware/halflife/issues/1042 | |
| No | https://github.com/ValveSoftware/halflife/issues/1256 | Probably nodes that can't connect like they do with doors |
| Yes | https://github.com/ValveSoftware/halflife/issues/966 | Rework auto aim code to always check if aim needs updating, force centered aim values for this test |
| No | https://github.com/ValveSoftware/halflife/issues/949 | Need to know what this looked like, probably HUD_PRINTNOTIFY though |
| No | https://github.com/ValveSoftware/halflife/issues/939 | Looks like a problem with r_dynamic, or lightmap texture mixing/uploading not working properly |
| No | https://github.com/ValveSoftware/halflife/issues/912 | impossible to fix without adding new attachments to models |
| Yes | https://github.com/ValveSoftware/halflife/issues/856 | Could maybe let the client predict alt fire properly, assuming sdk does it wrong as well |
| Yes | https://github.com/ValveSoftware/halflife/issues/847 | Fixed, shock roach animates properly and does not block regen while holding secondary fire |
| No | https://github.com/ValveSoftware/halflife/issues/968 | Sounds like an issue with server framerate causing elevators to move too much to get into final position, causing clipping issues with any objects standing on them, no easy fix
| No | https://github.com/ValveSoftware/halflife/issues/1279 | Rework the scoreboard code with larger buffers i guess
| Yes | https://github.com/ValveSoftware/halflife/issues/1857 | Need to take a look at a WON build to figure this out, probably a simple fix though |
| No | https://github.com/ValveSoftware/halflife/issues/1858 | The server is probably networking the EF_BRIGHTFIELD flag for players, filtering this out should stop other players from seeing it |
| Yes | https://github.com/ValveSoftware/halflife/issues/1076 | Probably a simple fix, the weapons code has pretty messy ammo checking going on in general. Already fixed in the Half-Life SDK |
| Yes | https://github.com/ValveSoftware/halflife/issues/1243 | Not a code bug, missing titles.txt entry though i doubt there was supposed to be a title here at all | 
| No | https://github.com/ValveSoftware/halflife/issues/1047 | Add a Y offset to avoid this, probably needs to be calculated based on sprite size |
| Yes | https://github.com/ValveSoftware/halflife/issues/1025 | |
| Yes | https://github.com/ValveSoftware/halflife/issues/2090 | |
| Yes | https://github.com/ValveSoftware/halflife/issues/2091 | |
| No | https://github.com/ValveSoftware/halflife/issues/851 | |
| Yes | https://github.com/ValveSoftware/halflife/issues/2092 | |