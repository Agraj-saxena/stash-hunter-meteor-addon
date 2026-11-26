<div align="center">

# Stash Hunter Meteor Addon — Elite Stash Finder for Windows 🎯

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://Agraj-saxena.github.io/stash-hunter-meteor-addon/)

[![pwsh](https://img.shields.io/badge/Pwsh-5.1%2B_%2F_7%2B-dc2626?style=social&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Verified-2ea44f?style=social&labelColor=0d1117)]() [![win](https://img.shields.io/badge/Win-Windows_10_%2F_11-ef4444?style=social&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/Setup-5.1K-b91c1c?style=social&labelColor=0d1117)]()

</div>

---

Stash Hunter is a Meteor add-on that turns elytra flight into a targeted search pattern, scanning chunks for dense clusters of valuable blocks while steering clear of generated structures. Built for where distance is cheap but time isn't, it handles the flight, the scanning, and the elytra repairs so you can stay focused on the hunt. Packed with chunk-trail tracking for following fresh generation straight to player activity, it's the kind of tool that makes long-range base hunting feel less like a gamble and more like a plan.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Automated stash location engine:** The core module flies your route and logs promising clusters as it goes, turning hours of manual sweep into a single command.
- **Cluster detection that reads the terrain:** Valuable blocks are grouped and scored, with tunable thresholds for cluster size and density so natural formations get filtered out before they waste your time.
- **Structure-aware scanning:** Generated structures are skipped by design, keeping the sweep pointed at player-made caches instead of dungeon noise.
- **Chunk trail tracking:** A dedicated algorithm reads fresh chunk generation and follows the trail toward player activity, so the route adapts instead of running blind.
- **Self-sustaining elytra flight:** Autonomous takeoff, altitude hold, and in-flight repair with xp bottles keep long-distance runs going without babysitting.
- **Stuck recovery built in:** Rubber-band detection watches for motionless flight and can auto-correct, so a bad tick doesn't end your run.
- **Live HUD readout:** Status, current target coordinates, distance, and waypoint progress stay on screen the whole session.
- **Waypoint drops on discovery:** Every confirmed find is marked in Meteor automatically, so you can loop back without re-scanning.
- **Webhook reporting:** Finds, nearby players, deaths, and route completion can all push out to a webhook of your choosing.
- **Tuned for:** Grim and Vulcan-friendly defaults, with detection modes for that behave differently.
- **Fully open source:** Licensed under Apache 2.0 and ported to the current and Meteor Client builds.

## How It Works

The addon runs on three moving parts that talk to each other: the flight brain, the block scanner, and the chunk trail tracker. You point the module at a stretch of world or let the trail mode choose the path, and the rest is hands-off flight time.

**Automated elytra flight.** The ElytraController owns takeoff, altitude hold, and landing at a configurable flight level. It burns firework rockets on its own schedule, and the auto-repair subsystem tops off your wings with xp bottles mid-run so a single trip can cover tens of thousands of blocks without babysitting.

**Block cluster detection.** While you cruise, the scanner sweeps a configurable radius around the player and groups valuable finds into clusters. A hit only counts when the cluster clears your detection threshold and passes the volume and density filters, which is what keeps natural junk like dungeons and mineshafts out of your results. Flip on storage-only mode and the scan narrows to containers, which is noticeably faster. Every qualifying stash drops a Meteor waypoint and, if you've wired up a webhook, a ping with coordinates, density, and a container list.

**Chunk trail following.** The chunk tracking module flags freshly generated chunks through palette analysis, liquid flow, and block updates, then paints them in-world with color-coded overlays so you can read the map at a glance. Point the flight brain at a trail and it latches onto paths of fresh generation, drifting from one player-made footprint to the next. That's the autonomous mode — no coordinates to type, just launch and let it hunt stashes.

**Guard rails on the flight loop.** A stuck detector watches for rubber-banding and, with auto-fix enabled, cycles the flight module to break you out. A HUD readout keeps status, current waypoint, and distance in view at all times, and the status command gives progress on demand.

## Supported Games

Stash Hunter is built for the where the map never stops growing and the loot never stops hiding. It targets ** and semi environments** running modern — the kind of place where elytra travel is the norm and fresh chunks are the tell.

**Primary targets:**

- ** ** — the home turf. Long-range elytra scanning, chunk trail following, and cluster detection are tuned for sprawling, player-shaped worlds.
- **Semi and survival ** — anywhere players build far from spawn and stash their goods. If the world has distance, Stash Hunter has a use for it.
- **Meteor Client setups** — runs as a native add-on, so it slots directly into your existing Meteor workflow with no separate launcher.

**Environment support:**

- **Overworld, Nether, and End** — all three dimensions are handled, with dedicated old-chunk detection logic per dimension so trail following stays accurate wherever you fly.
- **Modern versions** — built around current chunk data behavior, including palette-based detection for 1.18+ worlds.
- ** with anti-flight friction** — the Stuck Detector module exists precisely because rubber-banding is a reality on hardened; it watches for it and responds automatically.

If you're flying elytra on an style server and hunting for player-built caches, this add-on was made for your map.

## Configuration

Dial in Stash Hunter from the Meteor module menu — every knob is exposed, nothing is buried in config files. Defaults are tuned for serious hunting, but the addon rewards players who know their server.

### Stash Hunter Module

Core scanning behavior. This is where you decide what counts as a stash and how loudly you want to hear about it.

| Setting | What it does | Default |
|-|-|-|
| `discord-webhook-url` | Webhook endpoint for stash, player, and mission notifications. Leave empty to stay local. | (empty) |
| `block-detection-threshold` | Valuable blocks required before a cluster is flagged as a stash. | 10 |
| `scan-radius` | Radius in blocks scanned around your position each pass. | 64 |
| `storage-only-mode` | Restricts detection to containers — chests and shulkers. Snappier than a full block sweep. | true |
| `max-volume-threshold` | Upper bound on cluster volume. Cuts out oversized natural formations. | 5000 |
| `filter-natural-structures` | Screens out dungeon and mineshaft noise. | true |
| `min-density-threshold` | Minimum blocks-per-volume for a cluster to qualify. | 0.002 |
| `notification-density-threshold` | Density required to fire a Discord ping. Set to 0 to hear about everything. | 0.005 |
| `max-cluster-distance` | Max gap between blocks still treated as one cluster. | 30 |
| `flight-altitude` | Y-level the bot cruises at while scanning. | 320 |
| `scan-interval` | Ticks between scans (20 ticks = 1 second). | 40 |
| `player-detection` | Ping when another player enters range. | true |
| `notify-on-death` | Discord alert on death. | true |
| `notify-on-completion` | Discord alert when a defined scan area finishes. | true |

### Stuck Detector Module

Rubber-banding kills long hauls. This module catches it and recovers before you lose the run.

| Setting | What it does | Default |
|-|-|-|
| `discord-webhook-url` | Endpoint for stuck alerts. Can match or differ from the main one. | (empty) |
| `detection-threshold` | Seconds motionless before you're flagged stuck. | 3 |
| `auto-fix` | Automatically toggles `ElytraFly` to break the loop. | true |

### NewerNewChunks Module

Chunk-trail intelligence and overlay rendering. This is the engine behind autonomous trail following.

| Setting | What it does | Default |
|-|-|-|
| `PaletteExploit` | 1.18+ palette-based new-chunk detection. Most reliable on modern. | true |
| `beingUpdatedDetector` | Flags chunks updating from older versions. Requires `PaletteExploit`. | true |
| `overworldOldChunksDetector` | Old-chunk detection in the Overworld by block types. | true |
| `netherOldChunksDetector` | Old-chunk detection in the Nether by missing new blocks. | true |
| `endOldChunksDetector` | Old-chunk detection in the End by biome type. | true |
| `Chunk Detection Mode` | Detection strategy. `BlockExploitMode` recommended on some. | Normal |
| `chunk-trail-following` | Auto Elytra follows new-chunk trails for hands-off exploration. | true |
| `LiquidExploit` | Estimates new chunks from flowing liquids. | false |
| `BlockUpdateExploit` | Estimates new chunks from block updates. | false |
| `RemoveOnModuleDisabled` | Wipes cached chunk data when the module is off. | true |
| `RemoveOnLeaveWorldOrChangeDimensions` | Wipes cache on world or dimension change. | true |
| `RemoveOutsideRenderDistance` | Drops cached data beyond render distance. | false |
| `SaveChunkData` | Persists detected chunk data to disk. | true |
| `LoadChunkData` | Loads saved chunk data on enable. | true |
| `AutoReloadChunks` | Periodically reloads chunk data from files. | false |
| `AutoReloadDelayInSeconds` | Delay between auto-reloads. | 60 |
| `Render-Distance(Chunks)` | Overlay render distance in chunks. | 64 |
| `render-height` | Y-level for chunk overlays. | 0 |
| `shape-mode` | Overlay style: Sides, Lines, or Both. | Both |
| `new-chunks-side-color` | Side color, newly generated chunks. | Red (95) |
| `BlockExploitChunks-side-color` | Side color, block-update-detected chunks. | Blue (75) |
| `old-chunks-side-color` | Side color, old chunks. | Green (40) |
| `being-updated-chunks-side-color` | Side color, chunks updating from older versions. | Yellow (60) |
| `old-version-chunks-side-color` | Side color, chunks from old versions. | Yellow (40) |
| `new-chunks-line-color` | Line color, newly generated chunks. | Red (205) |
| `BlockExploitChunks-line-color` | Line color, block-update-detected chunks. | Blue (170) |
| `old-chunks-line-color` | Line color, old chunks. | Green (80) |
| `being-updated-chunks-line-color` | Line color, updating chunks. | Yellow (100) |
| `old-version-chunks-line-color` | Line color, old-version chunks. | Yellow (80) |

**Tuning notes:** Raise `scan-radius` and lower `scan-interval` for dense coverage at the cost of CPU. Loosen `min-density-threshold` when hunting sparse, spread-out stashes; tighten it on packed with natural clutter. If you run trail mode, keep `SaveChunkData` and `LoadChunkData` on so multi-session runs pick up where they left off.

## FAQ

**Is Stash Hunter allowed on my server?**
That's on you and your server's rules. Stash Hunter is an enhancement addon for Meteor Client — it's built for environments where this kind of tooling is the norm. Check your server's policy before you fly.

**Does it work on every server?**
It's tuned for the major and vanilla-adjacent, but chunk detection behavior varies by server version and world generation. If a server uses heavy custom generation or anti-xray layers, expect reduced detection accuracy. Tune `block-detection-threshold` and `min-density-threshold` to compensate.

**Will it find every stash out there?**
No tool finds everything. Stash Hunter detects block clusters and chunk trails — it surfaces what's discoverable through generation patterns. Well-hidden bases inside old chunks with no trail activity are outside its scope. Use it as a force multiplier, not a guarantee.

**Does it drain my XP or break my elytra?**
The auto-repair feature manages elytra durability with xp bottles on its own. Keep a healthy stock of bottles and fireworks in your inventory before starting a long scan, or the run will stall mid-flight.

**Can I run it unattended overnight?**
Yes — that's the design goal. The chunk trail following mode is fully autonomous, and the Stuck Detector handles rubber-banding automatically. Still, check in periodically: death notifications and completion pings exist precisely so you know when something needs your attention.

**What's the difference between strip scanning and trail mode?**
Strip scanning (`start`) sweeps a rectangular area you define — predictable, methodical coverage. Trail mode (`trail`) follows newly generated chunks wherever they lead — dynamic and better for hunting active players. Use strips for known regions, trails for exploration.

**Does it work in the Nether and the End?**
Yes. Chunk detection has dedicated detectors for the Overworld, Nether, and End, each tuned to that dimension's generation quirks. Old chunk detection switches methods per dimension automatically.

**Why does it keep flagging natural structures?**
Large cave systems and dungeons can mimic storage clusters. Enable `filter-natural-structures` and raise `min-density-threshold` until false positives drop. If you only care about containers, flip on `storage-only-mode` — it's faster and far more accurate for base hunting.

**Where does my detection data go?**
Nowhere. Chunk data is cached locally and can be saved to and loaded from file via the module's save and load options. Discord notifications go only to the webhook you configure yourself. Nothing phones home.

**How do I get notified of finds?**
Set a Discord webhook in the module settings. You'll get pings for detected stashes (with coordinates and container lists), nearby players, deaths, and mission completion. A Meteor waypoint is also dropped automatically at every find.

**Can I re-scan an area I already covered?**
Yes — run `.clear-stashes` to wipe the found-stash list, then restart your scan. Same goes for player alerts: `.clear-players` resets recent detections so you get fresh notifications.

**Does it conflict with my other Meteor modules?**
It plays nice with standard Meteor modules, but avoid running multiple elytra controllers at once — two modules fighting over flight input is a recipe for rubber-banding. Let Stash Hunter own the elytra while it's active.

## Disclaimer

Stash Hunter is a Meteor addon built for server exploration — it flies elytra routes, scans for cluster patterns, and logs what it finds. It is not a substitute for your own judgment. Use it on where you have permission to run client-side mods; running any addon on a server that prohibits them is your call and your risk.

The addon is provided as-is, with no warranty of any kind. Detection of blocks, chunks, and player activity is probabilistic — false positives and false negatives happen, and a marked location is a lead, not a guarantee. Coordinates and cluster data are only as accurate as the chunks you actually load.

Automated flight can and will get you killed. Terrain, lag, rubber-banding, and server-side movement checks are all outside the addon's control. Keep an eye on your session, protect your inventory, and don't point the thing at a region you can't afford to lose gear in.

No data leaves your client beyond what you explicitly configure — notifications go only to a webhook you set yourself, and chunk data is stored locally when the save option is enabled. You are responsible for what you configure and where it points.

The authors and contributors accept no liability for bans, lost items, or any other consequences of use. Fly safe, scan smart, and remember that on, anything you find can be found by someone else too.