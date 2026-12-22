# Link's Wardrobe

Customize Link in the Ocarina of Time remake using a dedicated in-game Wardrobe pause-menu page. Choose a gear item and a material part, edit its RGB channels independently, and inspect the actual game model in the preview.

## Features

- 151 mapped independent material/color controls.
- Native Wardrobe pause menu with controller-friendly browsing and RGB editing.
- Isolated equipment previews, including two-axis rotation; tunic previews display Link wearing the selected tunic without changing gameplay equipment.
- Applied palette persistence; cancel restores the last applied color. Some materials refresh when reloading a save or entering a new area.
- This release is Wardrobe only, with no unrelated gameplay modifications.

## Downloads and compatibility

Use the **Releases** page and choose the ZIP for your platform. Both installers require your own supported game files and reconstruct game-dependent resources locally.

| Edition | Tested | Requirements |
| --- | --- | --- |
| Nintendo Switch 2 | Stock Fritchii 6.5 on Windows; physical console and other emulators unverified | OoT remake 1.1.1; your own supported decrypted NUP; Python 3.11+ with zstandard |
| Longshot | Stock Longshot 4.2.0, isolated test profile | Working stock profile, supported 1.1.1 NUP, Python 3.11+ with Tk and zstandard |

Both target game build `E0F3CCFAF50065AE4EA01EB5AEB13B1A45DA3348`. These are preview release candidates, not a promise of compatibility with every host or a visually verified test of every individual material. Follow the README inside the platform ZIP for setup, controls, conflicts, updates and recovery.

## Installation overview

1. Close the game and launcher. Extract the appropriate ZIP to a writable location.
2. Run `Install Wardrobe.cmd` and select your own matching game and existing profile/mod destination.
3. Allow the installer to generate the local resources and approve the native mod when requested. Restart through the supported launcher. Longshot installs supply a `Play Wardrobe.cmd` in the work folder.
4. In Zelda, open the pause menu and select Wardrobe. Some resources require a zone or save reload to reflect applied colors.

## Development and credits

Created by Zombie. This project was developed with extensive AI coding and debugging assistance. I directed the feature design, menu layout, controller workflow, testing, and revisions. KaeGae Core is credited and its MIT license is included in the installer packages.

Unofficial fan mod; not affiliated with Nintendo. No game ROM, keys, personal saves or standalone stock game resources are included. Players must supply their own legally obtained game.