## What do I need?
* nodejs
* pnpm
* rust toolchain
* some code/text editor
## How to start?
Run following commands to set everything up:
```sh
git clone https://github.com/ArmCord/ArmCord.git
cd ArmCord
pnpm i
pnpm start
```
After this ArmCord should start normally. Just so you know ArmCord in development mode has different path for config, for example:
 * stable Linux: `~/.config/ArmCord/storage/`
 * dev Linux: `~/.config/Electron/storage/`
So there's no chance of you messing up your actual configuration during development.
## Code structure
```
assets --> assets used in actual app and translations
build --> assets used by electron-builder for packaging
dist --> packaged builds
ts-out --> typescript output
src --|
      |
      | arrpc --> arRPC source code, forked for internal use
      | content --> static html/css/js served inside of the app
      | extensions --> modules managing expansion of ArmCord, for example chrome extension loading or CSP remover
      | preload --> electron preload, holds the titlebar, mods loading, contextBridge api, and more (this can access DOM)
      | settings --> holds settings which is separated into a different window
      | ipc.ts --> holds all ipc calls
      | main.ts --> main core of the app, the app starts from here
      | menu.ts --> holds window state manager, and alt menu
      | tray.ts --> manages the tray and icons for it
      | utils.ts --> most important file in the codebase linking everything together, generally used for storing functions that are used everywhere repeatedly 
      | window.ts --> manages main window that actually runs Discord, and invite window
```
TODO