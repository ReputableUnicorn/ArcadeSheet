<img src="assets/arcadesheet-logo.png" width="350" alt="ArcadeSheet">

**Your library. Play on desktop and mobile**[\*](#play-on-mobile)**. Save to your own Google Drive.**

Turn Google Sheets into your own retro arcade. Organize your games, play in your browser, and save supported game progress to your own Google Drive. Open the same Sheet on another device to pick up where you left off. Drive uploads support games up to 16 MiB; Quick Play is local and does not save to Drive.

<img src="assets/4k-badge.png" width="420" alt="Nintendo 64 resolution options up to 4K">

Nintendo 64 includes resolution options up to 4K. Actual resolution and frame rate depend on the game, emulator settings, and hardware.

![ArcadeSheet library beside a retro cabinet drawn with colored text](assets/arcadesheet-banner.png)

## Get started

1. Create a blank Google Sheet.
2. Copy [Code.gs](Code.gs) and [appsscript.json](appsscript.json) into Apps Script.
3. Save the project, refresh your Sheet, and select **Arcade > Play**. Review and approve the required permissions.

[Full setup instructions](#set-up-arcadesheet)

<img src="assets/sfw-mode-badge.png" width="260" alt="Bonus: SFW Mode, a real monthly planner">

Playing at work? Select **SFW Mode** (Safe for Work). It pauses your game and opens a working planner! :p

## See ArcadeSheet in action

**1. Open ArcadeSheet.** From the Home tab, select **Arcade > Play**.

<img src="assets/home-in-sheets.png" width="70%" alt="ArcadeSheet Home tab with the Arcade menu open and the cursor pointing to Play">

**2. Choose your game.** Add a game to your library, or use Quick Play for a one-time session.

<img src="assets/library-in-sheets.png" width="70%" alt="ArcadeSheet game library with three diagnostic cartridges">

**3. Play inside the arcade window or go full screen.** Use Save State on supported Drive games, or open your monthly planner with SFW Mode.

<img src="assets/gameplay-in-sheets.png" width="70%" alt="Tecto, a homebrew Nintendo 64 game, running in ArcadeSheet">

## What you get

- Nine supported systems: Nintendo 64, NES/Famicom, Super Nintendo, Game Boy, Game Boy Color, Game Boy Advance, Sega Genesis, PlayStation, and classic arcade.
- A game library with optional online cover art, favorites, and console categories you can reorder.
- One-click game launch and resume, with saved controller and keyboard settings.
- Google Drive storage for compatible ROMs and save states.
- Local play for larger files and games you don't want to upload.
- SFW Mode: a working monthly planner.
- Customizable colors and backgrounds.
- Optional background animations.
- Original chiptune menu music.

## What you need

- A Google account and a desktop browser such as Chrome for setup. For mobile play, use a browser with [Desktop site enabled](#play-on-mobile).
- Game files you have the legal right to use. Commercial games and BIOS files are **not included**. Optional diagnostic cartridges are provided for testing.
- Internet access to load the open-source emulator engine. Compatibility varies by game and system.

## Set up ArcadeSheet

1. Open [Google Sheets](https://sheets.google.com/) and create a new, blank spreadsheet. Name it ArcadeSheet.
2. Select **Extensions > Apps Script**.
3. Open the **Code.gs** file in the script editor. Replace the sample code with the contents of [Code.gs](Code.gs) from this repository.
4. Open **Project Settings** (the gear icon). Enable **Show "appsscript.json" manifest file in editor**.
5. Return to **Editor**. Open **appsscript.json** and replace its contents with the [manifest](appsscript.json) from this repository. If Drive API isn't listed under **Services** after saving, add **Drive API** (v3).
6. Save the project. Return to your spreadsheet and refresh the page.
7. Select **Arcade > Play**. Google may ask you to authorize the script. Check that you're using your own account and review the permissions listed [below](#permissions-and-privacy).
8. ArcadeSheet creates the Home, Library, and Settings tabs on its first launch. If the authorization window returns you to the Sheet, select **Arcade > Play** again.

Your library starts with no personal games. To try the optional diagnostic cartridges, enable **Show test cartridges** in ArcadeSheet's Settings.

If Apps Script opens an error page or asks for the wrong account, use a browser session signed in only to the Google account that owns the new Sheet.

You can always open ArcadeSheet from **Arcade > Play**. Automatic startup is off by default. If you want it, see the optional setup below.

### Optional automatic startup

After first launch, enable **Optional automatic startup** in ArcadeSheet Settings and save. In Apps Script, open **Triggers**, choose **Add Trigger**, select the function **onOpen**, event source **From spreadsheet**, and event type **On open**. Save and authorize if prompted. Reopen the Sheet to test; if the dialog does not open, use Arcade > Play. You can disable the preference or remove your installable trigger at any time.

## How to play

- **Quick Play:** Choose a local game file and play without adding it to your library. Progress is not saved to Drive.
- **Add game:** Choose a game file, let ArcadeSheet detect its console, and save it to your library. Select Drive storage if you want to access it on another computer.
- **Choose folder:** Import a folder of recognized local games. The files stay on your device; you may need to select the folder again on another computer.
- **Play or Resume:** Start a game from the library or restore a compatible save state.

### Controls

Open the emulator toolbar and select **Control Settings** (the controller icon) to change your keyboard or gamepad controls. Choose a connected controller for each player. ArcadeSheet remembers your settings for that console, even after you close the game. Select **Reset** to restore the default controls.

If a connected controller does not appear, press one of its buttons so the browser can detect it. Controller support depends on your device and browser.

### Play on mobile

\* Mobile playback was tested in Android Chrome with **Desktop site** enabled. Initial setup requires a desktop browser. The native Sheets app is not supported; other mobile browsers have not been verified. Open your Sheet in your mobile browser with **Desktop site** enabled. Launch a game, open the emulator's three-line menu, and select **Fullscreen** to play with on-screen touch controls.

### Save your progress

For supported games stored in Drive, select **Save State** or **Save & return** and wait for confirmation before closing the window. Select **Resume** from your library to restore the save. ArcadeSheet stores these saves inside its Arcade Games folder in your Google Drive.

For local games, use the emulator toolbar to export or import supported save files. Save compatibility varies by game and emulator. Drive saves are versioned; older saves are retained in the Arcade Games/Saves folder. Review that folder in Drive if you need to manage storage. You can retain or delete older copies yourself; ArcadeSheet never automatically deletes your progress. If a newer save is made on another device while you play, return to the library and Resume it before saving again.

### Game compatibility

- **File sizes:** Drive uploads currently support ROMs up to 16 MiB. Larger files can be played locally, with optional private Drive links. Browser memory and emulator limits still apply.
- **Classic arcade:** Use compatible ROM-set ZIP files with their original filenames. If ArcadeSheet cannot detect the system, select Arcade manually. FinalBurn Neo and MAME 2003 Plus are available as alternatives for supported games. Their save states are not interchangeable.
- **PlayStation:** Single-disc compatibility varies by game and format. Some games require a BIOS you have the right to use. A homebrew test disc was verified; full-size and multi-disc games have not been comprehensively tested.

See [release verification](RELEASE-QA.md) for tested systems, controls, and known limitations.

## Permissions and privacy

ArcadeSheet runs in your own Google account. The script requests four permissions:

- Access to the current spreadsheet only.
- Permission to display the arcade window inside Sheets.
- Access to specific Google Drive files authorized for ArcadeSheet (`drive.file`), not your entire Drive.
- Permission to make external requests when needed to read authorized files and load supported resources.

There is no separate ArcadeSheet server storing your games. Emulation runs in your browser, and files you choose to save to Drive stay in your Google account.

The browser emulator loads executable code and core files from EmulatorJS's versioned CDN. The main engine is pinned to 4.2.3; the external runtime is a dependency you must trust. Online cover art is off by default. If enabled in Settings, game filenames/titles are sent to the Libretro image host to find matching covers. Browser-cached games and uploaded background images are stored locally. **Clear browser copies** in Settings removes both local and Drive ROM caches for this browser and clears the current session's in-memory game copies. It does not delete your Drive games or saves. Close other ArcadeSheet windows first. Controller preferences are stored separately from game saves. Planner entries are stored with the spreadsheet; editors of the same Sheet may be able to access them.

Keep your personal game library, Drive folders, and save files private. Share this repository instead of your own spreadsheet. No private Sheet, game files, commercial cover art, BIOS files, or personal saves are distributed here.

## Credits

- [EmulatorJS](https://github.com/EmulatorJS/EmulatorJS), GPL-3.0: the browser emulator, pinned to version 4.2.3 for the main player.
- [Libretro](https://www.libretro.com/) and the authors of its emulator cores. Individual core licenses vary.
- [Libretro thumbnails](https://github.com/libretro-thumbnails/libretro-thumbnails): optional online cover art. Images remain the property of their respective rights holders.
- [Mupen64Plus test cartridge](https://github.com/mupen64plus/mupen64plus-rom): optional diagnostic ROM.
- [Tecto](https://github.com/TheShaders/Tecto): gameplay screenshot courtesy of Team Tecto, copyright 2020 TheShaders, [MIT license](licenses/Tecto-MIT.txt). The game itself is not included.
- ArcadeSheet interface and Apps Script integration: ReputableUnicorn.

ArcadeSheet is not affiliated with Google, Nintendo, Sega, Sony, or any game publisher.

## License

The original ArcadeSheet code is copyright (C) 2026 ReputableUnicorn and licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).

ArcadeSheet is distributed free of charge. Certain optional emulator cores have their own non-commercial restrictions. Those restrictions apply separately from the ArcadeSheet source license. See [third-party notices](THIRD-PARTY-NOTICES.md) for licenses and attribution.
