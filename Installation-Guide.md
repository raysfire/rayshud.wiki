### HOW TO INSTALL RAYSHUD:

1. Download the latest version by clicking [here](https://github.com/raysfire/rayshud/archive/master.zip), this will download `rayshud-master.zip`
2. Navigate to `C:\Program Files (x86)\Steam\SteamApps\common\Team Fortress 2\tf\custom`
   * The directory may be different if you've specifically installed Team Fortress 2 elsewhere
3. Extract the contents of `rayshud-master.zip` into the `custom` folder.
4. Ensure that the final file structure resembles the following:
```
tf
└── custom
    └── rayshud
        ├── customizations
        ├── materials
        ├── resource
        ├── scripts
        ├── sound
        ├── README.md
        └── info.vdf
```

________

### HOW TO INSTALL CROSSHAIRS:

1. Navigate to `C:\Program Files (x86)\Steam\SteamApps\common\Team Fortress 2\tf\custom\rayshud\scripts`
2. Open the file `hudlayout.res` - it's recommended to use [Notepad++](https://notepad-plus-plus.org) for this and future hud edits you might make
3. Find the crosshair node you want to try and change the `visible` and `enabled` values from 0 to 1
4. Start TF2, but if you did the edit while TF2 was already running, simply type `hud_reloadscheme` into console

For more information, check out the [TeamFortress.tv Thread](http://teamfortress.tv/forum/thread/981-rayshud/3)

________

### HOW TO INSTALL FOR MACINTOSH:

If you have a MAC, remove the existing clientscheme.res file in the `rayshud/resources` folder and rename the file clientscheme_mac to clientscheme. If you don't do this, the in-game font will not render properly, or maybe still won't.

________

### HELP/SUPPORT

If you've found a bug, need help or have a suggestion - either [open a support ticket here on GitHub](https://github.com/raysfire/rayshud/issues/new) or [make a post on the Steam Group](https://steamcommunity.com/groups/rayshud).