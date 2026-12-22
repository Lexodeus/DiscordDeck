# Changelog

## 0.4.1 (2026-12-21)

### Fixes

- The controller buttons work in Discord again after the December 2026 Steam update. Steam had stopped using DiscordDeck's controller layout. If you changed the layout in Steam, your changes are back too.
- With **Let screen share see games** on, Discord fills the screen at full resolution. It used to look blurry when no game was running, because it was drawn at 1280x800 and stretched.

## 0.4.0 (2026-11-19)

- New setting, **Let screen share see games**: Discord runs next to your games, so you can pick the game in Discord's screen share. Before, the game wasn't listed and **Entire screen** was black. See Sharing your game in the README.

## 0.3.0 (2026-11-10)

- You can upload files with **+** → **Upload a File**. Discord's file picker used to open where you couldn't see it. Now it shows up on top of Discord, and Discord comes back when you close it. See Uploading files in the README.

### Fixes

- DiscordDeck works with Vesktop 1.6 and newer again. It stayed on "Starting Vesktop…" because Vesktop renamed its window.

## 0.2.2 (2026-10-24)

- The controller layout is also set up for the Steam Controller, for example on a Steam Machine. Before, DiscordDeck only set it up for the Steam Deck's own controls.

## 0.2.1 (2026-10-24)

- The controller layout is now set up when Steam starts, too. In 0.2.0 it only happened after DiscordDeck was reloaded.
- The Menu button (☰) opens Discord's quick switcher and View (⧉) presses Escape. In 0.2.0 these were swapped, and the quick switcher didn't open. A layout set up by 0.2.0 gets fixed automatically, and other changes you made to it stay.
- The **Controller buttons** list scrolls with the D-pad.

## 0.2.0 (2026-10-24)

- DiscordDeck now sets up a controller layout for Discord when you install it on a Steam Deck. The trackpads and sticks move the pointer and scroll, the Menu button opens Discord's quick switcher (Ctrl+K), and A presses Enter. If you picked a layout for Discord yourself, it stays.
- The Quick Access menu has a new **Controller buttons** list showing what each button does in Discord. From there you can edit the layout in Steam, or switch back to DiscordDeck's layout.

## 0.1.4 (2026-10-18)

- Position in Steam menu now lists a number for every spot among the entries you can see, counting other plugins' entries and leaving out entries a theme hides.
- If another plugin asks for the same spot, it keeps it and Discord goes right below.

### Fixes

- Pressing the Steam button or the ... button while Discord is on screen no longer freezes Steam. Discord now steps aside before the menu opens instead of right after.
- CSS Loader themes that hide Steam menu entries (such as Main Menu Hide Tabs) hide the right entries again, wherever Discord sits in the menu.
- After the plugin is reloaded or updated, Discord shows up once in the Steam menu, at its saved position.

## 0.1.3 (2026-10-17)

- The Quick Access menu now mentions under the Close button that you can also close Discord by highlighting it in the Steam menu and pressing X.

## 0.1.2 (2026-10-17)

### Fixes

- The D-pad works on Steam's keyboard every time after Steam + X. Before, it sometimes couldn't move between keys.
- Leaving or reloading the plugin no longer leaves a background process running on the Steam Machine.

## 0.1.1 (2026-10-16)

- Discord's icon in the Steam menu turns light blue while Discord is running, instead of glowing. The glow setting in the Quick Access menu is gone.

### Fixes

- Steam no longer freezes when you press the Steam button while Discord is on screen.

## 0.1.0 (2026-10-16)

- Adds Discord to the Steam menu. Picking it opens the official Discord app or Vesktop (Discord with Vencord) installed from Discover, and starts it first if it isn't running.
- Discord no longer needs to be added as a non-Steam game, and doesn't take up a running game slot.
- Discord keeps running in the background after you leave it with the Steam button, so you stay in voice chat while you play.
- The Steam menu and Quick Access menu open over Discord, so you can get back to Steam at any time.
- Type messages with Steam's keyboard: press Steam + X while Discord is open, type in the message box, and press Enter to send it. Turn off sending in the Quick Access menu to only put the text into Discord's text field.
- Discord's icon in the Steam menu lights up while Discord is running. Set how brightly it glows, or turn it off, in the Quick Access menu.
- Close Discord by pressing X on its Steam menu entry, or with the Close button in the Quick Access menu.
- Choose which app to open, Discord or Vesktop, and where Discord sits in the Steam menu, from the Quick Access menu.
