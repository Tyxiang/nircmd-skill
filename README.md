# nircmd-skill

A complete skill reference for [nircmd.exe](https://www.nirsoft.net/utils/nircmd.html) — a powerful Windows command-line utility by NirSoft.

## Features

Control your Windows system from the command line:

| Category | Description |
|---|---|
| **Volume** | Set, adjust, mute system/app audio |
| **Screenshot** | Capture windows, regions, or full desktop |
| **Display** | Change resolution, brightness, monitor power |
| **System** | Shutdown, standby, restart explorer |
| **Process** | Launch, kill, suspend, set priority |
| **Window** | Move, resize, hide, minimize, set transparency |
| **Clipboard** | Read, write, save, load clipboard content |
| **Registry** | Create, delete, modify registry keys/values |
| **File** | Create shortcuts, set timestamps, secure delete |
| **Dialog** | Show info boxes, tray balloons, query dialogs |
| **Script** | Loop, wait, remote execution, script files |

## Usage

```powershell
.\nircmd.exe <command> [parameters]
```

Examples:

```powershell
# Set system volume to 50%
.\nircmd.exe setsysvolume 32768

# Screenshot active window
.\nircmd.exe savescreenshot "screenshot.png"

# Mute system audio
.\nircmd.exe mutesysvolume 1

# Show info dialog
.\nircmd.exe infobox "Hello World" "Test"

# Restart Explorer
.\nircmd.exe restartexplorer
```

## Quick Reference

### Volume Control

```
setsysvolume <0-65535>          # Set master volume
changesysvolume <+-value>       # Adjust volume up/down
mutesysvolume <0/1/2>           # Unmute / Mute / Toggle
setappvolume <process> <0-1>    # Set per-app volume
```

### Screenshots

```
savescreenshot <filename>       # Active window
savescreenshot <x> <y> <w> <h> <f>  # Region
savescreenshotfull <filename>   # Full desktop
savescreenshotwin <title> <f>   # Specific window
```

### Display

```
setdisplay <w> <h> <depth>      # Resolution & color depth
setbrightness <0-100>           # Brightness
monitor <on/off>                # Monitor power
```

### System

```
exitwin <shutdown/reboot/logoff>
standby / hibernate / lockws
restartexplorer / emptybin
```

### Process

```
exec <show/hide> <file> [args]  # Run program
killprocess <name>              # Force kill
elevate <command>               # Run as admin
runassystem <file>              # Run as SYSTEM
```

### Window

```
win <action> <title>            # Action: show/hide/min/max/close/move/center/trans/flash
```

### Clipboard

```
clipboard set <text>            # Set text
clipboard save <file>           # Save to file
clipboard load <file>           # Load from file
```

### Registry

```
regsetval <type> <root> <key> <name> <value>
regdelval <root> <key> <name>
regdelkey <root> <key>
```

### Scripting

```
loop <count> <delay ms> <cmd>   # Repeat command
wait <ms>                       # Pause
script <file>                   # Run script file
```

## Variables

Dynamic values can be embedded in commands:

| Variable | Description |
|---|---|
| `~$folder.desktop$` | User desktop path |
| `~$folder.mydocuments$` | My Documents path |
| `~$folder.localappdata$` | Local AppData path |
| `~$folder.nircmd$` | nircmd.exe directory |
| `~$clipboard$` | Clipboard text content |
| `~$currdate$` | Current date |
| `~$currtime$` | Current time |

Date/time formatting: `~$currdate.MM_dd_yyyy$` → `03_31_2026`

## Examples

```powershell
# Loop: take screenshots every minute (10 times)
.\nircmd.exe loop 10 60000 savescreenshot "c:\temp\scr~$currdate.MM_dd_yyyy$-~$currtime.HH_mm_ss$.png"

# Toggle mute shortcut on desktop
.\nircmd.exe cmdshortcut "~$folder.desktop$" "Toggle Mute" mutesysvolume 2

# Wait for process to end, then speak
.\nircmd.exe waitprocess firefox.exe speak text "Firefox was closed"

# Run RegEdit as SYSTEM
.\nircmd.exe elevatecmd runassystem c:\windows\regedit.exe
```

## Full Reference

See [SKILL.md](SKILL.md) for the complete command reference.

## License

nircmd.exe is freeware by [NirSoft](https://www.nirsoft.net/). See the [official website](https://www.nirsoft.net/utils/nircmd.html) for licensing details.
