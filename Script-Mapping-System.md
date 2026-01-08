# Script Mapping System

The script mapping system automatically selects appropriate PowerShell scripts based on folder contents using pattern matching.

## Table of Contents

- [How It Works](#how-it-works)
- [Default Scripts](#default-scripts)
- [Custom Scripts](#custom-scripts)
- [Script Mappings File](#script-mappings-file)
- [Custom Override](#custom-override-for-default-scripts)
- [The $SandboxFolderName Variable](#the-sandboxfoldername-variable)

## How It Works

When you select a folder in SandboxStart:

1. **Folder is scanned** for files matching patterns in `wsb\script-mappings.txt`
2. **Pattern is matched** using wildcard matching (e.g., `*.installer.yaml`, `InstallWSB.cmd`)
3. **Script is loaded** based on the matching pattern
4. **Script appears** in the editor (auto-populated, ready to customize)

### Pattern Matching Order

Patterns are evaluated from **top to bottom** in `script-mappings.txt`:
- First match wins
- More specific patterns should be at the top
- Generic patterns (like `*.*`) should be at the bottom

**Example matching logic:**
```
Folder contains: MyApp.installer.yaml, Setup.exe, README.md

Pattern evaluation:
1. InstallWSB.cmd = Std-WAU.ps1       → No match
2. *.installer.yaml = Std-Manifest.ps1 → MATCH! (stops here)
3. *.* = Std-Install.ps1               → Not evaluated (already matched)

Result: Std-Manifest.ps1 is loaded
```

## Default Scripts

Default scripts are automatically downloaded from GitHub and loaded when specific patterns are detected.

### Std-WAU.ps1

**Pattern:** `InstallWSB.cmd`

**Purpose:** Runs install command for WAU (Winget-AutoUpdate) in Windows Sandbox

**Behavior:**
- Executes `InstallWSB.cmd` to install WAU
- Waits for WAU installation to complete (polls registry + file system)
- Creates shortcuts to WAU installation directory
- Configures Registry Editor favorites
- Creates AdvancedRun config for testing WAU

**Use case:** Testing WAU installers created from WAU-Settings-GUI

---

### Std-Manifest.ps1

**Pattern:** `*.installer.yaml`

**Purpose:** Validates and installs WinGet packages from local manifests

**Behavior:**
- Detects `.installer.yaml` files
- Validates manifest syntax
- Installs package using `winget install --manifest .`
- Shows validation/installation results

**Use case:** Package maintainers testing WinGet manifests before submitting to `winget-pkgs` repository

---

### Std-Install.ps1

**Pattern:** `*.*` (universal fallback)

**Purpose:** Smart installer detection and execution

**Behavior:**
- Scans folder for installer files with built-in priority:
  1. `Install.*` (e.g., `Install.exe`, `Install.msi`)
  2. `Setup.*` (e.g., `Setup.exe`, `Setup.msi`)
  3. `Installer.msi`
  4. Any `.msi` file
  5. Any `.exe` file
- Executes first match
- If no installer found, opens Windows Explorer to the folder

**Use case:** General-purpose testing of installers, most common scenario

---

### Std-File.ps1

**Pattern:** Used for individual file execution (not folder-based)

**Purpose:** Executes specific file types with appropriate handlers

**Behavior:**
- Called when you select a specific file via **[File...]** button
- Handles different file types:
  - `.exe`, `.msi`, `.msix`, `.appx`, `.appxbundle` → Direct execution
  - `.ps1` → PowerShell execution
  - `.cmd`, `.bat` → Batch execution
  - `.py` → Python execution (auto-installs Python)
  - `.ahk` → AutoHotkey execution (auto-installs AHK)
  - `.au3` → AutoIt execution
  - `.js` → JavaScript execution
  - `.intunewin` → IntuneWinAppUtilDecoder extraction
  - `*.*` → Let Windows decide (e.g., `.reg` files)

**Use case:** Testing specific files directly

**Note:** This script uses `[CmdletBinding()]` and `param()` blocks, so it's called as a separate script file (not run inline like other default scripts).

## Custom Scripts

You can create your own scripts for custom scenarios.

### Creating Custom Scripts

**Step 1: Create Script File**

Create a `.ps1` file in the `wsb\` directory:

**Example: `wsb\MyInstaller.ps1`**
```powershell
# My Custom Installer Script
# Runs custom installation logic

$sandboxPath = "$env:USERPROFILE\Desktop\$SandboxFolderName"

Write-Host "Running custom installer from: $sandboxPath" -ForegroundColor Green

# Find and run the installer
$installer = Get-ChildItem -Path $sandboxPath -Filter "MyApp-*.exe" | Select-Object -First 1

if ($installer) {
	Write-Host "Installing: $($installer.Name)" -ForegroundColor Cyan
	Start-Process $installer.FullName -ArgumentList "/S" -Wait
	Write-Host "Installation complete!" -ForegroundColor Green
} else {
	Write-Host "No installer found!" -ForegroundColor Red
}
```

**Step 2: Add Mapping**

Edit `wsb\script-mappings.txt` and add your pattern:

```
# Custom mapping
MyApp-*.exe = MyInstaller.ps1
```

**Step 3: Test**

1. Select a folder containing `MyApp-v1.0.exe`
2. SandboxStart automatically loads `MyInstaller.ps1`
3. Click OK to test

### Custom Script Best Practices

**Always use `$SandboxFolderName` variable:**
```powershell
# CORRECT - uses variable (replaced at runtime)
$sandboxPath = "$env:USERPROFILE\Desktop\$SandboxFolderName"

# INCORRECT - hardcoded name (won't work)
$sandboxPath = "$env:USERPROFILE\Desktop\MyFolder"
```

**Use absolute paths inside sandbox:**
```powershell
# Sandbox desktop path (always the same)
$desktopPath = "C:\Users\WDAGUtilityAccount\Desktop"
$sandboxPath = "$desktopPath\$SandboxFolderName"
```

**Provide user feedback:**
```powershell
Write-Host "Starting custom script..." -ForegroundColor Green
Write-Host "Folder: $sandboxPath" -ForegroundColor Cyan
```

**Handle errors gracefully:**
```powershell
if (-not (Test-Path $sandboxPath)) {
	Write-Host "ERROR: Folder not found!" -ForegroundColor Red
	return
}
```

## Script Mappings File

The `wsb\script-mappings.txt` file defines pattern → script associations.

### File Format

```
# Comment lines start with #
FilePattern = ScriptToExecute.ps1
```

### Default Mappings

**Created on first run:**
```
# Default script mappings
InstallWSB.cmd = Std-WAU.ps1
*.installer.yaml = Std-Manifest.ps1
*.* = Std-Install.ps1
```

### Editing Mappings

**Method 1: Via GUI**

1. Click **[&#x270E;] Edit mappings...** button in script editor toolbar
2. Mappings file opens in default text editor
3. Add/edit/remove mappings
4. Save and close
5. Restart SandboxStart to apply changes

**Method 2: Via External Editor**

1. Open `wsb\script-mappings.txt` in any text editor
2. Modify mappings
3. Save
4. Restart SandboxStart

### Example Custom Mappings

```
# WAU installation
InstallWSB.cmd = Std-WAU.ps1

# WinGet manifests
*.installer.yaml = Std-Manifest.ps1

# Custom installers
MyApp-*.exe = MyAppInstaller.ps1
Test-*.zip = ExtractAndTest.ps1
build-*.ps1 = RunBuildScript.ps1

# Fallback (must be last)
*.* = Std-Install.ps1
```

### Pattern Syntax

**Wildcards:**
- `*` - Matches any characters
- `?` - Matches single character
- `*.*` - Matches all files with extension

**Examples:**
- `Install*.exe` - Matches `Install.exe`, `Install_v2.exe`, `InstallMyApp.exe`
- `Setup.???` - Matches `Setup.exe`, `Setup.msi`, but not `Setup.msix`
- `*.installer.yaml` - Matches any WinGet installer manifest

## Custom Override for Default Scripts

You can override **any** default script (Std-\*.ps1) by adding a `# CUSTOM OVERRIDE` header.

### Why Custom Override?

**Use cases:**
- Customize default script behavior without creating new script
- Add logging, error handling, or custom processing
- Protect your changes from GitHub sync overwrites

### How to Create Custom Override

#### For Std-Install.ps1, Std-Manifest.ps1, Std-WAU.ps1

**Method 1: Via GUI (Recommended)**

1. Select a folder to load the default script
2. Script appears in editor (e.g., Std-Install.ps1)
3. Add `# CUSTOM OVERRIDE` as the **first line**
4. Add a descriptive comment on line 2
5. Make your changes
6. Click **Save** (now enabled because of custom header)
7. Script is saved and protected from GitHub sync

**Method 2: Via Load Button**

1. Click **[Load...]** button
2. Navigate to `wsb\Std-[ScriptName].ps1`
3. Add `# CUSTOM OVERRIDE` as first line
4. Modify the script
5. Click **Save** or **Save as...**

**Method 3: Via External Editor**

1. Open `wsb\Std-[ScriptName].ps1` in text editor
2. Add `# CUSTOM OVERRIDE` as first line
3. Make changes
4. Save (use UTF-8 encoding with CRLF line endings)

#### For Std-File.ps1 (Special Handling)

Std-File.ps1 requires different handling because it uses `[CmdletBinding()]` and `param()` blocks.

**Method: Via GUI or External Editor**

1. Open `wsb\Std-File.ps1` in text editor (or via **[Load...]** button)
2. Add `# CUSTOM OVERRIDE` as first line
3. Modify file type handlers as needed
4. Save changes

**When you select a file:**
- GUI detects custom header
- Status shows "using CUSTOM Std-File.ps1"
- Wrapper script is shown in editor (not full custom script)
- Custom script will execute in sandbox with proper parameters

### Example Custom Override

**Original Std-Install.ps1:**
```powershell
# Std-Install.ps1 - Universal smart installer
$sandboxPath = "$env:USERPROFILE\Desktop\$SandboxFolderName"
# ... rest of script
```

**Custom Override Version:**
```powershell
# CUSTOM OVERRIDE
# My custom installer with logging
# Std-Install.ps1 - Universal smart installer

# Enable logging
$logFile = "$env:USERPROFILE\Desktop\InstallLog.txt"
Start-Transcript -Path $logFile

$sandboxPath = "$env:USERPROFILE\Desktop\$SandboxFolderName"

# Custom logic: check for specific file first
$specialInstaller = Get-ChildItem -Path $sandboxPath -Filter "MySpecialSetup.exe" | Select-Object -First 1

if ($specialInstaller) {
	Write-Host "Running special installer: $($specialInstaller.Name)" -ForegroundColor Magenta
	Start-Process $specialInstaller.FullName -ArgumentList "/silent" -Wait
} else {
	# Fall back to original logic
	# ... (rest of original Std-Install.ps1 code)
}

Stop-Transcript
```

### GitHub Sync Protection

The sync system checks for the regex pattern `^\s*#\s*CUSTOM\s+OVERRIDE` and skips syncing if found.

**Supported header formats:**
- `# CUSTOM OVERRIDE` (standard)
- `#CUSTOM OVERRIDE` (no space after #)
- `  # CUSTOM OVERRIDE` (leading whitespace)

### Reverting to Default

**Method 1: Delete File**
- Delete `wsb\Std-[ScriptName].ps1`
- GitHub sync re-downloads default on next GUI run

**Method 2: Remove Header**
- Remove `# CUSTOM OVERRIDE` line
- GitHub sync overwrites on next run

## The $SandboxFolderName Variable

All scripts (default and custom) use the special `$SandboxFolderName` variable.

### Why This Variable Exists

**Problem:** Folder names are unknown at script creation time
- User can select any folder (e.g., `C:\Downloads\MyApp`)
- Sandbox Folder Name can be customized in GUI
- Drive roots are renamed (e.g., `D:\` → `Drive_D`)

**Solution:** Use placeholder variable replaced at runtime

### How It Works

**At runtime:**
1. User selects folder or enters custom name
2. SandboxStart reads the script file
3. `$SandboxFolderName` is replaced with actual folder name
4. Modified script is executed in sandbox

**Example transformation:**

**Original script (in wsb\Std-Install.ps1):**
```powershell
$sandboxPath = "$env:USERPROFILE\Desktop\$SandboxFolderName"
```

**Runtime (user selected folder "MyTestApp"):**
```powershell
$sandboxPath = "$env:USERPROFILE\Desktop\MyTestApp"
```

### Usage in Custom Scripts

**Always use this pattern:**
```powershell
# Correct - uses variable
$sandboxPath = "$env:USERPROFILE\Desktop\$SandboxFolderName"

# Correct - alternative
$desktopPath = "C:\Users\WDAGUtilityAccount\Desktop"
$folder = "$desktopPath\$SandboxFolderName"
```

**Never hardcode folder names:**
```powershell
# WRONG - hardcoded name
$sandboxPath = "$env:USERPROFILE\Desktop\MyFolder"

# WRONG - won't work for different folder selections
$folder = "C:\Users\WDAGUtilityAccount\Desktop\TestFolder"
```

### Special Characters

The variable supports international characters and spaces:

**Examples:**
- `Testmäp` (Swedish characters)
- `My Test Folder` (spaces)
- `測試文件夾` (Chinese characters)
- `Тестовая папка` (Russian characters)

**Important:** Scripts must be saved with UTF-8 encoding to preserve these characters correctly.

## Next Steps

- See [User Guide](User-Guide) for practical examples
- Learn about [Package List System](Package-List-System) for WinGet package management
- Explore [Developer Guide](Developer-Guide) for contributing custom scripts
- Check [FAQ](FAQ) for common questions
