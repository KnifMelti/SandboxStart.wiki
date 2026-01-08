# Package List System

The package list system allows you to install predefined sets of applications via WinGet in the sandbox.

## Table of Contents

- [Overview](#overview)
- [AutoInstall Special List](#autoinstall-special-list)
- [Creating Package Lists](#creating-package-lists)
- [Editing Package Lists](#editing-package-lists)
- [Deleting Package Lists](#deleting-package-lists)
- [GitHub Sync](#github-sync)
- [Custom Override](#custom-override)
- [Configuration File](#configuration-file-package-listsini)
- [Package List Format](#package-list-format)

## Overview

Package lists are `.txt` files in the `wsb\` directory containing WinGet package IDs (one per line).

### Types of Package Lists

1. **AutoInstall.txt** - Special list (always installs first, cannot be deleted)
2. **Std-\*.txt** - Default lists from GitHub (e.g., Std-Python.txt, Std-AHK.txt)
3. **Custom lists** - Your own `.txt` files

### How They Work

When you select a package list and launch the sandbox:

1. **AutoInstall packages** install first (if `AutoInstall.txt` exists and not empty)
2. **Selected package list** installs second (if any)
3. **WinGet** downloads and installs each package sequentially
4. **Installation summary** is displayed in sandbox PowerShell window

### Installation Order Example

**Scenario:** You have AutoInstall.txt with Notepad++ and select "Python" list

**Installation sequence:**
```
1. Notepad++.Notepad++  (from AutoInstall.txt)
2. 7zip.7zip            (from AutoInstall.txt)
3. Python.Python.3.14   (from Std-Python.txt)
4. Git.Git              (from Std-Python.txt)
5. Microsoft.VisualStudioCode (from Std-Python.txt)
```

## AutoInstall Special List

AutoInstall is a special package list that **always installs first** before any other selected list.

### Characteristics

- **Appears first** in dropdown with ⚙ gear icon
- **Cannot be deleted** via Delete key
- **Local-only** (never synced from GitHub)
- **Created automatically** if missing
- **Can be empty** (no packages will install if empty)
- **Can be manually selected** (installs only AutoInstall packages, no other list)

### Use Cases

**Essential tools for every sandbox session:**
```
# AutoInstall Package List
Notepad++.Notepad++
7zip.7zip
```

**Common dependencies for testing:**
```
# AutoInstall Package List
Microsoft.PowerToys
Git.Git
Microsoft.VisualStudioCode
```

**Security analysis tools:**
```
# AutoInstall Package List
Sysinternals.ProcessExplorer
Sysinternals.ProcessMonitor
Wireshark.Wireshark
```

### Creating/Editing AutoInstall.txt

**Method 1: Via External Editor**

1. Navigate to `wsb\` directory
2. Open or create `AutoInstall.txt`
3. Add WinGet package IDs (one per line)
4. Save the file

**Method 2: Via GUI Edit Button**

1. Select **⚙ AutoInstall** from dropdown
2. Click **Edit** button
3. Add/remove packages in editor
4. Save and close

**Example AutoInstall.txt:**
```
# AutoInstall Package List
# These packages install first in every sandbox session

# Essential tools
Notepad++.Notepad++
7zip.7zip

# Development tools
Git.Git
Microsoft.VisualStudioCode
```

### Behavior When Empty

If `AutoInstall.txt` is empty or contains only comments:
- No AutoInstall packages will install
- Only selected package list (if any) will install
- No error messages

## Creating Package Lists

### Method 1: Via GUI

1. Open SandboxStart
2. Click package list dropdown
3. Select **[Create new list...]**
4. Enter a name (e.g., "MyTools")
5. Click **Edit** button
6. Add WinGet package IDs (one per line)
7. Save and close editor

### Method 2: Via File Creation

1. Navigate to `wsb\` directory
2. Create a new `.txt` file (e.g., `MyTools.txt`)
3. Add WinGet package IDs:
   ```
   # My Development Tools
   Git.Git
   Microsoft.VisualStudioCode
   JetBrains.Toolbox
   Docker.DockerDesktop
   ```
4. Save the file
5. Restart SandboxStart (list appears in dropdown)

### Finding Package IDs

**Method 1: WinGet Search**
```powershell
winget search "Visual Studio Code"
```

**Method 2: WinGet Show**
```powershell
winget show Microsoft.VisualStudioCode
```

**Method 3: Browse winget-pkgs Repository**
https://github.com/microsoft/winget-pkgs/tree/master/manifests

### Naming Conventions

**User-created lists:**
- Use descriptive names (e.g., `MyTools.txt`, `Development.txt`, `SecurityTools.txt`)
- Avoid `Std-` prefix (reserved for GitHub-synced lists)

**GitHub-synced lists:**
- Always start with `Std-` (e.g., `Std-Python.txt`, `Std-AHK.txt`)
- Downloaded automatically from GitHub
- Can be customized with Custom Override header

## Editing Package Lists

### Via GUI

1. Select a list from dropdown
2. Click **Edit** button
3. Text editor opens with package list
4. Add/remove package IDs
5. Save and close

### Via External Editor

1. Navigate to `wsb\` directory
2. Open `.txt` file in any text editor
3. Modify package IDs
4. Save (use UTF-8 or ASCII encoding with CRLF line endings)

### Package List Tips

**Use comments for organization:**
```
# Python Development Environment

# Python interpreter
Python.Python.3.14

# Version control
Git.Git

# IDE
Microsoft.VisualStudioCode
```

**Group related packages:**
```
# Security Analysis Tools

# Network analysis
Wireshark.Wireshark
Nmap.Nmap

# Process monitoring
Sysinternals.ProcessExplorer
Sysinternals.ProcessMonitor

# Memory analysis
volatility.volatility
```

**Specify versions (optional):**
```
# Specific versions
Python.Python.3.11
Node.js.v18.17.0
```

## Deleting Package Lists

### How to Delete

1. Select a list from dropdown
2. Press **Delete** key on keyboard
3. Confirm deletion in dialog
4. List disappears from dropdown

### Protected Lists

**Cannot be deleted:**
- ⚙ AutoInstall
- Empty selection (no list selected)
- [Create new list...]

### Deletion Behavior

**User-created lists:**
- Permanently deleted from `wsb\` directory
- To restore: Create new list with same name

**GitHub-synced lists (Std-\*.txt):**
- Deleted locally
- Marked in `package-lists.ini` as `Std-ListName=0`
- **Will NOT re-download** automatically (user's choice is respected)

### Restoring Deleted Std-\* Lists

**Method 1: Edit Configuration File**

1. Open `wsb\package-lists.ini`
2. Find `Std-ListName=0` line
3. Change to `Std-ListName=1`
4. Save and close
5. Restart SandboxStart (list re-downloads from GitHub)

**Method 2: Delete Configuration Line**

1. Open `wsb\package-lists.ini`
2. Find `Std-ListName=0` line
3. Delete the entire line
4. Save and close
5. Restart SandboxStart (list re-downloads from GitHub)

**Example:**

**Before (deleted list):**
```ini
# Package List Configuration
Python=1
AHK=1
Std-Tools=0
```

**After (restored list):**
```ini
# Package List Configuration
Python=1
AHK=1
Std-Tools=1
```

## GitHub Sync

Default package lists (`Std-*.txt`) are automatically synchronized from GitHub.

### Sync Behavior

**Downloads if:**
- File is missing locally
- File exists locally but content differs from GitHub
- Configuration file shows `Std-ListName=1`

**Skips if:**
- File has `# CUSTOM OVERRIDE` header (user customization protected)
- Configuration file shows `Std-ListName=0` (user deleted the list)
- Content is identical to GitHub version (no changes)

### When Sync Happens

- **First run** - All default lists are downloaded
- **Every GUI startup** - Checks for updates (uses GitHub API with caching)
- **After cache expiry** - GitHub API cache expires after 60 minutes

### Remote Cleanup

If a `Std-*.txt` file is removed from GitHub:
- Local file is automatically deleted
- Configuration file is updated (`Std-ListName=0`)
- **Protected by CUSTOM OVERRIDE** (never deletes customized files)

### GitHub API Caching

To minimize API rate limiting, GitHub API responses are cached:

**Cache location:**
```
%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\GitHubCache\
```

**Cache TTL:** 60 minutes

**Clear cache:** Use "Clean (cached dependencies)" option in GUI

**See [Developer Guide](Developer-Guide#github-api-integration) for detailed information.**

## Custom Override

You can override any `Std-*.txt` list by adding `# CUSTOM OVERRIDE` as the first line.

### Why Custom Override?

**Use cases:**
- Customize default package lists from GitHub
- Add your preferred packages
- Remove unwanted packages
- Protect your changes from GitHub sync overwrites

### How to Create Custom Override

**Method 1: Via External Editor (Recommended)**

1. Wait for `Std-ListName.txt` to download from GitHub (first run)
2. Open `wsb\Std-ListName.txt` in text editor
3. Add `# CUSTOM OVERRIDE` as the **first line**
4. Add descriptive comment on line 2
5. Modify package list (add/remove WinGet package IDs)
6. Save changes
7. GitHub sync will now skip this file

**Method 2: Via GUI Edit Button**

1. Select a `Std-*` list from dropdown
2. Click **Edit** button
3. Add `# CUSTOM OVERRIDE` as first line
4. Modify packages
5. Save and close
6. Your changes are protected from GitHub sync

### Example Custom Override

**Original Std-Python.txt (from GitHub):**
```
# Python Development Environment
Python.Python.3.14
```

**Custom Override Version:**
```
# CUSTOM OVERRIDE
# My customized Python development environment

# Python interpreter (specific version)
Python.Python.3.11

# Version control
Git.Git

# IDE
Microsoft.VisualStudioCode

# Python tools
Python.pip
Python.virtualenv
```

### GitHub Sync Protection

The sync system checks for the regex pattern `^\s*#\s*CUSTOM\s+OVERRIDE` and skips syncing if found.

**Supported header formats:**
- `# CUSTOM OVERRIDE` (standard)
- `#CUSTOM OVERRIDE` (no space after #)
- `  # CUSTOM OVERRIDE` (leading whitespace)

### Reverting to Default

**Method 1: Delete File**
- Delete `wsb\Std-ListName.txt`
- GitHub sync re-downloads default on next GUI run

**Method 2: Remove Header**
- Remove `# CUSTOM OVERRIDE` line
- GitHub sync overwrites on next run

## Configuration File (package-lists.ini)

The `package-lists.ini` file tracks enabled/disabled state for all package lists.

### File Location

```
wsb\package-lists.ini
```

### File Format

```ini
# Package List Configuration
# 1 = enabled, 0 = disabled/deleted
ListName=1
Std-Python=1
Std-AHK=0
AutoInstall=1
```

### Auto-Creation

The file is automatically created on first GUI startup if it doesn't exist.

### Purpose

**Tracks user actions:**
- Lists with `state=1` are enabled (appear in dropdown)
- Lists with `state=0` are disabled/deleted (hidden from dropdown)
- Prevents re-downloading deleted Std-\* lists from GitHub

### Behavior

**When a list is deleted:**
- File is removed from `wsb\` directory
- `.ini` file is updated with `ListName=0`
- List disappears from dropdown

**When a list is created:**
- New `.txt` file is created in `wsb\` directory
- `.ini` file is updated with `ListName=1`
- List appears in dropdown

**When a deleted Std-\* list is restored:**
- `.ini` file is updated with `Std-ListName=1` (or line is deleted)
- Next GUI startup re-downloads from GitHub
- List reappears in dropdown

### Manual Editing

You can manually edit this file to control which lists appear in dropdown.

**Example: Hiding a list without deleting**

1. Open `wsb\package-lists.ini`
2. Find `ListName=1` line
3. Change to `ListName=0`
4. Save and close
5. Restart SandboxStart (list disappears from dropdown)

## Package List Format

### Basic Format

```
# Comment lines start with #
PackageID1
PackageID2
PackageID3
```

### Comments

Lines starting with `#` are ignored:

```
# This is a comment
Python.Python.3.14  # This is NOT a comment (package ID: "Python.Python.3.14 # This...")

# Good practice: use separate lines for comments
# Python interpreter
Python.Python.3.14
```

### Empty Lines

Empty lines are ignored:

```
# Python tools
Python.Python.3.14

Git.Git

Microsoft.VisualStudioCode
```

### Package ID Format

**Standard format:**
```
Publisher.PackageName
```

**Examples:**
```
Microsoft.VisualStudioCode
Git.Git
Notepad++.Notepad++
7zip.7zip
Python.Python.3.14
```

**Version-specific (optional):**
```
Python.Python.3.11
Node.js.v18.17.0
```

### File Encoding

**Recommended:** UTF-8 or ASCII with CRLF line endings (Windows standard)

**Why CRLF?**
- Windows Sandbox and PowerShell expect Windows line endings
- Ensures compatibility across all Windows systems
- Prevents parsing issues

## Next Steps

- See [User Guide](User-Guide) for practical package list examples
- Learn about [Script Mapping System](Script-Mapping-System) for custom scripts
- Explore [Advanced Features](Advanced-Features) for more customization options
- Check [Developer Guide](Developer-Guide) for GitHub sync internals
