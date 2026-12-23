---
title: Windows CMD cheat sheet
slug: windows-cmd-cheat-sheet
author: ''
created: '2026-12-23T11:26:56Z'
updated: '2026-12-23T11:26:56Z'
tags: []
summary: ''
status: draft
---
Common commands for the Windows Command Prompt (`cmd.exe`). Placeholders such as `<directory>` and `<file>` are replaced with the directory or file you want to use. Commands are case-insensitive.

## Directories

| Description | Command |
|---|---|
| Show the current directory | `cd` |
| Change directory to `<directory>` | `cd <directory>` |
| Navigate to the parent directory | `cd ..` |
| Go to the root of the current drive | `cd \` |
| List directory contents | `dir` |
| List contents, including hidden and system files | `dir /a` |
| List contents recursively, including subdirectories | `dir /s` |
| List file names only, without details | `dir /b` |
| Create a new directory named `<directory>` (alias: `md`) | `mkdir <directory>` |
| Delete an empty directory (alias: `rd`) | `rmdir <directory>` |
| Delete a directory and its contents without prompting | `rmdir /s /q <directory>` |
| Save the current directory and change to `<directory>` | `pushd <directory>` |
| Return to the previously saved directory | `popd` |
| Display the directory structure as a tree | `tree` |

## Files

| Description | Command |
|---|---|
| Output the contents of `<file>` | `type <file>` |
| Output the contents of `<file>` one screen at a time | `more <file>` |
| Copy `<source>` to `<destination>` | `copy <source> <destination>` |
| Copy a directory and its subdirectories, including empty ones | `xcopy <source> <destination> /s /e` |
| Mirror `<source>` to `<destination>` (deletes files in the destination that are not in the source) | `robocopy <source> <destination> /mir` |
| Move or rename a file or directory | `move <source> <destination>` |
| Rename a file or directory | `ren <old-name> <new-name>` |
| Delete `<file>` | `del <file>` |
| Delete `<file>` without a confirmation prompt | `del /q <file>` |
| Make `<file>` read-only | `attrib +r <file>` |
| Remove the read-only attribute from `<file>` | `attrib -r <file>` |
| Show the attributes of `<file>` | `attrib <file>` |
| Display `<text>` on the command line | `echo <text>` |
| Write `<text>` to `<file>`, overwriting it | `echo <text> > <file>` |
| Search for `<text>` in `<file>` | `find "<text>" <file>` |
| Search for `<text>` in `<file>`, ignoring case | `findstr /i "<text>" <file>` |

## Search

| Description | Command |
|---|---|
| Search for `<text>` in files matching `<pattern>` in `<directory>` and its subdirectories, ignoring case | `findstr /i /s "<text>" <directory>\<pattern>` |
| Show the full path of `<program>` in the `PATH` | `where <program>` |
| List files matching `<pattern>` recursively, names only | `dir /s /b <pattern>` |

## Output

| Description | Command |
|---|---|
| Direct the output of `<cmd>` into `<file>`, overwriting it | `<cmd> > <file>` |
| Append the output of `<cmd>` to `<file>` | `<cmd> >> <file>` |
| Direct the output of `<cmd1>` to `<cmd2>` | `<cmd1>` &#124; `<cmd2>` |
| Clear the command line window | `cls` |

## Network

| Description | Command |
|---|---|
| Ping `<host>` and display status | `ping <host>` |
| Show network configuration | `ipconfig` |
| Show detailed network configuration | `ipconfig /all` |
| Look up DNS information for `<host>` | `nslookup <host>` |
| Trace the route to `<host>` | `tracert <host>` |
| Show active network connections, including process IDs | `netstat -ano` |
| Show active network connections in numeric form | `netstat -an` |
| Download `<file>` (built-in `curl` on Windows 10 and later) | `curl -O <url/to/file>` |
| Establish an SSH connection to `<host>` with user `<username>` | `ssh <username>@<host>` |
| Copy `<file>` to a remote `<host>` | `scp <file> <user>@<host>:/remote/path` |

## Processes

| Description | Command |
|---|---|
| List running processes | `tasklist` |
| Quit the process with ID `<pid>` | `taskkill /PID <pid>` |
| Force-quit the process named `<image-name>` | `taskkill /IM <image-name> /F` |
| Start `<program>` or open a file or web page | `start <program>` |
| Restart the computer | `shutdown /r` |
| Shut down the computer | `shutdown /s` |
| Abort a pending shutdown | `shutdown /a` |
| Shut down after `<seconds>` seconds | `shutdown /t <seconds>` |

## System and help

| Description | Command |
|---|---|
| Show help for all commands | `help` |
| Show help for `<command>` | `help <command>` |
| Show the Windows version | `ver` |
| Show detailed system information | `systeminfo` |
| Show the computer name | `hostname` |
| Show the current user | `whoami` |
| Show or set the date | `date` |
| Show or set the time | `time` |
| Clear the command line window | `cls` |
| Close the Command Prompt window | `exit` |

## Environment variables

| Description | Command |
|---|---|
| List all environment variables | `set` |
| Show the value of `<variable>` | `set <variable>` |
| Set `<variable>` to `<value>` for the current session only | `set <variable>=<value>` |
| Set `<variable>` permanently for the current user | `setx <variable> <value>` |
| Expand the value of `<variable>` | `%<variable>%` |
| Show the current directory | `%CD%` |
| Show the current date | `%DATE%` |
| Show the current time | `%TIME%` |
| Show the current user name | `derek` |
| Show the computer name | `DESKTOP-BB67UT1` |
| Show the current user's home folder | `%USERPROFILE%` |

## Permissions

| Description | Command |
|---|---|
| Show permissions for `<file>` | `icacls <file>` |
| Grant `<user>` the permission `<permission>` on `<file>` (for example `F` for full control, `M` for modify, `R` for read) | `icacls <file> /grant <user>:<permission>` |
| Take ownership of `<file>` | `takeown /F <file>` |
| Run `<command>` as a different user | `runas /user:<user> "<command>"` |

## Combining commands

Commands can be combined on one line:

- `&` runs the next command regardless of whether the previous one succeeded.
- `&&` runs the next command only if the previous one succeeded.
- `||` runs the next command only if the previous one failed.

```cmd
cd <directory> && dir
cd <directory> || mkdir <directory>
```

After a command, `echo %ERRORLEVEL%` shows its exit code: `0` means success, and any other value means it failed.

## General tips

- Quote paths that contain spaces, for example `cd "C:\My Documents\Projects"`.
- Use wildcards: `*` matches any number of characters and `?` matches a single character, for example `del *.tmp`.
- Paths use drive letters such as `C:\`, and network shares use UNC paths such as `\\server\share`.
- Press TAB to complete a command or file name, and the Up arrow key to recall previous commands. Press F7 to see the command history.
- Press Ctrl+C to cancel a running command.
- Use `help <command>` before guessing a switch. CMD switches are case-insensitive.
- Be careful with `rmdir /s /q`, `del /q` and `robocopy /mir`: they delete without asking, and `/mir` removes files from the destination that are not in the source.
- Batch files (`.bat` and `.cmd`) automate repeated commands. In a batch file, `%~dp0` expands to the folder containing the batch file, and `setlocal EnableDelayedExpansion` lets you use `!variable!` instead of `%variable%` inside loops.
- CMD is the older Windows shell. For scripting, pipelines and working with objects, PowerShell is usually more powerful.

Source: written for this wiki from common Windows Command Prompt usage.
