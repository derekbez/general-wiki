---
title: PowerShell cheat sheet
slug: powershell-cheat-sheet
author: ''
created: '2026-12-23T11:26:56Z'
updated: '2026-12-23T11:26:56Z'
tags: []
summary: ''
status: draft
---
Common commands for Windows PowerShell and PowerShell 7. Placeholders such as `<directory>` and `<file>` are replaced with the directory or file you want to use. PowerShell commands are called *cmdlets*, usually named `Verb-Noun` (for example `Get-ChildItem`), and are case-insensitive.

## Navigation

| Description | Command |
|---|---|
| Show the current directory | `Get-Location` (alias: `pwd`) |
| Change directory to `<path>` | `Set-Location <path>` (alias: `cd`) |
| Navigate to the parent directory | `Set-Location ..` |
| Save the current directory and change to `<path>` | `Push-Location <path>` |
| Return to the previously saved directory | `Pop-Location` |
| List directory contents | `Get-ChildItem` (aliases: `dir`, `ls`) |
| List contents recursively, including subdirectories | `Get-ChildItem -Recurse` |
| List contents, including hidden and system files | `Get-ChildItem -Force` |
| List files only | `Get-ChildItem -File` |
| List directories only | `Get-ChildItem -Directory` |
| Find files matching `<pattern>` recursively | `Get-ChildItem -Recurse -Filter "<pattern>"` |
| Check whether `<path>` exists | `Test-Path <path>` |

## Files and folders

| Description | Command |
|---|---|
| Create a new directory at `<path>` | `New-Item -ItemType Directory -Path <path>` |
| Create a new empty file at `<path>` | `New-Item -ItemType File -Path <path>` |
| Delete `<path>` | `Remove-Item <path>` |
| Delete `<path>` and its contents without prompting | `Remove-Item -Recurse -Force <path>` |
| Copy `<source>` to `<destination>` | `Copy-Item <source> <destination>` |
| Move `<source>` to `<destination>` | `Move-Item <source> <destination>` |
| Rename `<old-name>` to `<new-name>` | `Rename-Item -Path <old-name> -NewName <new-name>` |
| Output the contents of `<file>` | `Get-Content <file>` (aliases: `cat`, `type`) |
| Output the first 10 lines of `<file>` | `Get-Content -Head 10 <file>` |
| Output the last 10 lines of `<file>` | `Get-Content -Tail 10 <file>` |
| Empty `<file>` | `Clear-Content <file>` |
| Search for `<text>` in `<file>` | `Select-String -Path <file> -Pattern "<text>"` |

## Search

| Description | Command |
|---|---|
| Find a cmdlet by name | `Get-Command <name>` |
| Find cmdlets whose name contains `<name>` | `Get-Command *<name>*` |
| Show help for `<cmdlet>` | `Get-Help <cmdlet>` |
| Show examples for `<cmdlet>` | `Get-Help <cmdlet> -Examples` |
| Show full help for `<cmdlet>` | `Get-Help <cmdlet> -Full` |
| Show the properties and methods of the previous command's output | `<cmd>` &#124; `Get-Member` |

## Output

| Description | Command |
|---|---|
| Direct the output of `<cmd>` into `<file>` | `<cmd>` &#124; `Out-File <file>` |
| Display the output of `<cmd>` and also save it to `<file>` | `<cmd>` &#124; `Tee-Object <file>` |
| Display the output of `<cmd>` as a table | `<cmd>` &#124; `Format-Table` |
| Display the output of `<cmd>` as a list | `<cmd>` &#124; `Format-List` |
| Show only the first 10 items from `<cmd>` | `<cmd>` &#124; `Select-Object -First 10` |
| Keep only items whose `Name` matches `<pattern>` | `Get-ChildItem` &#124; `Where-Object { $_.Name -like "<pattern>" }` |
| Sort the output of `<cmd>` by `<property>` | `<cmd>` &#124; `Sort-Object <property>` |
| Display `<text>` on the command line | `Write-Host <text>` |
| Output `<text>` as an object in the pipeline | `Write-Output <text>` |
| Clear the command line window | `Clear-Host` (alias: `cls`) |
| Show PowerShell version information | `$PSVersionTable` |

## Network

