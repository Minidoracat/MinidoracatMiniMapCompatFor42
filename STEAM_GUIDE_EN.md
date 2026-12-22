<!-- 指南網址：https://steamcommunity.com/sharedfiles/filedetails/?id=3817848926 -->
<!-- Steam guide source (English): the full reference for this mod; the Workshop description only summarizes, requests stay in the original thread. Format and sync: pz-family-docs/release.md「完整說明：Steam 指南」 -->
<!-- 標題：📖 MiniMap - MOD Compatibility Guide: Supported Mods, Multiplayer & FAQ -->
<!-- 摘要：Illustrated guide to the Minidoracat MiniMap MOD Compatibility pack: which third-party mods it supports, what dogs, wolves, cats and horses actually do on the map, NPC colors for Bandits and Project A-Life, map markers for Dynamic Outposts outposts and Random Airdrops airdrops, multiplayer notes, FAQ, and how support requests are evaluated. -->
=== 🚀 Quick start
[b]繁體中文版：[/b][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3817848780]小地圖 - MOD 相容包 完整說明[/url]

The mod on Steam Workshop:
https://steamcommunity.com/sharedfiles/filedetails/?id=3765182411
[olist]
[*] [b]Subscribe and enable[/b]: [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3763913359]Minidoracat MiniMap[/url] (main mod) and its requirement [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3789836701]Minidoracat UI Library[/url], this pack, and the third-party mods you want to see plus whatever they require. In multiplayer, the server must enable them all.
[*] [b]Turn on animal icons[/b]: the gear on the mini-map > Map Display Settings > Animals > turn on the switch at the top right (off by default). This turns them on for the mini-map only; for the world map, also pick "World map" in the "Wild animals" and "Livestock" rows.
[*] [b]Toggle each one[/b]: "Dogs (loaded nearby)", "Horses (loaded nearby)", "Wolves (loaded nearby)" and "Cats (loaded nearby)" appear in the species filter on the same page.
[*] [b]NPC colors[/b]: same window > Zombies > turn on the switch at the top right (off by default; in the ESC options it is called "Show zombie dots on the mini-map").
[*] [b]Outposts and airdrops[/b]: nothing to set up; with Dynamic Outposts or Random Airdrops HF enabled they show on the mini-map, and airdrops on the world map too.
[/olist]
{{img:01-animals-en.jpg}}
[i]The Animals page: the switch is at the top right, species in the middle, icon style and animal names below.[/i]
[list]
[*] [b]Game version[/b]: Build 42.23.0 or later (same as the main mod).
[*] [b]Modes[/b]: works in both singleplayer and multiplayer (Random Airdrops HF needs 1.2.0 or later for multiplayer).
[/list]
=== 🧰 Currently supported
[table]
[tr][th]Third-party mod[/th][th]Mod ID[/th][th]What it does on the map[/th][th]Icons or color[/th][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3740052292]Companion Dogs [ALPHA][/url][/td][td]CompanionDogs[/td][td]Adds dog and wolf to the species filter[/td][td]Dogs: paw-print symbol, colored dog icon; wolves: wolf-head symbol, colored wolf icon[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3791294616]CD: Cats[/url][/td][td]CompanionCat[/td][td]Adds cat to the species filter (requires Companion Dogs 0.7.0+)[/td][td]Cat symbol, colored cat icon[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3661336777]Horse Mod [B42.14+/MP SOON][/url][/td][td]Horse[/td][td]Adds horse to the species filter[/td][td]Horse-head symbol, colored horse icon[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3268487204][B42] Bandits NPC[/url][/td][td]Bandits2[/td][td]Colors its NPCs among the zombie dots[/td][td]Sky blue by default[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3803984183]Project A-Life [ALIFE NPCS][/url][/td][td]ProjectALifeNPCs[/td][td]Colors its NPCs among the zombie dots[/td][td]Green by default (sky blue when it is the only one enabled)[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3791152383]Dynamic Outposts[/url][/td][td]claimableoutposts_dynamic_hordes[/td][td]Outposts and infested points you can see are drawn on the mini-map[/td][td]Supply-type icons on a cream, green or red disc; red-ringed skull for infested points[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3789197845]Random Airdrops HF[/url][/td][td]RandomAirdropsHF[/td][td]Airdrop drop points on the mini-map and the world map[/td][td]Yellow-ringed airdrop icon[/td][/tr]
[/table]
[h3]When a supported mod is not installed[/h3]
[list]
[*] [b]Quietly does nothing[/b]: if one of these mods is not enabled, that part adds no options and no errors.
[*] [b]Only want one feature?[/b] Install just that mod and whatever it requires; CD: Cats, for example, needs Companion Dogs.
[*] [b]Requires the original mods[/b]: this pack contains nothing from them, so subscribe to them separately.
[/list]
=== 🧰 Companion Dogs
{{img:dogs.gif}}
[i]Dogs walk around nearby, and their paw prints on the mini-map move with them.[/i]
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3740052292]Companion Dogs [ALPHA][/url] (Mod ID: [b]CompanionDogs[/b])
[list]
[*] [b]Filter[/b]: "Dogs (loaded nearby)" covers both companion dogs and stray dogs.
[*] [b]Colored icons[/b]: Animals > "Animal icon style" > "Colored item icons".
[*] [b]Names[/b]: turn on "Show animal names" on the same page.
[*] [b]Markers untouched[/b]: Companion Dogs' own active/passive companion markers keep working.
[/list]
{{img:roam.gif}}
[i]Colored item icons with animal names: see which dog or horse is where at a glance.[/i]
[h3]Wolves[/h3]
[list]
[*] [b]Needs[/b]: Companion Dogs 0.9.0 or later. With the sandbox option "Aggressive animals" on, wolf packs appear in forests and attack players.
[*] [b]Filter[/b]: a separate "Wolves (loaded nearby)" entry you can untick.
[*] [b]Older Companion Dogs[/b]: has no wolves; the "Wolves" entry still appears but shows nothing.
[/list]
[h3]Cats (CD: Cats)[/h3]
[list]
[*] [b]Needs[/b]: the addon [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3791294616]CD: Cats[/url] (Mod ID: [b]CompanionCat[/b]) and Companion Dogs 0.7.0 or later.
[*] [b]Where[/b]: stray cats appear in homes, shops and pet stores, in 11 coat colors; the sandbox option [b]CatSpawnMultiplier[/b] sets how many.
[*] [b]Filter[/b]: a separate "Cats (loaded nearby)" entry you can untick; it does not appear when CD: Cats is not enabled.
[/list]
=== 🧰 Horse Mod
{{img:horses.gif}}
[i]Horses walk around nearby, and their icons on the mini-map move with them.[/i]
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3661336777]Horse Mod [B42.14+/MP SOON][/url] (Mod ID: [b]Horse[/b])
[list]
[*] [b]Filter[/b]: "Horses (loaded nearby)"; colored icons and names are turned on the same way as for dogs.
[*] [b]Nearby only[/b]: only horses already loaded near you are shown; there is no map-wide tracking.
[*] [b]Display only[/b]: does not change horse spawning, AI, equipment, or riding.
[/list]
=== 🧰 Bandits & Project A-Life
{{img:npc-colors.gif}}
[i]Shown with test NPCs: all dots start out orange, then the two NPC groups turn sky blue and green, while zombies stay orange.[/i]
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3268487204][B42] Bandits NPC[/url] (Mod ID: [b]Bandits2[/b]), [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3803984183]Project A-Life [ALIFE NPCS][/url] (Mod ID: [b]ProjectALifeNPCs[/b])
[list]
[*] [b]Settings to turn on[/b]: Map Display Settings > Zombies > turn on the switch at the top right (off by default); "Color NPCs separately" on the same page is on by default.
[*] [b]Where they are drawn[/b]: on top of the zombie dots. The switch turns them on for the mini-map only; for the world map, also pick "World map" under "Show on".
[*] [b]Change the colors[/b]: the same page has one "dot color" row per NPC mod; its note lists the NPC mods that are recognized right now.
[*] [b]Same reach[/b]: range, limit and scan interval are the same as for zombie dots, so you do not see any farther.
[*] [b]Needs a newer main mod[/b]: the main mod has to be a version with NPC colors; with an older one NPCs keep the zombie color, and animal filter support works as before.
[*] [b]Not included[/b]: Bandits camps, map-wide roaming groups, friend/foe colors.
[/list]
=== 🧰 Dynamic Outposts
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3791152383]Dynamic Outposts[/url] (Mod ID: [b]claimableoutposts_dynamic_hordes[/b])
[list]
[*] [b]Drawn on the mini-map[/b]: outposts you discovered by getting close, all of them when the server reveals them all, and claimed outposts you have access to.
[*] [b]Icons[/b]: by supply type, on the same colors as its world map: cream for normal, green for claimed, red for occupied by bandits. Active infested points are drawn as a red-ringed skull.
[*] [b]Mini-map only[/b]: the world map keeps Dynamic Outposts' own icons. When its option "Show outpost map icons" is off, the mini-map draws none either.
[*] [b]Size[/b]: follows the main mod's "Marker size (home, favorites, nav, search)" setting.
[/list]
=== 🧰 Random Airdrops HF
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3789197845]Random Airdrops HF[/url] (Mod ID: [b]RandomAirdropsHF[/b])
{{img:airdrop-en.gif}}
[i]The drop point shows up on the mini-map as soon as the airdrop is dropped. Filmed in singleplayer; multiplayer needs Random Airdrops HF 1.2.0 or later.[/i]
[list]
[*] [b]Marks the drop point[/b]: the radio only names the place; once the plane drops the airdrop, both the mini-map and the world map mark its drop point.
[*] [b]Singleplayer[/b]: when the airdrop is removed, the marker goes too. Airdrops dropped before you loaded a save are not drawn; by default the mod clears old airdrops on load anyway.
[*] [b]Multiplayer[/b]: needs Random Airdrops HF 1.2.0 or later, and only drops made while you are online are drawn; after you reconnect or the server restarts, earlier ones are not.
[*] [b]When markers go in multiplayer[/b]: estimated from the mod's sandbox option "Airdrop Removal Time" (24 hours by default), at the (setting + 1)th full in-game hour after the drop. While "Disable Despawn" is on, the marker stays.
[*] [b]The marker may go before the crate[/b]: if a player is near the drop point when time is up, the crate is removed at a later hour.
[/list]
[h3]After Dynamic Outposts or Random Airdrops HF updates[/h3]
[list]
[*] We automatically check both mods for updates every day. If markers go missing or show up in the wrong place after an update, please report it.
[/list]
=== ⚠️ Multiplayer notes
[list]
[*] [b]Servers enable everything[/b]: the main mod and its requirement UI Library, this pack, and the third-party mods with whatever they require.
[*] [b]Servers can turn NPC colors off[/b]: when the sandbox option "Allow NPC dot colors" (on by default) is off, NPCs use the zombie color. Admins with Tactical view on are not affected.
[*] [b]Dynamic Outposts[/b]: works in multiplayer, using the outpost data the server sends you.
[*] [b]Random Airdrops HF[/b]: supports multiplayer from 1.2.0. Only airdrops dropped while you are online are drawn.
[*] [b]Horse Mod in multiplayer[/b]: the pack itself works in multiplayer, but Horse Mod is currently labelled [b]MP SOON[/b] on the Workshop, and its description states that riding is not yet supported in MP.
[*] [b]Upstream limits stay[/b]: this compatibility feature does not change or bypass those upstream limitations.
[/list]
=== ❓ FAQ
[h3]I installed the pack but see no dogs, horses, wolves or cats on the map?[/h3]
[list]
[*] Make sure the main mod's animal icons are on (they are off by default).
[*] Make sure "Dogs"/"Horses"/"Wolves"/"Cats" are ticked in the species filter.
[*] Wolves need Companion Dogs 0.9.0 or later, and only appear in forests with the sandbox option "Aggressive animals" on.
[*] Cats need the CD: Cats addon (and Companion Dogs 0.7.0 or later); stray cats appear in homes, shops and pet stores.
[*] Only animals loaded near you are shown.
[/list]
[h3]There is no "Dogs", "Horses", "Wolves" or "Cats" entry in the filter?[/h3]
[list]
[*] The matching third-party mod is not enabled.
[*] In multiplayer, the server has to enable it.
[/list]
[h3]NPCs from Bandits or Project A-Life are not colored?[/h3]
[list]
[*] Make sure the main mod's "Show zombie dots on the mini-map" is on (off by default).
[*] Open the "Zombies" category of Map Display Settings: if its note does not list that mod, this pack or that mod is not enabled, or the main mod is too old.
[*] Make sure "Color NPCs separately" is ticked; in multiplayer the server may also have turned off "Allow NPC dot colors".
[/list]
[h3]I only want Companion Dogs' own markers?[/h3]
[list]
[*] Untick "Dogs" in the main mod's animal icon species filter.
[*] Companion Dogs' markers are unaffected.
[/list]
[h3]Dynamic Outposts outposts don't show on the mini-map?[/h3]
[list]
[*] Only outposts you can see are drawn: if the world map doesn't show it, neither does the mini-map, so discover it first by getting close.
[*] Make sure Dynamic Outposts' option "Show outpost map icons" is on.
[*] If the game log has lines starting with [MinidoracatMiniMapCompat], Dynamic Outposts may have changed in an update; please report it.
[/list]
[h3]No airdrop marker?[/h3]
[list]
[*] It appears once the plane has dropped the airdrop.
[*] Singleplayer: airdrops dropped before you loaded the save are not drawn.
[*] Multiplayer: Random Airdrops HF needs 1.2.0 or later; airdrops dropped before you joined are not drawn.
[/list]
=== 💬 Want another mod supported?
To request support for another mod, post in the original thread using its format: [url=https://steamcommunity.com/workshop/filedetails/discussion/3765182411/586187095760055711/]Compatibility Guide & Requests[/url]
[h3]How requests are evaluated[/h3]
[list]
[*] [b]Vanilla data first[/b]: prefer safely identifiable vanilla object data that the game already syncs.
[*] [b]No copied assets[/b]: never copy or repackage third-party code, models, textures, or sounds.
[*] [b]Read only[/b]: we only read the mod's data, never change it, and never bypass its permissions or multiplayer sync.
[*] [b]Supported even without a public interface[/b]: this pack can read the mod's internal data to draw its markers.
[*] [b]Priority[/b]: more requests for the same mod raise its research priority, but support is not guaranteed.
[/list]
=== 💬 Feedback
[list]
[*] [b][url=https://github.com/Minidoracat/MinidoracatMiniMapCompatFor42/issues]GitHub Issues[/url][/b]: for bug reports, please include
[list]
[*] your enabled mod list
[*] singleplayer or multiplayer
[*] steps to reproduce
[/list]
[*] [b][url=https://discord.gg/Gur2V67]Discord[/url][/b]: chat
[*] [b]Related[/b]:
[list]
[*] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3763913359]Minidoracat MiniMap[/url]
[*] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3789836701]Minidoracat UI Library[/url]
[*] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3809297109]Full collection[/url]
[/list]
[/list]
