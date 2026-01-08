# User Guide

This comprehensive guide covers all features and workflows in SandboxStart.

## Table of Contents

- [Configuration Dialog Overview](#configuration-dialog-overview)
- [Folder Mapping](#folder-mapping)
- [File Selection](#file-selection)
- [Package Lists](#package-lists)
- [WinGet Options](#winget-options)
- [Runtime Options](#runtime-options)
- [WSB Configuration](#wsb-configuration)
- [Script Editor](#script-editor)
- [Practical Examples](#practical-examples)

## Configuration Dialog Overview

When you launch SandboxStart, the configuration dialog appears with several sections for customizing your sandbox environment.

<img src="https://github.com/KnifMelti/SandboxStart/blob/master/Source/assets/GUI.png" alt="GUI Dialog" width="465">

The dialog is organized into logical sections from top to bottom:
1. Folder/File mapping controls
2. Package list selection
3. WinGet options
4. Runtime options
5. WSB configuration (networking, memory, GPU)
6. Script editor with toolbar
7. OK/Cancel buttons

## Folder Mapping

### Map Folder

Click the **[Folder...]** button to select a folder that will be accessible inside the sandbox.

**How it works:**
- Selected folder is mapped to the sandbox desktop
- Appears as a folder icon on the sandbox desktop
- Can be read-only or read-write

**Example:**
```
Host: C:\Users\YourName\Downloads\TestApp
Sandbox: C:\Users\WDAGUtilityAccount\Desktop\TestApp
```

### Sandbox Folder Name

The name the folder will have inside the sandbox. This field is auto-populated but can be customized.

**Auto-naming behavior:**
- Uses the original folder name by default
- For drive roots (e.g., `D:\`), automatically renamed to `Drive_D`
- Can contain spaces and international characters

**Tips:**
- Keep names short and descriptive
- Avoid special characters that might cause issues in scripts
- Names are embedded in scripts via `$SandboxFolderName` variable

### Read-Only (R/O)

Check this box to make the mapped folder read-only inside the sandbox.

**When to use:**
- Testing installers that shouldn't modify source files
- Protecting original files from accidental changes
- Validating that scripts don't write back to source

**When NOT to use:**
- Scripts that need to modify files in the mapped folder
- Build processes that compile code in-place
- Testing file creation/modification scenarios

## File Selection

Click **[File...]** to select a specific file to execute in the sandbox.

### Supported File Types

**Executables:**
- `.exe` - Windows executables
- `.msi` - Windows Installer packages
- `.msix` - Modern Windows packages
- `.appx` / `.appxbundle` - Universal Windows Platform packages

**Scripts:**
- `.ps1` - PowerShell scripts
- `.cmd` / `.bat` - Batch scripts
- `.py` - Python scripts (auto-installs Python if networking enabled)
- `.ahk` - AutoHotkey scripts (auto-installs AHK if networking enabled)
- `.au3` - AutoIt scripts
- `.js` - JavaScript files

**Special:**
- `.intunewin` - Intune packages (auto-downloads decoder tool)
- `*.*` - All files (lets Windows decide how to handle the file)

### Auto-Detection Behavior

When you select a file:
1. Parent folder is automatically mapped to sandbox
2. Script is generated to execute the file
3. For `.ahk`, `.au3`, `.py` files: appropriate package list is auto-selected (if networking enabled)
4. For `.intunewin` files: IntuneWinAppUtilDecoder is auto-downloaded in sandbox

### Example: Testing a Python Script

1. Click **[File...]**
2. Select `my_script.py`
3. SandboxStart automatically:
   - Maps the parent folder
   - Generates execution script
   - Selects "Python" package list (if networking enabled)
4. Click **OK**
5. Sandbox installs Python and runs your script

## Package Lists

Package lists let you install predefined sets of applications via WinGet.

### Dropdown Options

The dropdown shows all available package lists:
- **⚙ AutoInstall** - Special list (always installs first)
- **Std-\*** - Default lists from GitHub (e.g., Std-Python.txt, Std-AHK.txt)
- **Custom lists** - Your own `.txt` files in `wsb\` folder
- **[Create new list...]** - Create a new package list

### AutoInstall List (⚙)

Special list that **always installs first**, before any other selected list.

**Characteristics:**
- Appears first in dropdown with ⚙ gear icon
- Can be manually selected (installs only AutoInstall packages)
- Cannot be deleted via Delete key
- Never synced from GitHub (local-only)
- Created automatically if missing

**Use cases:**
- Essential tools for every sandbox session (Notepad++, 7-Zip, etc.)
- Common dependencies for multiple test scenarios
- Personal preference applications

**Example AutoInstall.txt:**
```
# AutoInstall Package List
# These packages install first in every sandbox session
Notepad++.Notepad++
7zip.7zip
Microsoft.PowerToys
```

**Installation order:**
1. AutoInstall packages (if exists and not empty)
2. Selected package list from dropdown (if any)

### Creating New Lists

**Method 1: Via GUI**
1. Select **[Create new list...]** from dropdown
2. Enter a name (e.g., "MyTools")
3. Click **Edit** button
4. Add WinGet package IDs (one per line)
5. Save and close editor

**Method 2: Via File**
1. Create a `.txt` file in `wsb\` folder (e.g., `MyTools.txt`)
2. Add WinGet package IDs:
   ```
   # My Development Tools
   Git.Git
   Microsoft.VisualStudioCode
   JetBrains.Toolbox
   ```
3. Restart SandboxStart to see it in dropdown

### Editing Lists

1. Select a list from dropdown
2. Click **Edit** button
3. Modify package IDs in the editor
4. Save and close

### Deleting Lists

1. Select a list from dropdown
2. Press **Delete** key on keyboard
3. Confirm deletion in dialog

**Protected lists:**
- ⚙ AutoInstall - Cannot be deleted
- Empty selection - Cannot be deleted
- [Create new list...] - Cannot be deleted

**Deletion behavior:**
- **User-created lists:** Permanently deleted
- **GitHub-synced lists (Std-\*.txt):** Deleted locally + marked in `.ini` file (won't re-download)

**Restoring deleted Std-\* lists:**
1. Open `wsb\package-lists.ini`
2. Find `Std-ListName=0` line
3. Change to `Std-ListName=1` or delete the line
4. Restart SandboxStart

### GitHub Sync

Default package lists (`Std-*.txt`) are automatically downloaded/updated from GitHub.

**Sync behavior:**
- Downloads if missing locally
- Updates if content changed on GitHub
- **Skips if `# CUSTOM OVERRIDE` header present**
- **Skips if user deleted the list** (state=0 in .ini)

**See [Package List System](Package-List-System) for detailed information.**

## WinGet Options

### WinGet Version

Select a specific version of WinGet to install in the sandbox.

**Options:**
- **Leave blank** - Uses latest stable release
- **Select version** - Choose from dropdown (dynamically populated from GitHub)
- **Prerelease** - Check box to use pre-release/beta version

**When to specify a version:**
- Testing compatibility with specific WinGet versions
- Reproducing bugs in older versions
- Avoiding bleeding-edge issues with prereleases

### Prerelease

Check this box to use the latest pre-release version of WinGet.

**Use cases:**
- Testing new WinGet features before stable release
- Contributing to WinGet development
- Debugging issues reported in prerelease builds

**Warning:** Prerelease versions may be unstable or have bugs.

### Clean (cached dependencies)

Click this button to clear all cached WinGet dependencies before starting the sandbox.

**What gets cleared:**
- Cached WinGet `.msixbundle` files
- Cached WinGet dependencies (VCLibs, UI.Xaml, etc.)
- Cached bootstrap scripts
- GitHub API cache

**When to use:**
- WinGet installation fails with corrupted cache
- Testing fresh WinGet installation
- Clearing disk space
- Switching between WinGet versions

**Cache location:**
```
%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\
```

## Runtime Options

### Verbose

Check this box to show detailed progress information during sandbox execution.

**What changes:**
- PowerShell window shows detailed logging
- Script execution output is visible
- Window waits for keypress before closing
- Useful for debugging script issues

**When to use:**
- Troubleshooting script execution
- Understanding what happens during sandbox initialization
- Debugging package installation issues
- Viewing detailed error messages

### Skip WinGet Installation (Network Only Mode)

Check this box to enable networking without installing WinGet.

**Requirements:**
- Only available when **Enable Networking** is checked
- Checkbox is disabled when networking is off

**Benefits:**
- **~30-60 seconds faster** startup time
- Useful for quick browser tests
- Manual file downloads from websites
- Network-based tool testing

**What's included:**
- ✅ Pre-install initialization (dark mode, shortcuts, Explorer settings, clipboard history)
- ✅ Networking enabled
- ✅ User script execution
- ❌ WinGet installation
- ❌ Package installation

**Three operating modes:**

| Mode | Networking | Skip WinGet | Result |
|------|-----------|-------------|--------|
| **Full Offline** | ❌ Disabled | Unchecked (disabled) | No network, no WinGet, pre-install only |
| **Network Only** | ✅ Enabled | ✅ Checked | Network enabled, no WinGet, pre-install + internet |
| **Full Install** | ✅ Enabled | ❌ Unchecked | Network + WinGet + packages (default) |

**Startup times:**
- Original WSB (empty): ~15 seconds
- SandboxStart Full Install: ~45 seconds
- SandboxStart Network Only/Full Offline: ~25-30 seconds

## WSB Configuration

### Enable Networking

Check this box to allow the sandbox to access the internet.

**When enabled:**
- Sandbox can access internet
- WinGet can download packages
- Scripts can download files
- Updates can be checked

**When disabled:**
- Sandbox is isolated from network
- WinGet features are skipped (installation, packages, prerelease)
- Faster startup (~25-30 seconds)
- Maximum security isolation

**Recommendation:** Enable for most scenarios unless testing offline installers.

### Memory (MB)

Allocate RAM to the sandbox.

**Auto-detection:**
- SandboxStart detects total system RAM
- Offers safe memory options (max 75% of total RAM)
- Default: 4096 MB (4 GB)

**Recommendations:**
- **4 GB** - Sufficient for most testing
- **8 GB** - Testing memory-intensive applications
- **16 GB+** - Development environments, heavy workloads

**Warning:** Allocating too much memory may impact host system performance.

### GPU Virtualization

Control hardware acceleration in the sandbox.

**Options:**
- **Default** - Use Windows Sandbox default (usually hardware acceleration)
- **Enable** - Force hardware acceleration
- **Disable** - Use software rendering only

**When to use Disable:**
- GPU driver issues causing sandbox crashes
- Testing software rendering performance
- Compatibility with older graphics drivers
- Troubleshooting display issues

**When to use Enable:**
- Testing graphics-intensive applications
- 3D rendering or gaming
- GPU-accelerated workloads

## Script Editor

The script editor shows the PowerShell script that will execute inside the sandbox.

### Toolbar Buttons

**[&#x270E;] Edit mappings...**
- Opens `wsb\script-mappings.txt` for editing
- Define pattern → script mappings
- See [Script Mapping System](Script-Mapping-System) for details

**[Load...]**
- Load a saved script from `wsb\` folder
- Browse for `.ps1` files
- Useful for reusing custom scripts

**[Save]**
- Save current script for reuse
- **Disabled** for default scripts (Std-\*.ps1)
- **Enabled** for custom scripts or scripts with `# CUSTOM OVERRIDE` header

**[Save as...]**
- Save current script as a new file
- Always available
- Prompts for filename

**[X] Clear**
- Clear the editor
- Opens Windows Explorer to mapped folder instead of running script
- Useful for manual testing

### Auto-Population

The script editor is automatically populated based on folder contents:

**Pattern matching:**
1. You select a folder
2. SandboxStart scans for files matching patterns in `wsb\script-mappings.txt`
3. Appropriate script is loaded (e.g., `Std-Install.ps1` for installers)
4. Script is displayed in editor

**See [Script Mapping System](Script-Mapping-System) for complete details.**

## Practical Examples

### Example 1: Test an Installer

**Scenario:** You downloaded `MyApp-Setup.exe` and want to test it before installing.

**Steps:**
1. Run SandboxStart
2. Click **[Folder...]** and select folder containing `MyApp-Setup.exe`
3. Script auto-selects `Std-Install.ps1` (smart installer detector)
4. Click **OK**
5. Sandbox launches, maps folder, and runs installer
6. Test the application
7. Close sandbox (all changes discarded)

**Result:** Application tested safely without affecting your main system.

---

### Example 2: Test WinGet Manifest

**Scenario:** You created a WinGet manifest (`MyApp.installer.yaml`) and want to validate it.

**Steps:**
1. Run SandboxStart
2. Click **[Folder...]** and select folder containing `MyApp.installer.yaml`
3. Script auto-selects `Std-Manifest.ps1` (manifest validator)
4. Click **OK**
5. Sandbox validates manifest and installs package
6. Check for installation errors

**Result:** Manifest validated in clean environment.

---

### Example 3: Test Specific File

**Scenario:** You have a Python script (`analyze.py`) that you want to test.

**Steps:**
1. Run SandboxStart
2. Click **[File...]**
3. Change filter to `Python Files (*.py)` or `All Files (*.*)`
4. Select `analyze.py`
5. SandboxStart automatically:
   - Maps parent folder
   - Generates execution script
   - Selects "Python" package list (if available and networking enabled)
6. Click **OK**
7. Sandbox installs Python and runs your script

**Result:** Python script tested with fresh Python installation.

---

### Example 4: Custom Script Execution

**Scenario:** You want to run custom PowerShell commands in the sandbox.

**Steps:**
1. Run SandboxStart
2. Click **[Folder...]** and select any folder (or skip)
3. Clear the script editor (click **[X]**)
4. Write your custom PowerShell script:
   ```powershell
   # My custom test script
   Write-Host "Testing sandbox environment" -ForegroundColor Green
   Get-ComputerInfo | Select-Object WindowsVersion, OsHardwareAbstractionLayer
   Install-Module PSScriptAnalyzer -Force
   ```
5. Click **OK**
6. Sandbox executes your custom commands

**Result:** Custom commands executed in isolated environment.

---

### Example 5: Using AutoInstall for Common Tools

**Scenario:** You want Notepad++ and 7-Zip available in every sandbox session.

**Steps:**
1. Open `wsb\AutoInstall.txt` in any text editor
2. Add your packages:
   ```
   # AutoInstall Package List
   # These packages install first in every sandbox session
   Notepad++.Notepad++
   7zip.7zip
   ```
3. Save the file
4. Run SandboxStart and select any test scenario
5. Notepad++ and 7-Zip will install automatically before your selected packages

**Installation order example (if you select "Python" from dropdown):**
1. AutoInstall packages install first (Notepad++, 7-Zip)
2. Python packages install second

**Result:** Common tools available in every sandbox session without manual selection.

---

### Example 6: Customizing Default Package Lists

**Scenario:** You want to customize the Python package list from GitHub.

**Steps:**
1. Wait for `Std-Python.txt` to download from GitHub (happens automatically on first run)
2. Open `wsb\Std-Python.txt` in text editor
3. Add `# CUSTOM OVERRIDE` as first line
4. Add your preferred packages:
   ```
   # CUSTOM OVERRIDE
   # My customized Python development environment
   Python.Python.3.14
   Git.Git
   Microsoft.VisualStudioCode
   JetBrains.PyCharm.Community
   ```
5. Save the file
6. GitHub sync will now skip this file (your changes are protected)

**To revert:** Delete the file or remove `# CUSTOM OVERRIDE` header.

**Result:** Customized Python environment installs automatically.

---

### Example 7: Deleting Package Lists

**Scenario:** You no longer need the "Tools" package list.

**Steps:**
1. Run SandboxStart
2. Click package list dropdown
3. Select "Tools"
4. Press **Delete** key on keyboard
5. Confirm deletion in dialog
6. List disappears from dropdown

**Protected lists:**
- ⚙ AutoInstall - Cannot be deleted
- Empty selection - Cannot be deleted
- [Create new list...] - Cannot be deleted

**To restore a deleted Std-\* list:**
1. Open `wsb\package-lists.ini`
2. Find `Std-ListName=0` line
3. Change to `Std-ListName=1` or delete the line
4. Restart SandboxStart

**Result:** Unwanted package list removed from dropdown.

---

### Example 8: Network-Only Mode

**Scenario:** You want to quickly test downloading files from a website without WinGet overhead.

**Steps:**
1. Run SandboxStart
2. Check **Enable Networking**
3. Check **Skip WinGet installation (network only mode)**
4. Click **OK**
5. Sandbox starts in ~25-30 seconds (vs ~45 seconds with WinGet)
6. Browser and internet access available
7. Desktop shortcuts (Sysinternals, NirSoft, etc.) still created

**Result:** Fast sandbox startup with networking, no WinGet installation.

---

## Next Steps

- Learn about [Script Mapping System](Script-Mapping-System) to understand how scripts are selected
- Explore [Package List System](Package-List-System) for detailed package management
- Check [Advanced Features](Advanced-Features) for theming, context menu integration, and more
- See [Troubleshooting](Troubleshooting) if you encounter issues
