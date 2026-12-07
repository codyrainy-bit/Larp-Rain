# Larp Rain

Built **larp-dilih 1.2.3** tester package with performance and visual fixes, including:

- upstream performance PRs (#1485, #2263, #868, #2416, #2267, #2112, #771, #2264, #2458, #1959)
- guide fixes 4, 8a, 9 and 12
- weather fix (PR #209)
- hair/BRDF LUT preservation (DelusionFix PR #347 / upstream #335)
- queue suspend/resume support
- x86-64-v3, fat LTO, AVX2, mimalloc

## Run

1. Run `configure.cmd` and point it at the folder containing `game_scarlett_master.exe`.
2. Start `series-x.cmd` for Xbox Series X mode, or `series-s.cmd` for Series S mode.
3. Or start `larp-launcher.exe`.

You need your own copy of the game. No game files are included.

## Package contents

- `larp-launcher.exe` — launcher
- `series-s.cmd` / `series-x.cmd` — console-profile launch scripts
- `configure.cmd` — sets the game folder
- `bin\` — `larp.exe`, runtime DLLs, DLSS/FSR/Streamline files and replacement shaders
- `options.ini`, `BUILD.txt`, `README.txt`, `HOW-TO-PLAY.txt`, `licenses\`

## Not included

- `cache\` — generated shader/streaming cache (rebuilds on first launch)
- `data\` — saves and per-user settings
- `game-dir.txt` — personal game path
- old backup executables and logs

## Build

`BUILD.txt` records the build. The runtime is GPL-3.0-or-later; see `LICENSE`, `SOURCE-OFFER.txt` and `licenses\`.

SHA-256 of `bin\larp.exe`:

`C0EC65F0A74A331CB4ED49AB8DC016CAFB2D17131307E002947C3DABC5051B7C`
