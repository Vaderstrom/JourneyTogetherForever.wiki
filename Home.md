**Level to 60 with your friends. Nobody runs ahead, nobody falls behind.**

A World of Warcraft addon for leveling together: your friends, your party, a duo or a whole group of one faction.
You create a **fellowship**, invite your group in one click, and walk the road to 60 as a book of **chapters**. Each
chapter has a level floor, a level cap and the dungeons you clear as a group. When the chapter is done, the next one
opens for everyone.

Built for **WoW Forever**.

![The tracker under the game's quest tracker: the chapter, your next step and who is online](https://raw.githubusercontent.com/Vaderstrom/JourneyTogetherForever/main/.github/screenshots/tracker.jpg)

![The Chapter page: the stage track, the dungeons and who has cleared what](https://raw.githubusercontent.com/Vaderstrom/JourneyTogetherForever/main/.github/screenshots/chapter.jpg)

![A big banner: Chapter IV unlocked](https://raw.githubusercontent.com/Vaderstrom/JourneyTogetherForever/main/.github/screenshots/chapter-unlocked.jpg)

**At a glance**
- **Chapters, not a race**: the road to 60 in chapters, each with a floor, a cap and dungeons you clear together.
  Nobody runs ahead, and nobody is left behind.
- **No bookkeeping**: levels, clears from boss kills, quests and attunements are picked up as you play.
- **Ready for every dungeon**: each dungeon has a page with its quests in the order you act, the chains to start
  early, and who in the fellowship is ready.
- **Challenge modes**: Hardcore Fellowship, Shared lives, Lord of the Rings, Race to 60 and ten more, chosen when
  the fellowship is founded.
- **Your story, kept**: a Chronicle of every run, Firsts as a cabinet of medals, and Moments with who was there.
- **A group photo**: the whole fellowship in 3D on the whole screen, with poses and backdrops.
- **Around the campfire**: who in the fellowship can craft what, the camp you can build together, and nine games by
  the fire, also with players near your campfire who are not in the fellowship.
- **A book, or part of the game**: an open leather book of its own, or its pages inside the game's own map, Social,
  Professions and calendar windows.
- **Your fellowship, your way**: your own journey, a rulebook anyone can propose changes to, Gatherings, a Guild
  Master tournament and posts to your Discord.
- **Or on your own**: follow the journey alone, with your own journey and challenges, until you find a fellowship.

## In this wiki
- **[Features](Features)**: everything the addon does, with pictures, on 6 pages:
  [Play together](Play-together), [Around the campfire](Around-the-campfire), [Challenge modes](Challenge-modes), [Lead the fellowship](Lead-the-fellowship), [Memories](Memories), [On your screen](On-your-screen).
- On this page: [how it works](#how-it-works), [commands](#commands),
  [playing at different times](#playing-at-different-times), [status](#status), [install](#install) and
  [license and credits](#license-and-credits).

## How it works
- A **fellowship** is a group of characters of one faction, from any guild or none. It has two ranks: the **Leader**
  and the **Adventurers**. Joining is by invitation only.
- The **journey** is the road from level 1 to 60: a **Prologue** for levels 1-15, then chapters such as
  *Heroes Awaken, 15-21* or *The Wailing and the Wolf, 21-25*. The Forever journey, with every
  dungeon, has 15 chapters; the Classic journey, only Classic's own dungeons, has 12.
- Each chapter has a **floor** (the lowest level) and a **cap** (the highest). Its **dungeons open** when every
  Adventurer has reached the floor (with the rule **Wait for the floor** off, they open at once and the floor is a
  level to reach). The chapter is **complete** when its dungeons are cleared; a chapter without
  dungeons is complete when everyone has reached the cap. Then the next chapter opens for the whole fellowship.
- A dungeon is **cleared** for you once you were in the group for every boss that counts, in one run or over
  several. A boss kill counts when enough Adventurers of the fellowship are in the group (4 by default).
- Each dungeon in a chapter is **Mandatory**, **From the next chapter** (it belongs to the next chapter but may be run now) or
  **Optional** (it never holds anyone back).
- Stay at or below the cap until the chapter is done. The rules say how strict that is, and fellowship runs may take
  you a level further.
- **Own pace**, the fourth play style: each Adventurer moves through the chapters alone. Your chapter is the first
  whose dungeons you have not cleared yourself in runs that count, and levels hold nobody: each chapter shows its
  dungeons' best levels as a guide instead of a floor and cap. Each dungeon row names who still needs it, with
  **Invite** while one of them is online; Where we stand lists everyone by chapter, and the Chronicle writes when each
  finishes a chapter. Switching to it, or joining, you start in the chapter of your level; back in a shared style,
  everyone goes to the chapter of whoever is furthest behind. It can be picked once everyone counted has this version.
- **Joining**: someone in a fellowship invites you by name, and the invitation shows on the **Join a fellowship** page
  and in your inbox. Choose your role and **Accept**. **Leaving** is a button on the Adventurers page; when the Leader
  leaves, the next Adventurer leads and the journey goes on for everyone else.
- **On your own**, the third way in on the Welcome page: **Create for one**. Choose your journey (WoW Forever,
  Classic, Short, Long or your own chapters) and the challenges one player can take on, then start. The chapter follows
  your level, with no floor or cap, and each dungeon, once open at your level, has its quests to pick up and its run.
  The Chronicle, the Rules (your challenges, each with Turn off) and Journey Admin are yours too. Nothing is sent to
  anyone; founding or joining a fellowship replaces it.

## Commands
- `/jtf`: open or close the book (or click the minimap button, or press Shift+J; change the key in Options → Keybindings → Journey Together Forever)
- `/jtf chapter`, `/jtf heroes`, `/jtf quests`: open those pages
- `/jtf photo`: the group photo
- `/jtf news`: What's New
- `/jtf settings`: Settings

## Playing at different times
Adventurers' addons talk to each other with whispers in the background; nothing goes through a server. Every addon
keeps its own copy of the fellowship and catches up from the others when you log in, so changes made while you were
offline arrive once someone who has them is online. In dungeons and during boss fights the game holds addon messages;
they go out when you leave. Characters you have not played for a while show "as of" when you last did.

## Status
Journey Together Forever is released for WoW Forever. Every version is checked in WoW Forever with the addon's own
self-test and screenshot tour. Everyone in a fellowship should use the same version: the addon tells you when a newer one
is out.
Please report problems as [GitHub issues](https://github.com/Vaderstrom/JourneyTogetherForever/issues), with a screenshot and the text of any Lua error (`/console scriptErrors 1`).
The bug button in the book's header has the addresses to copy and your version.
[CHANGELOG.md](https://github.com/Vaderstrom/JourneyTogetherForever/blob/main/CHANGELOG.md) lists what changed.

## Install
Install it with the [CurseForge app](https://www.curseforge.com/wow/addons/journey-together-forever), or download the
zip from the [latest GitHub release](https://github.com/Vaderstrom/JourneyTogetherForever/releases/latest) and unpack it
into `World of Warcraft/_forever_/Interface/AddOns/` (the folder must be called `JourneyTogetherForever`). Restart the
game fully after installing or updating, then type `/jtf`.

## License and credits
MIT License, see [LICENSE](https://github.com/Vaderstrom/JourneyTogetherForever/blob/main/LICENSE). Copyright (c) 2026
Vaderstrom.


- Dungeon and boss data comes from the game's own data tables, via [wago.tools](https://wago.tools).
- Questie, Attune, Spoken and Lore Forever are other people's addons. Journey Together Forever opens
  them when you have them installed.

Journey Together Forever is designed and developed by **Vaderstrom**. Claude, Anthropic's AI assistant, has assisted in
its development.
