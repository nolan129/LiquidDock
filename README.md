# LiquidDock

A light macOS-style glass dock for Windows 11 that can take the place of the taskbar, with your Claude and Codex usage and the PC's CPU, RAM and GPU on it.

## Install

1. Download `LiquidDock-Setup.exe` from the [latest release](https://github.com/nolan129/LiquidDock/releases/latest) and open it. No administrator is needed.
2. The dock first lies over Windows' taskbar and changes nothing. To use it instead: right-click the dock, **Settings**, **Taskbar**, **Use LiquidDock's taskbar**.
3. If LiquidDock quits or crashes, Windows' taskbar comes back by itself.

The program isn't signed with a paid certificate, so Windows SmartScreen may warn at the first start: **More info**, **Run anyway**.

`LiquidDock-win-x64.zip` is the same app without a setup: unpack it to a folder of its own and start `LiquidDock.exe`.

## Updates

LiquidDock looks at this page's releases every hour. When there is a newer one it asks first, and installs it only when you say so. Every update is checked against the project's own signature. Switch it off in **Settings**, **General**, **Look for updates**.

## Usage

- **Claude** is read with Claude Code's sign-in on this PC, which is never changed. Without it, sign in to claude.ai from the usage panel; that needs the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) and WebView2.
- **Codex** needs the Codex CLI, signed in with `codex login`.
- **Several accounts** of one service are shown side by side, each with its own ring and its own part in the panel. LiquidDock finds sign-ins in `.claude*` and `.codex*` folders in your user folder, and the Claude folder OpenCode's settings name (`configDir`). Hide one, or add another folder, in **Settings**, **Usage**, **Accounts**. A second account's sign-in is only read, never renewed: when it runs out, the last numbers stay until you use that account again.

Settings and tokens stay on your PC, in `data` next to the program.

## Credits

Built on [PixelPerch](https://github.com/Rover1218/PixelPerch) 1.4.0 by Rover1218, MIT licence. LiquidDock is a separate project; please report its problems here, not there.
