# ArcadeSheet v1.0 test report

**Test period:** December 23–25, 2026

**Platform:** Google Sheets in a desktop browser (Chrome)

## Console compatibility

The following systems were tested with compatible diagnostic or homebrew software.

| System | Verification | Result |
| --- | --- | --- |
| Nintendo 64 | Gameplay and cloud save-state restoration | Pass |
| NES / Famicom | Diagnostic playback, input, and Drive save-state restoration | Pass |
| Super Nintendo | Controller diagnostic playback | Pass |
| Game Boy | DMG Acid2 display diagnostic | Pass |
| Game Boy Color | Color display diagnostic | Pass |
| Game Boy Advance | Homebrew Pong playback and paddle input | Pass |
| Sega Genesis | Homebrew Pong playback and paddle input | Pass |
| PlayStation | 240p Test Suite playback and menu input | Pass |
| Classic arcade | Compatible ROM set playback with MAME 2003 Plus | Pass |

Results apply to the tested software and emulator configurations, not every title within each system. The arcade fixture required MAME 2003 Plus; the tested save-state shortcut was not supported for that fixture.

## Functional verification

| Test area | Acceptance criteria | Result |
| --- | --- | --- |
| Fresh installation | Code-only install and authorization in two separate Google accounts; Home, Library, and Settings generated | Pass |
| Initial library | No personal game data present in a new installation | Pass |
| Drive storage | Supported game files stored and loaded in separate private Drive folders | Pass |
| Drive save states | A saved NES game state restored after refreshing and selecting Resume in both accounts | Pass |
| Nintendo 64 game progress | Supported Drive game resumes from a previously saved state | Pass |
| SFW Mode | Saved tasks and notes are visible immediately when the planner opens | Pass |
| Planner editing | Nine regression cases covering loading, editing, reopening, navigation, and recovery | 9 passed |
| Keyboard mapping | Custom mappings persist across games for the same console; reset restores defaults | Pass |
| Gamepad input | Physical gamepad gameplay confirmed on a desktop computer | Pass |
| Mobile touch controls | Android Chrome in Desktop site mode, fullscreen gameplay with on-screen controls | Pass |
| Gamepad preferences | Xbox 360 controller assignment and custom mappings persist across reopening | Pass |
| Input profiles | Console-specific preferences, reset, device reconnection, and invalid profile handling | Pass |
| One-click Play and Resume | Local playback and restored Drive sessions start without an extra Start Game action | Pass |
| Automatic startup | Explicit opt-in and installable On open trigger; automatic opening confirmed on three refreshes in the second account; manual menu available when switched off | Pass |
| Browser ROM cache | Clear local and Drive ROM caches; verified fresh Drive download, restore and subsequent save in Chrome; partial failures tested with fixtures | Pass |
| Concurrent cloud save protection | Stale state and battery versions rejected in fixtures; valid state save and restore verified in the second account | Pass |
| Online cover art | Off by default for new installs; optional setting and persistence verified | Pass |
| Setup branding and compatibility | Fresh and previous setup labels covered by fixtures; renamed Arcade > Play callback and existing Drive save restored in live second-account QA | Pass |

**Scope:** Console, controller, and Android tests covered earlier v1.0 release candidates. The final audit build was installed and exercised on the second-account NES diagnostic, including automatic startup, cache clearing, cloud save/restore, and SFW Mode.

## Known limitations

- Game, controller, and save-state compatibility varies by system, emulator, browser, and hardware.
- Nintendo 64 offers resolution presets up to 4K; no frame-rate benchmark is claimed.
- Drive uploads support ROM files up to 16 MiB. Local playback of larger files depends on browser memory and emulator support.
- Cloud save support has not been verified for every system. Drive saves retain earlier versions; users can manage older copies in Drive.
- The version-pinned external emulator runtime remains a dependency; cryptographic integrity pinning of all engine and core downloads has not been implemented.
- Full-size PlayStation discs, multi-disc games, and BIOS configurations have not been comprehensively tested.

See the [README](README.md) for requirements and supported features, and [third-party notices](THIRD-PARTY-NOTICES.md) for licenses and attribution.