| Description | Command |
|---|---|
| Ping `<host>` and display status | `Test-Connection <host>` |
| Test connectivity to `<host>` on `<port>` | `Test-NetConnection <host> -Port <port>` |
| Show IP configuration | `Get-NetIPConfiguration` |
| Look up DNS information for `<host>` | `Resolve-DnsName <host>` |
| Download `<file>` from `<url>` | `Invoke-WebRequest -Uri <url> -OutFile <file>` |
| Retrieve web content from `<url>` as objects | `Invoke-RestMethod -Uri <url>` |
| Open `<url>` or `<file>` in the default application | `Start-Process <url>` |

## Processes and services

| Description | Command |
|---|---|
| List running processes | `Get-Process` (alias: `ps`) |
| Quit the process with ID `<pid>` | `Stop-Process -Id <pid>` |
| Force-quit all processes named `<name>` | `Stop-Process -Name <name> -Force` |
| List services | `Get-Service` |
| Show the service named `<name>` | `Get-Service -Name <name>` |
| Stop the service named `<name>` | `Stop-Service -Name <name>` |
| Restart the service named `<name>` | `Restart-Service -Name <name>` |
| Restart the computer | `Restart-Computer` |
| Shut down the computer | `Stop-Computer` |

## System and help

| Description | Command |
|---|---|
| Show the current date and time | `Get-Date` |
| Show the current date and time in a chosen format | `Get-Date -Format "yyyy-MM-dd HH:mm"` |
| Show the computer name | `$env:COMPUTERNAME` |
| Show the current user name | `$env:USERNAME` |
| Show the current user's home folder | `$env:USERPROFILE` |
| Show the home folder | `$HOME` |
| Show the current location as an object | `$PWD` |
| Show the execution policy | `Get-ExecutionPolicy` |
| Allow local scripts signed or created by the current user (use only if you need it) | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |

## Environment variables

| Description | Command |
|---|---|
| Show the value of `<NAME>` | `$env:<NAME>` |
| Set `<NAME>` to `<value>` for the current session only | `$env:<NAME> = "<value>"` |
| List all environment variables | `Get-ChildItem Env:` |
| Show the `PATH` | `$env:PATH` |

## Permissions

| Description | Command |
|---|---|
| Show permissions for `<file>` | `Get-Acl <file>` |
| Show permissions for `<file>` | `icacls <file>` |
| Take ownership of `<file>` | `takeown /F <file>` |

Many administration cmdlets need an elevated session: open PowerShell as administrator.

## Combining commands and scripting

Separate commands with a semicolon (`;`) to run them in order:

```powershell
Get-ChildItem; Get-Date
```

In PowerShell 7 and later, `&&` runs the next command only if the previous one succeeded, and `||` only if it failed:

```powershell
Test-Path <directory> && Set-Location <directory>
```

In Windows PowerShell 5.1, use `if` instead:

```powershell
if (Test-Path <directory>) { Set-Location <directory> }
```

The pipeline (`|`) passes objects, not just text, from one command to the next:

```powershell
Get-ChildItem | Where-Object { $_.Length -gt 1MB } | Sort-Object Length -Descending | Select-Object -First 10
```

Scripts are saved as `.ps1` files and run with `.\<script>.ps1`. Whether a script can run depends on the execution policy (see "System and help").

## General tips

- Press TAB to complete a command or file name, the Up and Down arrow keys to move through command history, and Ctrl+R to search history in reverse. `Get-History` lists recent commands and `Clear-History` clears them.
- Single quotes are literal: `'$HOME'` stays as written. Double quotes expand variables: `"$HOME\Documents"` expands `$HOME`.
- Variables start with `$`, and PowerShell is case-insensitive, so `$home` and `$HOME` are the same. `$true`, `$false` and `$null` are the boolean and empty values.
- Use `-WhatIf` to preview a destructive command before running it, for example `Remove-Item <path> -WhatIf`. Add `-Confirm` to ask before each action.
- Add `-Verbose` or `-Debug` to a command for more detail about what it is doing.
- After running a native program such as `git`, `$LASTEXITCODE` holds its exit code and `$?` shows whether the last command succeeded.
- `Measure-Command { <command> }` times how long a command takes.
- Prefer full cmdlet names such as `Get-ChildItem` over aliases such as `dir` or `ls` in scripts, so the script is clear on any system.
- Use `Get-Help <cmdlet> -Examples` before guessing a parameter.

Source: written for this wiki from common Windows PowerShell and PowerShell 7 usage.
