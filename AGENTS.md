# AGENTS.md — nircmd-skill

## Repo Overview

This repository is a **skill reference** for `nircmd.exe`, a Windows command-line utility from NirSoft. It contains:

- `nircmd.exe` — the binary (no source)
- `SKILL.md` — complete command reference in Chinese

There is **no source code, build system, test framework, or linter** in this repo.

## Build / Lint / Test Commands

**None.** This repo ships a precompiled binary and documentation only.

- **Build:** N/A — `nircmd.exe` is distributed as-is from https://www.nirsoft.net/utils/nircmd.html
- **Lint:** N/A — no source code to lint
- **Test:** N/A — no test suite exists
- **Run a single test:** N/A

To verify the binary works, run manually:

```powershell
.\nircmd.exe infobox "test" "hello"
```

## Code Style Guidelines

This repo contains no source code. If you add files (scripts, wrappers, etc.), follow these conventions:

### General

- **Language:** PowerShell (`.ps1`) or Batch (`.bat`) for Windows scripts; Markdown (`.md`) for docs
- **Encoding:** UTF-8 without BOM
- **Line endings:** CRLF (Windows convention)

### PowerShell Scripts

- **Naming:** `Verb-Noun.ps1` (PascalCase, standard PowerShell verb-noun pattern)
- **Indentation:** 4 spaces (no tabs)
- **Variables:** `$camelCase` for locals, `$PascalCase` for parameters
- **Error handling:** Use `try/catch` with `-ErrorAction Stop`; prefer `Write-Error` over `throw` for non-terminating errors
- **Comments:** `# ` with a leading space; use comment-based help for public functions

### Batch Scripts

- **Naming:** `lowercase-with-dashes.bat`
- **Variables:** `%%VAR_NAME%%` (UPPER_SNAKE_CASE)
- **Error handling:** Use `|| exit /b 1` after critical commands; check `%ERRORLEVEL%`

### Markdown (SKILL.md and docs)

- **Language:** Chinese (existing content); English is acceptable for new additions
- **Formatting:** 2-space indent for nested lists; fenced code blocks with language tag
- **Command format:** `` `command <arg>` `` — description

### Git Conventions

- **Commit messages:** Imperative mood, lowercase first word, no trailing period (e.g., `add volume control script`)
- **No commits** unless explicitly requested by the user

## Cursor / Copilot Rules

No `.cursor/rules/`, `.cursorrules`, or `.github/copilot-instructions.md` files exist in this repo.

## Key nircmd Command Categories (from SKILL.md)

| Category | Example Commands |
|---|---|
| Volume | `setsysvolume`, `changeappvolume`, `mutesysvolume` |
| Screenshot | `savescreenshot`, `savescreenshotfull` |
| Display | `setdisplay`, `setbrightness`, `monitor` |
| System | `exitwin`, `standby`, `restartexplorer` |
| Process | `exec`, `killprocess`, `elevate` |
| Window | `win <action> <title>` |
| Clipboard | `clipboard set`, `clipboard save` |
| Registry | `regsetval`, `regdelkey` |
| File | `shortcut`, `setfiletime`, `filldelete` |
| Dialog | `infobox`, `trayballoon`, `qbox` |
| Script | `script`, `loop`, `wait` |

Full reference: see `SKILL.md`.
