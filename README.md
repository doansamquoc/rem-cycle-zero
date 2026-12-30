# REM Cycle: Zero

Pixel-art roguelike · 2.5D side-scrolling action · **Pre-alpha**

Step behind cover, move into the foreground, then turn to face the other side of the room.
This early playtest lets you try movement, camera tracking and attack animations in a single room.
Enemies, damage and full roguelike runs are still in development.

## Download the playtest

<!-- downloads -->
The first public build is in preparation. Windows and Linux downloads will appear here.
<!-- /downloads -->

[What's changed](CHANGELOG.md) · [Terms of use](LICENSE.txt)

## How to play

| Action | Keyboard |
| --- | --- |
| Move left or right | A / D or ← / → |
| Move into or out of the background | W / S or ↑ / ↓ |
| Attack | J |
| Dash | Space |
| Toggle Attack Echo | 1 |
| Pause / Settings menu | Esc |

Hold two directions to move diagonally. A horizontal reversal plays a short turn.
Attacking locks movement until the swing finishes. Open the **Menu** (`Esc`) to rebind
keys, toggle fullscreen, or adjust camera zoom and smoothing.

## Installation

Choose the archive for your system under **Releases → Assets**.
GitHub's automatic **Source code** archives contain the public documentation.

- **Windows x64:** Extract the ZIP, then open `REMCycleZero.exe`.
- **Linux x64:** Extract the `.tar.gz`, open a terminal in the extracted folder and run
  `./REMCycleZero.x86_64`. If necessary, run `chmod +x REMCycleZero.x86_64` first.

Keep `REMCycleZero.pck` next to the executable. You can compare the archive's SHA-256
digest with `SHA256SUMS.txt` on the same release before extracting it.

## Feedback

Use **Issues** to report a bug or suggest a feature. For bugs, include the build version,
your operating system and the steps that led to the problem.
Please remove personal information from screenshots and logs before posting.

Built with [Godot Engine](https://godotengine.org/).