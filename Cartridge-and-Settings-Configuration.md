# PCart Config File

A PCart config file should be named `cartridge.ini` and exist at the top-level of the device filesystem. Below is the expected config layout.

```
[cartridge]
name = "cartridge name"     ; Whatever you want to name it
target = "application.exe"  ; The file or folder you would like it to open on when loaded
args = ""                   ; Any arguments needed for a command-line launch. Leave blank if none
type = ""                   ; "music", "video", or "exe" by default. Anything else must be added
                                 to the list of custom options in the settings menu
```

## Argument Keywords

You can use the placeholder keywords in the `args =` line of your config files:
- `$CARTDIR` resolves to the absolute filepath of the cartridge directory. All filepaths in `args` must be absolute paths.
  - ex: `args = -f "$CARTDIR/path_to/file.rom"`
- `$HOME` resolves to the absolute filepath of your user home directory on your operating system.
  - ex: `args = "$HOME/path/to/emulator.exe"`

# PCartLoader Settings.json File

The application launcher settings for PCartLoader are defined by the configuration file present at `~/.local/share/PCartLoader/settings.json` on Linux, and `%LOCALAPPDATA%\Programs\PCartLoader\settings.json` on Windows. This file can be manually edited as demonstrated in the examples below, however the best practice is to use the Settings menu in PCartLoader to make these changes in order to avoid errors.

Below is the current json schema for `settings.json`:
```
{
  "app_links": {
    "video": "/path/to/video/player",
    "music": "/path/to/music/player",
    "custom": {
    }
  }
}
```

PCartLoader will use the app_links to launch any target whose type is not "exe". All "exe" targets are treated as standalone executables. This is ideal for portable applications or scripts.

# Examples

## 1. Exe type

For instance, you could have the following cartridge.ini, which tells PCartLoader to launch `openMSX.AppImage` as a standalone application:
```
[cartridge]
name = openMSX
target = content/openMSX.AppImage
args =                    
type = exe 
```

## 2. Scripts

But if you wanted to use a shell script to launch a specific rom in the emulator:
```
[cartridge]
name = OpenMSX
target = msx.sh
args = -cart "$CARTDIR/OpenMSX/roms/msx2/1942 (Japan).zip"
type = exe
```

`msx.sh` would look something like this (maybe your script will be more complex):
```
#!/bin/bash
cd $(dirname "$0")
./OpenMSX/openMSX-21.0-anylinux-x86_64.appimage "$@"
```

## 3. Videos folder

What if you had a cartridge containing a folder of mp4 videos?:
```
[cartridge]
name = movies
target = moviesfolder
args =                   
type = video
```
You would then need to make sure the "video" app_link is set in your settings.json, either by manually editing the file, or by right-clicking the system tray icon and opening the settings menu. A video app_link for VLC might look like this:
```
{
  "app_links": {
    "video": "flatpak run org.videolan.VLC",
    "music": "",
    "custom": {
    }
  }
}
```

## 4. Custom types

You can also set up custom cartridge types to load cartridges with locally-installed software:
```
{
  "app_links": {
    "video": "",
    "music": "",
    "custom": {
      "nes": "flatpak run ca._0ldsk00l.Nestopia"
    }
  }
}
```

And use that emulator to launch a game from the cartridge like this:
```
[cartridge]
name = The Legend of Zelda
target = Legend of Zelda, The.nes
args =                   
type = nes
```
---

Another example, you could use a frontend like Emulation Station to load rom folders:
```
{
  "app_links": {
    "video": "",
    "music": "",
    "custom": {
      "nes": "flatpak run ca._0ldsk00l.Nestopia",
      "es-de": "/home/user/.local/bin/ES-DE_x64.AppImage"
    }
  }
}
```

For this example, we want to tell ES-DE where the "home" folder is (the cartridge). It will then look for a `roms` folder inside there. Only custom app_links allow you to leave the target field blank:
```[cartridge]
name = Playstation
target =
args = --home "$CARTDIR"
type = es-de
```

## 5. Multi-platform Cartridge

For those who want to configure a cartridge to run on both Windows and Linux, you can select the multi-platform option in the Config Editor. This will allow you to create config files with two sections; `[linux]` and `[windows]`. These have the exact same options and rules as the standard single-platform cartridge configs. This feature was added in PCartLoader v1.6.0. 

This is useful if: you have two copies of an application, one built for Linux and another for Windows; or if your target application takes different command-line arguments on Linux vs Windows.
```
[linux]
name = Application
target = path/to/application.bin
args = 
type = exe

[windows]
name = Application
target = path/to/application.exe
args = 
type = exe
```