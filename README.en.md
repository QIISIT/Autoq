<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/images/logo-light.png">
  <img alt="AutoQ" src="docs/images/logo-light.png" width="248">
</picture>

<h1>Auto clicker for Windows, Linux and macOS</h1>

**AutoQ** repeats mouse clicks and keystrokes in the game window you choose.<br>
Save separate macros and set a launch hotkey for each game.

**[Download](https://github.com/QIISIT/Autoq/releases/latest)** · [Quick start](#quick-start) · [FAQ](#faq) · [Русский](README.md)

</div>

![AutoQ in English with a left click followed by the F key in “In turn” mode](docs/images/screenshot-en.png)

## Download

[![Latest release](https://img.shields.io/github/v/release/QIISIT/Autoq?label=release&color=e8453c)](https://github.com/QIISIT/Autoq/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/QIISIT/Autoq/total?label=downloads&color=2ea043)](https://github.com/QIISIT/Autoq/releases)
[![License](https://img.shields.io/badge/license-PolyForm%20NC%201.0-8957e5)](LICENSE.md)

Open **Assets** in the [latest release](https://github.com/QIISIT/Autoq/releases/latest) and match the end of the file name to your platform.

| Platform | Installation |
| --- | --- |
| **Windows 10/11** | Run the installer ending in `Windows-Setup.exe`. For the portable version, extract `Windows-Portable.zip` and run `AutoQ.exe`. |
| **Linux** | Follow the [Linux build instructions](docs/DEVELOPMENT.md#linux) to build from source. AutoQ supports X11 and games running through XWayland. |
| **macOS 12+** | Open the file ending in `macOS.dmg` and drag AutoQ to Applications. The same build works on Apple Silicon and Intel. Grant Accessibility access on first launch. |

## Quick start

Try the macro shown above. AutoQ alternates between a left mouse click and the <kbd>F</kbd> key.

1. Click **Add game** and select Genshin Impact. For games outside the list, use **Custom game**.
2. Choose the **Skip dialogue (LMB → F)** preset or add both actions in **In turn** mode. Under **Speed**, set a repeat interval such as 100 ms.
3. Under **Launch**, choose **On / off** and assign a hotkey such as <kbd>F6</kbd>.
4. Enable **Game window**, click **Pick window** and switch to the game before the countdown ends. Press the hotkey to start the macro. Press it again to stop.

To reuse this setup, click **Save** under **Profile**.

## More options

- **Actions.** Press keys together, hold a button or build a sequence with pauses. Use **Steps** to control key presses and releases separately.
- **Groups.** Hold <kbd>Ctrl</kbd>, select action cards and click **Make group**. Set a repeat count and the delay between repeats.
- **Profiles.** Switch macros with a hotkey in the game or export a profile to share it.
- **CPS overlay.** See clicks per second, a running count and a graph over your game.
- **Appearance.** Choose Studio, Glass or Terminal and arrange the cards separately for each game.

## FAQ

<details>
<summary><strong>How do I limit clicks to one game?</strong></summary>

Enable **Game window** and pick a window. AutoQ waits until you select one before sending clicks. Pick it again after restarting the game.

</details>

<details>
<summary><strong>Can I run a macro only while holding a key?</strong></summary>

Choose **While held** under **Launch**. Hold the hotkey to run the macro and release it to stop.

</details>

<details>
<summary><strong>Can I run AutoQ without installing it?</strong></summary>

On Windows, extract the Portable ZIP. Your settings and profiles are stored in the `AutoQ-data` folder next to `AutoQ.exe`.

</details>

<details>
<summary><strong>Does AutoQ work on Wayland?</strong></summary>

Yes, if the game runs through XWayland. Both clicks and the global hotkey work in that setup.

</details>

## Development and license

AutoQ is built with C++ and Qt 6. [Build and test](docs/DEVELOPMENT.md) · [Report an issue](https://github.com/QIISIT/Autoq/issues)

© 2026 Qisit. The [PolyForm Noncommercial 1.0.0 license](LICENSE.md) allows noncommercial use, modification and sharing. Commercial use requires separate permission from the author. [Qt and font licenses](THIRD-PARTY.md).
