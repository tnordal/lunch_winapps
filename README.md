# lunch_winapps

Small helpers to launch Windows apps from WSL.

## What it is
`winapp` launches Windows apps from WSL using a simple config file.

## Prereqs
- WSL with Windows interop enabled (able to run `cmd.exe` from WSL).
- Windows app installed on the host with a known `.exe` or `.lnk` path.

## Use it
List available apps:
```
winapp --list
```

Launch an app:
```
winapp excel
winapp solidworks
winapp obsidian
```

Convenience commands:
```
open-excel
open-solidworks
open-obsidian
```

## Add more apps
Edit `~/.config/winapp/apps.conf` and add a line:
```
name|C:\Path\To\App.exe
```

Example:
```
excel|C:\Program Files\Microsoft Office\root\Office16\EXCEL.EXE
obsidian|C:\Users\YourName\AppData\Local\Programs\Obsidian\Obsidian.exe
solidworks|C:\Users\Public\Desktop\SOLIDWORKS Design.lnk
```

## Install
1) Copy scripts to a bin directory on your PATH:
```
mkdir -p ~/bin
cp ./bin/* ~/bin/
chmod +x ~/bin/*
```

2) Copy the example config and edit paths:
```
mkdir -p ~/.config/winapp
cp ./config/apps.conf ~/.config/winapp/apps.conf
```

## Notes
- Use Windows paths in `apps.conf`.
- If `winapp` is not found, ensure `~/bin` is in your PATH.
- Make files in bin executable (chmod +x).

## Troubleshooting
- `cmd.exe: command not found`: Windows interop is disabled. Enable it in `/etc/wsl.conf` and restart WSL.
- `Config not found`: Ensure `~/.config/winapp/apps.conf` exists and is readable.
- `Unknown app`: The app name is missing or commented out in `apps.conf`.
- App does not launch: Verify the Windows path is correct; use a `.lnk` if the install path is complex.

Interop example (`/etc/wsl.conf`):
```
[interop]
enabled=true
appendWindowsPath=true
```
