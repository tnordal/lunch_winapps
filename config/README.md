# winapp quick how-to

## What it is
`winapp` launches Windows apps from WSL using a simple config file.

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

## Notes
- Use Windows paths in `apps.conf`.
- If `winapp` is not found, ensure `~/bin` is in your PATH.
- Make files in bin executable (chmod +x)
