# BeanBros

A chaotic multiplayer bean party game: up to 8 players race, dodge and push each other around random mini-game maps.

This repository only hosts the **game installers**. Download the one for your system from the
[latest release](https://github.com/phonglv-dn/bean-bros-releases/releases/latest).

| System | File | Needs |
|---|---|---|
| Linux | `BeanBros-Linux-x86_64.tar.gz` | 64-bit (x86_64), graphics driver with Vulkan support (usual Ubuntu drivers have it) |
| Windows | `BeanBros-Setup.exe` | Windows 10 or 11, 64-bit |
| macOS | `BeanBros.dmg` | macOS 11 or newer, Apple Silicon or Intel |

## Install

### Linux

1. Download `BeanBros-Linux-x86_64.tar.gz` and extract it (right-click > Extract Here).
2. Open the extracted `BeanBros-Linux` folder, right-click an empty spot > **Open in Terminal**, then run:

   ```
   sh install.sh
   ```

3. In the wizard: **Next**, choose a folder (the default `~/Games/BeanBros` is fine), **Install**, **Finish**.
4. Start the game from your application menu or the desktop shortcut.
   If the desktop icon shows as a plain file, right-click it > **Allow Launching**.

Uninstall: right-click BeanBros in the application menu > **Uninstall BeanBros**, or run `sh ~/Games/BeanBros/uninstall.sh`.

### Windows

1. Download and run `BeanBros-Setup.exe`.
2. Windows may show "Windows protected your PC" because the installer is not signed.
   Click **More info**, then **Run anyway**.
3. In the wizard: **Next**, choose a folder, tick **Desktop shortcut**, **Install**, **Finish**.
4. Start the game from the desktop icon or the Start menu.

Uninstall: Settings > Apps > BeanBros > Uninstall.

### macOS

1. Open `BeanBros.dmg` and drag **BeanBros** onto the **Applications** folder.
2. Open Applications and double-click BeanBros. The app is not signed with an Apple developer
   certificate, so macOS blocks the first launch. Do this once:
   - Click **Done** (not Move to Trash), open **System Settings > Privacy & Security**, scroll down,
     click **Open Anyway** next to BeanBros, then confirm.
   - Or run this once in Terminal: `xattr -cr /Applications/BeanBros.app`

Uninstall: drag BeanBros from Applications to the Trash.

## Play

1. Type your name.
2. **Create room** gives you a 4-letter room code. Send it to your friends.
   Or type a friend's code and press **Join room**.
3. In the room everyone presses **Ready!**. The room owner presses **Start!** once at least two
   players are in and every guest is ready. The map is picked at random.
4. The owner can kick players. If the owner leaves, the room closes.

Controls are shown on screen during a match. **Backspace** opens the in-game menu, **Esc** frees the
mouse, **M** turns the music on or off. The top right shows your FPS and ping to the room.

The game server sleeps when nobody uses it, so the **first** Create room or Join room after a quiet
period can take up to a minute. Wait for it, or press the button again.

## Update

You do not need to download the installer again.

1. In the main menu, open **Update**. The game checks for a new version.
   When one exists the button already reads `Update (v0.x.y)`.
2. Read the short release notes, then press **Download and install**.
   - **Linux:** the game replaces itself and restarts.
   - **Windows:** the setup wizard opens and the game closes. Follow the wizard; it reuses your folder.
   - **macOS:** a disk image opens. Quit the game, then drag BeanBros onto Applications and choose Replace.

Some updates are **required**: if the server needs a newer version than yours, creating or joining a
room opens the Update window and asks you to update first. Small updates are optional.

## Troubleshooting

- **The game does not start on Linux:** make sure your graphics driver supports Vulkan
  (`vulkaninfo | head` should print information). Start it from a terminal
  (`~/Games/BeanBros/BeanBros.x86_64`) and send the text it prints.
- **"Cannot reach the server":** check your internet connection and try again in a minute.
- **"All rooms are busy":** the server runs a few rooms at a time. Try again in a few minutes.
- **The update fails on Linux:** install the game in a folder you own (the default `~/Games/BeanBros`
  is fine), or download the new archive and run the installer again over the old folder.
