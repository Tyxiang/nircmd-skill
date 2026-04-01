---
name: nircmd
description: A Windows command-line tool for volume control, screenshots, image conversion, display control, system operations, processes and programs, window management, services, mouse and keyboard input, clipboard, registry, INI files, file operations, network dialing, dialogs and notifications, automation flow control, and other utility tasks.
homepage: https://www.nirsoft.net/utils/nircmd.html
metadata:
  { "nanobot": { "emoji": "🖥️", "requires": { "bins": ["nircmd.exe"] } } }
---

# nircmd

## Overview

nircmd is a Windows command-line utility that provides functionality for: volume control, screenshots, image conversion, display control, system operations, processes and programs, window management, service management, mouse and keyboard input, clipboard, registry, INI files, file operations, network/dial-up, dialogs and notifications, scripting and flow control, and miscellaneous utilities.

## Usage

```
nircmd.exe <command> [parameters]
```

Or use the console version (no popup windows):

```
nircmdc.exe <command> [parameters]
```

## Variable System

nircmd supports embedding dynamic values in commands:

### Folder Variables

| Variable                          | Description                        |
| --------------------------------- | ---------------------------------- |
| `~$folder.desktop$`               | Current user desktop               |
| `~$folder.common_desktop$`        | Public desktop                     |
| `~$folder.start_menu$`            | Start menu                         |
| `~$folder.programs$`              | Programs folder                    |
| `~$folder.common_programs$`       | Public programs folder             |
| `~$folder.programfiles$`          | Program Files directory            |
| `~$folder.common_programfiles$`   | Public Program Files directory     |
| `~$folder.favorites$`             | Favorites                          |
| `~$folder.mydocuments$`           | My Documents                       |
| `~$folder.localappdata$`          | Local AppData                      |
| `~$folder.nircmd$`                | Directory containing nircmd.exe    |

### System Variables

| Variable                | Description                        |
| ----------------------- | ---------------------------------- |
| `~$clipboard$`          | Clipboard text content             |
| `~$currdate$`           | Current date                       |
| `~$currtime$`           | Current time                       |
| `~$nircmd.exefile$`     | Full path to nircmd.exe            |

### Parameter Variables

| Variable            | Description                                               |
| ------------------- | --------------------------------------------------------- |
| `~$param.Name$`     | Prompts input dialog, replaces with user input as parameter |
| `~$fparam.N$`       | Nth line parameter read from paramsfile                   |

### Date/Time Formatting

```
~$currdate.MM_dd_yyyy$    → 03_15_2026
~$currtime.HH_mm_ss$      → 14_30_00
```

## Special Character Escapes

