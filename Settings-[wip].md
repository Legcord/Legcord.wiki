# FAQ

## How do I access settings?
There are 3 methods of accessing settings:
1. Through the sidebar in Discord settings     
![obraz](https://github.com/ArmCord/ArmCord/assets/37928912/63afc869-963a-4680-90d5-85967552b737)
2. By clicking on ArmCord Version in Discord settings    
![obraz](https://github.com/ArmCord/ArmCord/assets/37928912/bcf8284c-2905-4752-9b1b-577987a50d4f)
3. By right clicking the tray icon    
![obraz](https://github.com/ArmCord/ArmCord/assets/37928912/dd1263f6-02d4-4aac-84df-ddf4c75314be)

## Where are ArmCord config/settings located?
Files:   
**settings.json** - includes all user-set settings, [default values](https://github.com/ArmCord/ArmCord/blob/dev/src/utils.ts#L41C2-L63C2)   
**window.json** - includes AC window last position and size   
**lang.json** - holds your Discord language, refreshed on every client start    

Paths:   
Easiest way to get to the storage folder is by going into settings and scrolling until you see `Open storage folder` option.
Here's where they usually are:    
**Windows:** `%appdata%\ArmCord\storage`
**Linux:** `~/.config/ArmCord/storage`
**macOS:** `~/Library/Application Support/ArmCord`

# Settings
## ArmCord theme
**Desc:** ArmCord themes manage apps behaviour and looks.      
Default (may difer from OS to OS):    
![obraz](https://github.com/ArmCord/ArmCord/assets/37928912/ed0ec041-d2a1-44fb-8180-1d979e93ec45)    
Native:    
![](https://www.armcord.xyz/screenshots/vista.png)   
Transparency (Win11 22H2+ only):    
![](https://www.armcord.xyz/transparency.jpg)    
## ArmCord CSP
**Desc:** ArmCord CSP is our system that manages loading custom content loading into the Discord app. Stuff like client mods and themes depend on it. Disable if you want to get rid of mods and custom styles.    
This setting disables [CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP), which Discord uses to block 3rd party scripts/css to be embedded on their website. While using ArmCord it's recommended to have the setting on as it fixes tons of bugs and quirks.