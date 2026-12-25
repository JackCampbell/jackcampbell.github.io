<link rel="stylesheet" type="text/css" href="https://fonts.googleapis.com/css?family=Ubuntu:regular,bold&subset=Latin">
<style>
	* {
		font-family: Ubuntu, "times new roman", times, roman, serif;
	}
	img[alt='app'] {
		width: 100%;
		border: 1px solid #c4c4c4;
	}
	img[alt='panel'] {
		max-height: 520px;
		border: 1px solid #c4c4c4;
	}
	kbd {
		font-family: monospace;
		padding: 1px 5px;
		border: 1px solid #c4c4c4;
		border-radius: 3px;
	}
</style>

# QuakeMod

__QuakeMod__ is a desktop library for Quake mods and custom maps. It lists close to 2,000 maps, episodes and mods from the [Quaddicted](https://www.quaddicted.com) database. Pick one and QuakeMod downloads it, installs it and starts it in your Quake engine with one click. You don't need to unzip anything, find the right folder or type a console command.

* __Version:__ 1.0.0
* __Platform:__ macOS
* __Works with:__ Quake source ports such as vkQuake, QuakeSpasm and Ironwail
* __Source:__ [github.com/JackCampbell](https://github.com/JackCampbell)

![app](./assets/quakemod-main.jpg)

## What You Need

* __Quake__ itself. QuakeMod does not include the game: you need your own copy, with its `id1` folder (`pak0.pak` and `pak1.pak`).
* __A Quake engine__ (source port). Many modern maps go beyond the limits of the original engine, so a current port such as vkQuake, QuakeSpasm or Ironwail is recommended.
* __An internet connection__ for the first database download and for each new mod. Mods you have already downloaded install and play offline.
* For some maps, the __mission packs__ _Scourge of Armagon_ (`hipnotic`) and _Dissolution of Eternity_ (`rogue`). If a mod needs one, its folder must be in your Quake folder.

## Getting Started

1. Open QuakeMod and click __Settings__ (the gear icon at the top right).
2. Set __Quake Executable Path__ to your engine, for example `.../vkquake`.
3. Set __Quake Base Directory__ to the folder that contains `id1`. Mods are installed into this folder.
4. Click __Save__.
5. Click __Update Database__ (the circular arrows icon) to download the latest mod list and cover images. A progress bar shows each step: downloading, reading, covers and saving.

When the update finishes, the library is ready. Pick a mod and press __Play__.

## Browsing the Library

Each mod has a card with its cover image, title, release date and size. Installed mods show a green dot and an __Installed__ label, along with how long you have played them and when you last played.

* __Search:__ type a title (or a mod's ID) in the search box; the library filters as you type.
* __Game mode:__ the __All Modes__ menu shows only single player, deathmatch or cooperative mods.
* __Grid or list:__ the two icons at the top left switch between a cover grid and a compact list.
* __Card size:__ in the grid, choose __Small__, __Medium__ or __Large__ cards.
* __Detail panel:__ drag the divider between the library and the detail panel to resize it.

QuakeMod remembers your view, card size and panel width the next time you open it.

![app](./assets/quakemod-list.jpg)

### Favorites, Hidden Mods and Recently Played

The icons at the top right open three lists of your own:

* __Favorites:__ the mods you have starred.
* __Hidden Mods:__ the mods you have hidden from the library. You can unhide them from here.
* __Recently Played:__ the mods you played most recently.

Right-click a card to add it to your favorites, hide it or show its details.

## Mod Details

Select a mod to see its details on the right:

* The cover image and the author's description
* __Author__, __Date__, __Size__ and __Type__ (single map, episode or mod)
* __Startmap:__ the map the mod starts on, and how many more it includes
* __Cmdline:__ the arguments QuakeMod passes to the engine, for example `-game tiddles +map garrison`
* __Depends:__ the mods or mission packs this mod needs
* __Links:__ the mod's homepage, reviews and other pages, such as its soundtrack or extra skins. Click a link to open it in your browser.
* __Installed__, __Play Time__ and __Last Played__
* __Checksum:__ the SHA-256 of the download, used to check that the file arrived intact

## Playing a Mod

Press __Play__. If the mod isn't installed yet, QuakeMod first downloads it, checks its checksum, unpacks it into the right folder and installs any mods it depends on. Then it starts your engine with the right arguments.

QuakeMod stays usable while you play: you can browse, install or verify other mods. When you quit the game, it updates the mod's play time and last played date.

### Choosing a Start Map

Episodes and map packs often have several start maps. Open the menu next to __Play__ (the arrow on the right) to see the __Start Map__ list, and pick the map you want to play. The __Play__ button itself always starts the first map.

![panel](./assets/quakemod-maps.jpg)

The same menu has the other actions for the selected mod:

* __Add to Favorites__
* __Install:__ download and install the mod without starting the game
* __Verify:__ check that the download is intact and every installed file is still on disk
* __Uninstall:__ remove the mod's files
* __Hide from list__

Uninstall removes only the files that came with the mod, and any folders it created that are left empty. It never touches Quake's own `pak` files in `id1`.

## Launch Options

__Settings__ also holds the options passed to the engine every time you play:

* __Window:__ run in a window instead of full screen
* __Resolution:__ from 640 × 480 up to 3840 × 2160
* __Safe Mode__, __No Light__ and __Developer__ mode
* __Mouse Look__ and __Crosshair__
* __Heap Size__ in MB, for very large maps
* __Sound Volume__, __Ambient Volume__, __Mouse Scale__ and __Gamma__

The __Command Line__ box shows the exact arguments these options produce.

![panel](./assets/quakemod-settings.jpg)

## Playing Offline

__Download All for Offline__ (the download icon next to Update Database) downloads every mod's archive in advance. After that, you can install and play any mod without an internet connection.

## Console

The __Console__ icon at the top right opens a log at the bottom of the window. It shows what QuakeMod is doing: downloads, installed files, verification results and the exact command used to start the game. If a mod doesn't start, look here first.

![app](./assets/quakemod-library.jpg)

## Keyboard

| Key | Action |
|---|---|
| <kbd>←</kbd> <kbd>→</kbd> <kbd>↑</kbd> <kbd>↓</kbd> | Move between mods |
| <kbd>Enter</kbd> | Play the selected mod |
| <kbd>Esc</kbd> | Close a dialog or menu |

## Where Your Files Are

* __Mods__ are installed into the Quake Base Directory you set, in the folder each mod expects, for example `id1/maps` or the mod's own folder.
* __QuakeMod's own data__ is in `~/Documents/QuakeMods`:
  * `quakemod.db`: your library, favorites, play times and settings
  * `downloads/`: the downloaded mod archives
  * `images/`: the cover images

## Troubleshooting

* __A mod doesn't start:__ open the Console. Check that both Quake paths in Settings are correct and that your engine can run the mod; large modern maps need a recent source port.
* __"Missing dependency":__ the mod needs another mod or a mission pack. The mission packs (`hipnotic`, `rogue`) aren't in the database: copy their folders from your own copy of the game into your Quake folder.
* __Verification failed:__ some of the mod's files were changed or removed. Uninstall the mod and install it again.
* __No cover image:__ the database has no screenshot for that mod, so QuakeMod shows a placeholder.
* __A new release is missing:__ click Update Database.

## About

I made QuakeMod so that anyone can easily try the Quake community's huge body of work. It has been shaped by testing and by feedback from Quake players, and it keeps gaining new features. Mod information and files come from [Quaddicted](https://www.quaddicted.com), the long-running archive of Quake single player content. Every mod belongs to its authors.

---

| ------------------------------------------ | ------------------------------------------------------ | ----------------------------------------- |
| [E-mail](mailto:b.firat.ozdemir@gmail.com) | [Linkedin](https://www.linkedin.com/in/bfiratozdemir/) | [Github](https://github.com/JackCampbell) |


> © 2021. B. Firat OZDEMIR. All rights reserved.