| Sequence | Meaning          |
| -------- | ---------------- |
| `~q`     | Double quote `"` |
| `~t`     | Tab              |
| `~n`     | Newline          |
| `~r`     | Carriage return  |
| `~$`     | Dollar sign `$`  |
| `~b`     | Backslash `\`    |
| `~p`     | Percent sign `%` |

## Command Reference

### Volume Control

- `setsysvolume <value> [mixer]` — Set system master volume absolute value (0~65535)
- `setsysvolume2 <value>` — Set system volume using alternative method
- `changesysvolume <value> [mixer]` — Relative volume adjustment (positive increase, negative decrease)
- `changesysvolume2 <value>` — Relative volume adjustment using alternative method
- `mutesysvolume <0/1/2> [mixer]` — Unmute(0), mute(1), or toggle(2) system master volume
- `setvolume <left> <right> [mixer]` — Set left and right channel volumes separately
- `setappvolume <process> <value>` — Set specific app volume absolute value (0.0~1.0 or percentage)
- `changeappvolume <process> <+-value>` — Relative volume adjustment for specific app
- `muteappvolume <process> <0/1>` — Unmute(0) or mute(1) specific app
- `mutesubunitvolume <0/1> [mixer] [component] [subunit]` — Mute/unmute specific mixer subunit
- `setsubunitvolumedb <value> [mixer] [component] [subunit]` — Set mixer subunit volume in dB
- `setdefaultsounddevice <device> [role]` — Set default audio playback/recording device
- `showsounddevices` — Show list of all available sound devices

### Screenshots

- `savescreenshot <filename>` — Capture active window and save as image
- `savescreenshot <x> <y> <width> <height> <filename>` — Capture specified rectangular region
- `savescreenshot *clipboard*` — Save screenshot to clipboard
- `savescreenshotfull <filename>` — Capture full desktop (including multi-monitor) and save
- `savescreenshotwin <handle/title> <filename>` — Capture specific window and save

### Image Conversion

- `convertimage <source> <dest> [quality]` — Convert image format (jpg/png/gif/bmp etc.)
- `convertimages <source folder> <dest ext> <dest folder>` — Batch convert all images in folder

### Display Control

- `monitor <on/off/lowpower/standby/async_on/async_off/async_low>` — Control monitor power state
- `screensaver` — Launch screensaver immediately
- `screensavertimeout <seconds>` — Set screensaver timeout in seconds
- `setbrightness <value> [display]` — Set display brightness absolute value (0~100)
- `changebrightness <value> [display]` — Relative display brightness adjustment
- `setdisplay <width> <height> <depth> [frequency] [monitor]` — Set resolution, color depth, and refresh rate
- `setprimarydisplay <display number>` — Set primary display
- `setcursor <cursor file> <cursor type>` — Replace system cursor with .cur/.ani file
- `setcursorwin <window title> <cursor file> <cursor type>` — Set cursor for specific window class

### System Operations

- `exitwin <logoff/reboot/shutdown/poweroff/...>` — Log off, restart, or shut down Windows
- `abortshutdown` — Abort an ongoing shutdown/restart
- `initshutdown <message> <seconds> <reboot/shutdown>` — Initialize timed shutdown with countdown
- `standby` — Enter standby (Sleep/S3) state
- `hibernate` — Enter hibernation state
- `lockws` — Lock workstation (show login screen)
- `emptybin` — Empty recycle bin
- `moverecyclebin <folder>` — Move recycle bin to specified folder
- `restartexplorer` — Restart Windows Explorer
- `shellrefresh` — Refresh desktop icons and folder windows
- `sysrefresh <env/policy/font/...>` — Refresh system settings (environment variables, group policy, fonts etc.)

### Processes and Programs

- `exec <show/hide/min/max> <filename> [params]` — Execute external program (control window display)
- `exec2 <show/hide> <wait/nowait> <filename> [params]` — Execute program with optional wait for exit
- `execmd <command>` — Execute command via `cmd.exe /c`
- `elevate <command> [params]` — Run command with administrator privileges
- `elevatecmd <command>` — Execute command via elevated cmd.exe
- `runas <domain\user> <password> <show> <filename> [params]` — Run program as specified user
- `runassystem <show> <filename> [params]` — Run program with SYSTEM account privileges
- `runinteractive <show> <filename> [params]` — Run program in current user interactive desktop session
- `runinteractivecmd <command>` — Execute command via cmd in interactive session
- `killprocess <title/exe>` — Force terminate specified process
- `closeprocess <title/exe>` — Send close message to process (graceful exit)
- `suspendprocess <name/id>` — Suspend all threads of specified process
- `resumeprocess <name/id>` — Resume suspended process
- `setprocesspriority <name/id> <priority>` — Set process priority (realtime/high/normal/low etc.)
- `setprocessaffinity <name/id> <mask>` — Set process CPU core affinity mask
- `waitprocess <name> [timeout ms] [command] [params]` — Wait for process to end, optionally run command after
- `memdump <name/id> <output file>` — Dump process memory to file

### Window Operations

`win <action> <title/class>` — Perform action on window

**Targeting methods:**

| Method            | Example                        | Description                        |
| ----------------- | ------------------------------ | ---------------------------------- |
| `title`           | `title "Calculator"`           | By window title                    |
| `class`           | `class "IEFrame"`              | By window class name               |
| `ititle`          | `ititle "internet explorer"`   | By title (case-insensitive)        |
| `process`         | `process "chrome.exe"`         | By process name                    |
| `active`          | `active`                       | Currently active window            |
| `foreground`      | `foreground`                   | Foreground window                  |
| `desktop`         | `desktop`                      | Desktop window                     |
| `alltop`          | `alltop`                       | All top-level windows              |
| `alltopnodesktop` | `alltopnodesktop`              | All top-level windows (excl. desktop) |
| `etitle`          | `etitle "exact title"`         | Exact title match                  |

**Available actions:**

| Action                              | Description                        |
| ----------------------------------- | ---------------------------------- |
| `show/hide`                         | Show/hide window                   |
| `min/max`                           | Minimize/maximize window           |
| `close`                             | Close window                       |
| `setfocus/focus`                    | Set focus                          |
| `settopmost <0/1>`                  | Set/unset always-on-top            |
| `activate`                          | Activate window                    |
| `enable/disable`                    | Enable/disable window              |
| `move <x> <y>`                      | Move window                        |
| `center`                            | Center window                      |
| `setsize <w> <h>`                   | Set window size                    |
| `settext <text>`                    | Set window text                    |
| `trans <value>`                     | Set window transparency (0~255)    |
| `flash`                             | Flash window                       |
| `redraw`                            | Redraw window                      |
| `togglemax/togglemin`               | Toggle maximize/minimize state     |
| `togglehide/toggledisable`          | Toggle hide/disable state          |
| `hideshow`                          | Toggle show/hide state             |
| `+style/-style <mask>`              | Add/remove window style            |
| `+exstyle/-exstyle <mask>`          | Add/remove extended window style   |
| `postmsg/sendmsg`                   | Send window message                |
| `dlgclick/dlgsettext/dlgsetfocus`   | Dialog control operations          |
| `child <action> <class/title>`      | Operate on child window            |

### Service Management

- `service <start/stop/enable/disable/restart/pause/continue> <service name>` — Manage Windows services

### Mouse and Keyboard

- `movecursor <x> <y>` — Move mouse to absolute screen coordinates
- `sendmouse <x> <y> <button> <down/up/click>` — Simulate mouse event at coordinates
- `sendkey <window title> <down/up> <virtual key code>` — Send keyboard input to specified window
- `sendkeypress <keys>` — Simulate keypress to active window (e.g. `ctrl+shift+esc`, `F1`)

### Clipboard

- `clipboard set <text>` — Set clipboard text content
- `clipboard clear` — Clear clipboard
- `clipboard save <filename>` — Save clipboard content to file
- `clipboard saveutf8 <filename>` — Save clipboard content as UTF-8 to file
- `clipboard load <filename>` — Load content from file to clipboard
- `clipboard readfile <filename>` — Read file content to clipboard (UTF-8/UTF-16)
- `clipboard addfile <filename>` — Append file content to clipboard
- `clipboard writeufile <filename>` — Write clipboard content to file in Unicode format
- `clipboard addufile <filename>` — Append clipboard content to file in Unicode format
- `clipboard saveclp <filename>` — Save as Windows .clp format
- `clipboard loadclp <filename>` — Load from Windows .clp format
- `clipboard copyimage <filename>` — Copy image file to clipboard
- `clipboard saveimage <filename>` — Save clipboard image to file

### Registry

- `regsetval <type> <root> <subkey> <name> <value>` — Create or modify registry value
- `regdelval <root> <subkey> <name>` — Delete specified registry value
- `regdelkey <root> <subkey>` — Delete registry key and all subkeys
- `regedit <add/delete/...> <root> <subkey> <name> <type> <value>` — Registry add/delete/modify operations
- `regedit <key> [value]` — Open registry key in RegEdit

**Registry root key abbreviations:** `HKCU`, `HKLM`, `HKCR`, `HKU`, `HKCC`

### INI Files

- `inisetval <file> <section> <key> <value>` — Write or update INI file key-value
- `inidelval <file> <section> <key>` — Delete INI file specified key
- `inidelsec <file> <section>` — Delete entire INI file section

### File Operations

- `shortcut <file> <folder> <name> [params] [start in] [icon] [icon index] [hotkey]` — Create file shortcut
- `cmdshortcut <folder> <name> <command> [params]` — Create command shortcut
- `cmdshortcutkey <folder> <name> <hotkey> <command> [params]` — Create command shortcut with global hotkey
- `urlshortcut <url> <folder> <name>` — Create URL shortcut (.url file)
- `shexec <verb> <file> [params] [dir] [show]` — Execute file with specified verb (open/print/edit etc.)
- `shellcopy <source> <dest>` — Copy files via Shell interface (triggers system copy animation)
- `setfiletime <file> <created/modified/accessed/now> <YYYYMMDD> <HHMMSS>` — Set file timestamps
- `setfilefoldertime <folder> <created/modified/accessed> <YYYYMMDD> <HHMMSS>` — Set folder timestamps
- `clonefiletime <source> <dest>` — Copy source file timestamps to destination
- `filldelete <filename>` — Secure delete file by overwriting with random data (anti-recovery)

### Network/Dial-up

- `inetdial <connection>` — Dial specified Internet connection
- `rasdial <connection> <user> <password>` — Establish RAS/VPN connection
- `rasdialdlg <connection>` — Establish RAS/VPN connection via system dialog
- `rashangup [connection]` — Disconnect RAS/VPN connection (no param disconnects all)
- `setdialuplogon <0/1>` — Enable(1)/disable(0) dial-up auto-logon

### Dialogs and Notifications

- `infobox <text> <title>` — Show info dialog (async, non-blocking)
- `trayballoon <title> <text> <icon type> <ms>` — Show balloon notification in system tray
- `qbox <title> <text> <icon> <btn1> <cmd1> [btn2] [cmd2] ...` — Query dialog, execute command based on selection
- `qboxcom <title> <text> <icon> <btn1> <cmd1> ...` — Same as qbox, using COM interface
- `qboxtop <title> <text> <icon> <btn1> <cmd1> ...` — Same as qbox, but window always-on-top
- `qboxcomtop <title> <text> <icon> <btn1> <cmd1> ...` — Same as qboxcom, but window always-on-top
- `dlg <title> <text> <buttons> <cmd1> [cmd2] ...` — Custom button dialog, execute command based on selection
- `dlgany <title> <text> <buttons> <variable> <command>` — Store selection result in variable

### Scripting and Flow Control

- `script <script file>` — Execute NirCmd script file (one command per line)
- `loop <count> <delay ms> <command> [params]` — Loop command execution with delay between iterations
- `cmdwait <ms> <command> [params]` — Wait specified milliseconds then execute command
- `wait <milliseconds>` — Pause execution for specified milliseconds
- `paramsfile <params file>` — Read command parameters from file (one parameter per line)
- `returnval <value>` — Exit with specified process exit code
- `remote <TCP/UDP> <ip> <port> <password> <command>` — Send command to remote NirCmd instance
- `multiremote <computers file> <command>` — Batch send command to multiple remote computers
- `help <command>` — Open online documentation for specified command in browser

### Miscellaneous

- `beep <freq> <duration>` — Emit beep at specified frequency (Hz) and duration (ms)
- `stdbeep` — Emit standard system beep
- `speak <text/file> <source> [speed] [pitch] [volume] [wav file]` — Speak text using system TTS engine or save to WAV
- `consolewrite <text>` — Write text to console standard output
- `setconsolecolor <fg> <bg>` — Set console foreground and background color
- `setconsolemode <enable/disable> <flags>` — Set console input/output mode flags
- `debugwrite <text>` — Output debug text to debugger (e.g. DebugView)
- `cdrom <open/close> [drive]` — Open or close CD-ROM tray
- `mediaplay <play/stop/pause/resume/seek> [filename] [ms]` — Control Windows media playback (MCI interface)
- `gac <install/uninstall> <assembly file>` — Install/uninstall .NET Global Assembly Cache assembly
- `regsvr <register/unregister> <dll/ocx>` — Register/unregister COM/ActiveX component
- `memdump <name/id> <output file>` — Dump process memory to file

## Script Examples

**Loop screenshots (with timestamp filenames):**

```
nircmd.exe loop 10 60000 savescreenshot c:\temp\scr~$currdate.MM_dd_yyyy$-~$currtime.HH_mm_ss$.png
```

**Wait for process to end then execute command:**

```
nircmd.exe waitprocess firefox.exe speak text "Firefox was closed"
```

**Run RegEdit with SYSTEM privileges:**

```
nircmd.exe elevatecmd runassystem c:\windows\regedit.exe
```

**Create desktop shortcut to toggle volume mute:**

```
nircmd.exe cmdshortcut "~$folder.desktop$" "Switch Volume" mutesysvolume 2
```
