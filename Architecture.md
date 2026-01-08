# Architecture

Technical deep dive into SandboxStart's internal architecture and design.

## Table of Contents

- [Core Entry Point Flow](#core-entry-point-flow)
- [Script Mapping System Internals](#script-mapping-system-internals)
- [Sandbox Execution Flow](#sandbox-execution-flow)
- [WAU Special Handling](#wau-special-handling)
- [Network-Only Mode Implementation](#network-only-mode-implementation)
- [Key Variables Reference](#key-variables-reference)
- [Bootstrap Script Generation](#bootstrap-script-generation)
- [WSB File Structure](#wsb-file-structure)

## Core Entry Point Flow

SandboxStart follows a multi-stage initialization and execution flow.

### Stage 1: SandboxStart.ps1 (Main Launcher)

**Location:** `Source/SandboxStart.ps1`

**Responsibilities:**
1. Load required functions from helper scripts
2. Create/update Start Menu shortcut (follow-script-location feature)
3. Check Windows Sandbox availability
4. Load and execute GUI dialog

**Execution flow:**
```powershell
# Load helper functions
. "$PSScriptRoot\Test-WindowsSandbox.ps1"
. "$PSScriptRoot\Update-StartMenuShortcut.ps1"
. "$PSScriptRoot\shared\SandboxTest.ps1"
. "$PSScriptRoot\shared\Show-SandboxTestDialog.ps1"

# Update shortcut (follow-script-location feature)
$shortcutCreated = Update-StartMenuShortcut

# If shortcut just created, restart from shortcut to show icon
if ($shortcutCreated) {
    # Restart from shortcut
    exit
}

# Check Windows Sandbox availability
if (-not (Test-WindowsSandbox)) {
    # Offer to install
    # Exit if not installed or install fails
}

# Launch GUI dialog
Show-SandboxTestDialog
```

**Key features:**
- **Follow-script-location:** If script folder is moved, running `SandboxStart.ps1` once from new location updates the shortcut automatically
- **Automatic WSB installation:** Prompts user to enable Windows Sandbox feature if not available
- **Icon loading:** Shortcut restart ensures custom icon is displayed

### Stage 2: Test-WindowsSandbox.ps1

**Location:** `Source/Test-WindowsSandbox.ps1`

**Responsibilities:**
1. Detect if Windows Sandbox feature is installed
2. Offer to enable the feature if not installed (requires admin)
3. Handle pending reboot scenarios after feature enablement

**Detection logic:**
```powershell
# Check if Windows Sandbox is available
$feature = Get-WindowsOptionalFeature -Online -FeatureName "Containers-DisposableClientVM"

if ($feature.State -eq "Enabled") {
    return $true
}

# Feature not enabled - offer to install
$result = [System.Windows.Forms.MessageBox]::Show(
    "Windows Sandbox is not enabled. Enable it now?",
    "Windows Sandbox",
    [System.Windows.Forms.MessageBoxButtons]::YesNo,
    [System.Windows.Forms.MessageBoxIcon]::Question
)

if ($result -eq [System.Windows.Forms.DialogResult]::Yes) {
    # Enable feature (requires elevation)
    Enable-WindowsOptionalFeature -Online -FeatureName "Containers-DisposableClientVM" -All -NoRestart

    # Prompt for reboot
    # ...
}
```

**Error handling:**
- Detects if feature is unavailable (Windows Home edition)
- Handles access denied errors (needs elevation)
- Manages pending reboot state

### Stage 3: Update-StartMenuShortcut.ps1

**Location:** `Source/Update-StartMenuShortcut.ps1`

**Responsibilities:**
1. Create Start Menu shortcut on first run
2. Detect when script location changes and update shortcut
3. Return `$true` if shortcut was just created (triggers restart)

**Follow-script-location logic:**
```powershell
$shortcutPath = "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\SandboxStart.lnk"
$scriptPath = $PSScriptRoot

# Check if shortcut exists
if (Test-Path $shortcutPath) {
    # Load existing shortcut
    $shell = New-Object -ComObject WScript.Shell
    $shortcut = $shell.CreateShortcut($shortcutPath)
    $existingTarget = $shortcut.TargetPath

    # Check if script location changed
    $currentTarget = "powershell.exe"
    $currentArgs = "-ExecutionPolicy Bypass -File `"$scriptPath\SandboxStart.ps1`""

    if ($shortcut.Arguments -ne $currentArgs) {
        # Script location changed - update shortcut
        $shortcut.Arguments = $currentArgs
        $shortcut.IconLocation = "$scriptPath\startmenu-icon.ico"
        $shortcut.Save()

        return $false  # Shortcut updated, no restart needed
    }
} else {
    # Create new shortcut
    $shell = New-Object -ComObject WScript.Shell
    $shortcut = $shell.CreateShortcut($shortcutPath)
    $shortcut.TargetPath = "powershell.exe"
    $shortcut.Arguments = "-ExecutionPolicy Bypass -File `"$scriptPath\SandboxStart.ps1`""
    $shortcut.IconLocation = "$scriptPath\startmenu-icon.ico"
    $shortcut.WorkingDirectory = $scriptPath
    $shortcut.Save()

    return $true  # Shortcut created, restart from shortcut to show icon
}
```

**Benefits:**
- No manual shortcut editing when script is moved
- Icon always displays correctly
- Seamless user experience

### Stage 4: Show-SandboxTestDialog.ps1 (GUI)

**Location:** `Source/shared/Show-SandboxTestDialog.ps1`

**Responsibilities:**
1. Display Windows Forms dialog for configuration
2. Handle script mapping logic (pattern matching from `wsb/script-mappings.txt`)
3. Download default scripts from GitHub when needed
4. Validate user input
5. Call `SandboxTest` function with configured parameters

**GUI initialization:**
```powershell
# Create form
$form = New-Object System.Windows.Forms.Form
$form.Text = "SandboxStart"
$form.Size = New-Object System.Drawing.Size(465, 740)
$form.StartPosition = "CenterScreen"

# Add controls (folder mapping, package lists, WinGet options, etc.)
# ...

# Handle folder selection
$btnFolder.Add_Click({
    $folderBrowser = New-Object System.Windows.Forms.FolderBrowserDialog
    if ($folderBrowser.ShowDialog() -eq [System.Windows.Forms.DialogResult]::OK) {
        $selectedFolder = $folderBrowser.SelectedPath
        $txtFolder.Text = $selectedFolder

        # Auto-populate sandbox folder name
        $txtSandboxFolderName.Text = Split-Path $selectedFolder -Leaf

        # Load script based on mappings
        $script = Select-ScriptForFolder -FolderPath $selectedFolder
        if ($script) {
            $txtScript.Text = Get-Content $script -Raw
        }
    }
})
```

**Script mapping integration:**
```powershell
# Select-ScriptForFolder function
function Select-ScriptForFolder {
    param([string]$FolderPath)

    # Read script mappings
    $mappings = Get-ScriptMappings

    # Scan folder for files
    $files = Get-ChildItem $FolderPath

    # Match against patterns
    foreach ($mapping in $mappings) {
        $pattern = $mapping.Pattern
        $script = $mapping.Script

        foreach ($file in $files) {
            if ($file.Name -like $pattern) {
                # Pattern match found

                # Download default script if needed
                if ($script -like "Std-*.ps1") {
                    Download-DefaultScript -ScriptName $script
                }

                return "$PSScriptRoot\..\wsb\$script"
            }
        }
    }

    return $null
}
```

**High-DPI scrollbar handling:**
```powershell
# Form.Load event
$form.Add_Load({
    # Capture final Y position
    $finalY = $y

    # Detect screen working area
    $screen = [System.Windows.Forms.Screen]::FromControl($form)
    $workingArea = $screen.WorkingArea.Height

    # Calculate content height
    $contentHeight = $finalY + 50

    # Enable AutoScroll if content exceeds working area
    if ($contentHeight -gt $workingArea) {
        $form.AutoScroll = $true
        $form.AutoScrollMinSize = New-Object System.Drawing.Size(($controlWidth - 17), $contentHeight)
        $form.ClientSize = New-Object System.Drawing.Size(($form.ClientSize.Width - 17), $workingArea)
    }
})
```

### Stage 5: SandboxTest.ps1 (Core Sandbox Function)

**Location:** `Source/shared/SandboxTest.ps1`

**Responsibilities:**
1. Download and cache WinGet CLI and dependencies
2. Generate Windows Sandbox configuration (`.wsb` XML file)
3. Create bootstrap script executed inside sandbox
4. Launch Windows Sandbox with configured parameters
5. Handle network-only mode (`$SkipWinGetInstallation` parameter)

**Function signature:**
```powershell
function SandboxTest {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$FolderToMap,

        [string]$SandboxFolderName,
        [string]$Script,
        [string]$PackageList,
        [string]$WinGetVersion,
        [switch]$Prerelease,
        [switch]$Clean,
        [switch]$Verbose,
        [switch]$SkipWinGetInstallation,
        [ValidateSet("Enable", "Disable")]
        [string]$Networking = "Disable",
        [int]$MemoryInMB = 4096,
        [ValidateSet("Default", "Enable", "Disable")]
        [string]$vGPU = "Default",
        [bool]$ReadOnly = $false
    )

    # Implementation
}
```

**Execution flow:**
1. Validate parameters
2. Download WinGet dependencies (if networking enabled and not skipped)
3. Generate bootstrap script
4. Create `.wsb` configuration file
5. Kill existing sandbox processes
6. Launch sandbox with configuration

## Script Mapping System Internals

The script mapping system uses pattern matching to automatically select scripts.

### Mapping File Format

**Location:** `wsb/script-mappings.txt`

**Format:**
```
# Comment lines start with #
FilePattern = ScriptToExecute.ps1
```

**Example:**
```
# Default script mappings
InstallWSB.cmd = Std-WAU.ps1
*.installer.yaml = Std-Manifest.ps1
*.* = Std-Install.ps1
```

### Pattern Matching Algorithm

**Implementation:**
```powershell
function Get-ScriptMappings {
    $mappingsFile = "$PSScriptRoot\..\wsb\script-mappings.txt"

    if (-not (Test-Path $mappingsFile)) {
        # Create default mappings
        $defaultMappings = @"
# Default script mappings
InstallWSB.cmd = Std-WAU.ps1
*.installer.yaml = Std-Manifest.ps1
*.* = Std-Install.ps1
"@
        $defaultMappings | Out-File $mappingsFile -Encoding ASCII
    }

    # Parse mappings
    $mappings = @()
    Get-Content $mappingsFile | ForEach-Object {
        $line = $_.Trim()

        # Skip comments and empty lines
        if ($line -match '^#' -or $line -eq '') {
            return
        }

        # Parse pattern = script
        if ($line -match '^\s*(.+?)\s*=\s*(.+?)\s*$') {
            $mappings += @{
                Pattern = $matches[1]
                Script = $matches[2]
            }
        }
    }

    return $mappings
}
```

**Matching logic:**
```powershell
function Select-ScriptForFolder {
    param([string]$FolderPath)

    $mappings = Get-ScriptMappings
    $files = Get-ChildItem $FolderPath

    # Evaluate patterns from top to bottom
    foreach ($mapping in $mappings) {
        $pattern = $mapping.Pattern
        $script = $mapping.Script

        # Check if any file matches pattern
        foreach ($file in $files) {
            if ($file.Name -like $pattern) {
                # First match wins
                return "$PSScriptRoot\..\wsb\$script"
            }
        }
    }

    return $null
}
```

**Pattern evaluation order:**
1. Patterns are evaluated from **top to bottom**
2. **First match wins** (stops evaluation)
3. More specific patterns should be at the top
4. Generic patterns (like `*.*`) should be at the bottom

**Example evaluation:**
```
Folder contains: MyApp.installer.yaml, Setup.exe, README.md

Pattern evaluation:
1. InstallWSB.cmd = Std-WAU.ps1       → No match (file not found)
2. *.installer.yaml = Std-Manifest.ps1 → MATCH! (MyApp.installer.yaml found)
3. *.* = Std-Install.ps1               → Not evaluated (already matched)

Result: Std-Manifest.ps1 is loaded
```

### Default Script Synchronization

**GitHub sync logic:**
```powershell
function Download-DefaultScript {
    param([string]$ScriptName)

    $localPath = "$PSScriptRoot\..\wsb\$ScriptName"

    # Check for CUSTOM OVERRIDE header
    if (Test-Path $localPath) {
        $firstLine = Get-Content $localPath -First 1
        if ($firstLine -match '^\s*#\s*CUSTOM\s+OVERRIDE') {
            # Skip download - user has customized
            return
        }
    }

    # Download from GitHub
    $owner = "KnifMelti"
    $repo = "SandboxStart"
    $path = "Source/assets/scripts/$ScriptName"

    $content = Get-GitHubFileContent -Owner $owner -Repo $repo -Path $path

    if ($content) {
        # Compare with local version
        if (Test-Path $localPath) {
            $localContent = Get-Content $localPath -Raw
            if ($localContent -eq $content) {
                # Same content - skip download
                return
            }
        }

        # Save to local
        $content | Out-File $localPath -Encoding UTF8
    }
}
```

## Sandbox Execution Flow

When sandbox launches, a multi-phase initialization occurs inside the sandbox.

### Phase 1: Pre-Install Initialization

**Embedded in bootstrap script (runs first):**

```powershell
# Pre-Install Initialization
Write-Host "Initializing sandbox environment..." -ForegroundColor Cyan

# Sync dark mode settings from host
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize" `
    -Name "AppsUseLightTheme" -Value PLACEHOLDER_APPS_LIGHT_THEME
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize" `
    -Name "SystemUsesLightTheme" -Value PLACEHOLDER_SYSTEM_LIGHT_THEME

# Enable clipboard history
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Clipboard" `
    -Name "EnableClipboardHistory" -Value 1 -Type DWord -Force

# Create desktop shortcuts
Add-Shortcut "https://live.sysinternals.com" "$env:USERPROFILE\Desktop\Sysinternals Live.lnk"
Add-Shortcut "https://www.nirsoft.net/" "$env:USERPROFILE\Desktop\NirSoft Utilities.lnk"
# ... (more shortcuts)

# Configure Explorer settings
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" `
    -Name "Hidden" -Value 1  # Show hidden files
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" `
    -Name "HideFileExt" -Value 0  # Show file extensions

# Set PowerShell execution policy to Bypass
Set-ExecutionPolicy Bypass -Scope CurrentUser -Force
```

**Placeholder replacement:**
- `PLACEHOLDER_APPS_LIGHT_THEME` → Actual value from host registry (0 or 1)
- `PLACEHOLDER_SYSTEM_LIGHT_THEME` → Actual value from host registry (0 or 1)

### Phase 2: WinGet Installation

**Only if networking enabled AND `$SkipWinGetInstallation` is false:**

```powershell
if (($Networking -eq "Enable") -and -not $SkipWinGetInstallation) {
    Write-Host "Installing WinGet..." -ForegroundColor Yellow

    # Extract dependencies from cached ZIP files
    Expand-Archive -Path "C:\Users\WDAGUtilityAccount\Desktop\SandboxTest\VCLibs.zip" -DestinationPath "C:\Temp\VCLibs"
    Expand-Archive -Path "C:\Users\WDAGUtilityAccount\Desktop\SandboxTest\UI.Xaml.zip" -DestinationPath "C:\Temp\UI.Xaml"

    # Install dependencies
    Add-AppxPackage "C:\Temp\VCLibs\*.appx"
    Add-AppxPackage "C:\Temp\UI.Xaml\*.appx"

    # Install WinGet CLI
    Add-AppxPackage "C:\Users\WDAGUtilityAccount\Desktop\SandboxTest\Microsoft.DesktopAppInstaller.msixbundle"

    # Apply WinGet settings
    $settingsPath = "$env:LOCALAPPDATA\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\LocalState\settings.json"
    $settings = @{
        "experimentalFeatures" = @{
            "localManifestFiles" = $true
        }
        "installBehavior" = @{
            "disableInstallNotes" = $true
        }
        "source" = @{
            "autoUpdateIntervalInMinutes" = 0
        }
        "telemetry" = @{
            "disable" = $true
        }
    }
    $settings | ConvertTo-Json -Depth 10 | Out-File $settingsPath -Encoding UTF8
}
```

**Fallback mechanism:**
If `Add-AppxPackage` fails, falls back to PowerShell module method:
```powershell
Install-Module -Name Microsoft.WinGet.Client -Force -Scope CurrentUser
Import-Module Microsoft.WinGet.Client
```

### Phase 3: Package Installation

**Only if package list specified and WinGet is installed:**

```powershell
if (Test-Path "C:\Users\WDAGUtilityAccount\Desktop\SandboxTest\packages.txt") {
    Write-Host "Installing packages..." -ForegroundColor Green

    $packages = Get-Content "C:\Users\WDAGUtilityAccount\Desktop\SandboxTest\packages.txt" | Where-Object {
        $_.Trim() -ne '' -and -not $_.Trim().StartsWith('#')
    }

    foreach ($package in $packages) {
        Write-Host "Installing $package..." -ForegroundColor Cyan
        winget install --id $package --silent --accept-source-agreements --accept-package-agreements
    }
}
```

**Installation order:**
1. AutoInstall packages (if AutoInstall.txt exists and not empty)
2. Selected package list (if any)

### Phase 4: User Script Execution

```powershell
# Execute user script
if (Test-Path "C:\Users\WDAGUtilityAccount\Desktop\SandboxTest\BoundParameterScript.ps1") {
    Write-Host "Executing user script..." -ForegroundColor Magenta
    & "C:\Users\WDAGUtilityAccount\Desktop\SandboxTest\BoundParameterScript.ps1"
}
```

**BoundParameterScript.ps1:**
- Contains pre-install initialization + user script
- Generated by `SandboxTest.ps1` before launching sandbox
- `$SandboxFolderName` variable is replaced with actual folder name

### Phase 5: Cleanup

```powershell
# Remove temporary files
Remove-Item "C:\Users\WDAGUtilityAccount\Desktop\SandboxTest\Std-File.ps1" -ErrorAction SilentlyContinue
Remove-Item "C:\Users\WDAGUtilityAccount\Desktop\SandboxTest\packages.txt" -ErrorAction SilentlyContinue

# Wait for keypress (if Verbose mode)
if ($Verbose) {
    Read-Host "Press Enter to close sandbox..."
}
```

## WAU Special Handling

WAU (Winget-AutoUpdate) requires special two-phase initialization.

### Problem

WAU installation path is unknown until installation completes:
- Can't create shortcuts before installation
- Can't configure AdvancedRun before installation
- Need to wait for installation to finish

### Solution: Two-Phase Initialization

**Phase 1: Standard pre-install (before WAU installation):**
- Sync dark mode
- Enable clipboard history
- Create standard desktop shortcuts (Sysinternals, NirSoft, etc.)
- Configure Explorer settings

**Phase 2: Post-install (after WAU installation completes):**
- Wait for WAU installation to complete (poll registry + file system)
- Create shortcut to WAU installation directory
- Configure Registry Editor favorites
- Create AdvancedRun config for testing WAU

### Implementation

**Detection:**
```powershell
# Detect WAU installation
if ($selectedFiles -contains "InstallWSB.cmd") {
    $isWAUInstallation = $true
}
```

**Wait for installation:**
```powershell
# Embedded in user script
Write-Host "Waiting for WAU installation to complete..." -ForegroundColor Yellow

$timeout = 300  # 5 minutes
$elapsed = 0
$interval = 5   # Check every 5 seconds

while ($elapsed -lt $timeout) {
    # Check registry
    $wauReg = Get-ItemProperty "HKLM:\SOFTWARE\Romanitho\Winget-AutoUpdate" -ErrorAction SilentlyContinue

    # Check file system
    $wauPath = "C:\ProgramData\Winget-AutoUpdate"
    $wauExe = "$wauPath\Winget-AutoUpdate.exe"

    if ($wauReg -and (Test-Path $wauExe)) {
        Write-Host "WAU installation detected!" -ForegroundColor Green
        break
    }

    Start-Sleep -Seconds $interval
    $elapsed += $interval
}
```

**Post-install configuration:**
```powershell
# Create shortcut to WAU folder
$wauPath = "C:\ProgramData\Winget-AutoUpdate"
Add-Shortcut $wauPath "$env:USERPROFILE\Desktop\WAU Folder.lnk"

# Configure Registry Editor favorites
$regFavPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Applets\Regedit\Favorites"
New-Item -Path $regFavPath -Force | Out-Null
New-ItemProperty -Path $regFavPath -Name "WAU" -Value "HKLM\SOFTWARE\Romanitho\Winget-AutoUpdate" -Force

# Create AdvancedRun config
$advRunConfig = @"
[AdvancedRun]
CommandLine="C:\ProgramData\Winget-AutoUpdate\Winget-AutoUpdate.exe"
RunAs=System
"@
$advRunConfig | Out-File "$env:USERPROFILE\Desktop\WAU-AdvancedRun.cfg" -Encoding ASCII
```

## Network-Only Mode Implementation

Network-only mode enables networking without WinGet installation.

### Parameter Implementation

**SandboxTest.ps1:**
```powershell
[switch]$SkipWinGetInstallation
```

**GUI (Show-SandboxTestDialog.ps1):**
```powershell
# Checkbox in Runtime Options section
$chkSkipWinGet = New-Object System.Windows.Forms.CheckBox
$chkSkipWinGet.Text = "Skip WinGet installation (network only mode)"
$chkSkipWinGet.Enabled = $false  # Disabled by default

# Enable/disable based on networking checkbox
$chkNetworking.Add_CheckedChanged({
    $chkSkipWinGet.Enabled = $chkNetworking.Checked
    if (-not $chkNetworking.Checked) {
        $chkSkipWinGet.Checked = $false
    }
})
```

### Code Conditions

All WinGet operations are guarded by:
```powershell
if (($Networking -eq "Enable") -and -not $SkipWinGetInstallation) {
    # WinGet download
    # WinGet installation
    # WinGet configuration
    # Package installation
}
```

**Preserved in network-only mode:**
```powershell
# Pre-install initialization (always runs)
# - Dark mode sync
# - Clipboard history
# - Desktop shortcuts
# - Explorer settings
# - PowerShell execution policy

# User script execution (always runs if provided)
```

### Three Operating Modes

| Mode | Networking | Skip WinGet | Condition |
|------|-----------|-------------|-----------|
| **Full Offline** | Disabled | N/A (disabled) | `$Networking -eq "Disable"` |
| **Network Only** | Enabled | Checked | `$Networking -eq "Enable" -and $SkipWinGetInstallation` |
| **Full Install** | Enabled | Unchecked | `$Networking -eq "Enable" -and -not $SkipWinGetInstallation"` |

**Startup time comparison:**
- Full Offline: ~25-30 seconds (no network, no WinGet)
- Network Only: ~25-30 seconds (network enabled, no WinGet)
- Full Install: ~45 seconds (network + WinGet + packages)

## Key Variables Reference

### In SandboxTest.ps1

**Script-scoped variables:**

```powershell
# Sandbox desktop folder (always the same)
$script:SandboxDesktopFolder = "C:\Users\WDAGUtilityAccount\Desktop"

# Desktop path inside sandbox where mapped folder appears
$script:SandboxWorkingDirectory = "$script:SandboxDesktopFolder\$SandboxFolderName"

# Host folder path being mapped into sandbox
$script:PrimaryMappedFolder = $FolderToMap

# Name of folder on sandbox desktop (auto-generated or user-specified)
# Used throughout scripts as placeholder variable
$SandboxFolderName = $SandboxFolderName

# Host cache folder for WinGet dependencies and bootstrap scripts
$script:TestDataFolder = "$env:LOCALAPPDATA\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest"

# Path to generated .wsb configuration file
$script:ConfigurationFile = "$script:TestDataFolder\SandboxTest-$SandboxFolderName.wsb"
```

### Placeholder Variables in Scripts

Default scripts use placeholder variables that are replaced at runtime:

**$SandboxFolderName:**
```powershell
# In Std-Install.ps1 (before replacement)
$sandboxPath = "$env:USERPROFILE\Desktop\$SandboxFolderName"

# At runtime (user selected folder "MyTestApp")
$sandboxPath = "$env:USERPROFILE\Desktop\MyTestApp"
```

**PLACEHOLDER_APPS_LIGHT_THEME:**
```powershell
# In bootstrap script (before replacement)
Set-ItemProperty -Path "HKCU:\...\Personalize" -Name "AppsUseLightTheme" -Value PLACEHOLDER_APPS_LIGHT_THEME

# At runtime (host has dark mode, value = 0)
Set-ItemProperty -Path "HKCU:\...\Personalize" -Name "AppsUseLightTheme" -Value 0
```

**PLACEHOLDER_SYSTEM_LIGHT_THEME:**
```powershell
# In bootstrap script (before replacement)
Set-ItemProperty -Path "HKCU:\...\Personalize" -Name "SystemUsesLightTheme" -Value PLACEHOLDER_SYSTEM_LIGHT_THEME

# At runtime (host has dark mode, value = 0)
Set-ItemProperty -Path "HKCU:\...\Personalize" -Name "SystemUsesLightTheme" -Value 0
```

### Variable Replacement Logic

**Implementation:**
```powershell
# Read user script
$userScript = Get-Content $Script -Raw

# Replace placeholder variables
$userScript = $userScript.Replace('$SandboxFolderName', $SandboxFolderName)

# Read theme settings from host
$appsLightTheme = Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize" -Name "AppsUseLightTheme" | Select-Object -ExpandProperty AppsUseLightTheme
$systemLightTheme = Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize" -Name "SystemUsesLightTheme" | Select-Object -ExpandProperty SystemUsesLightTheme

# Replace theme placeholders
$bootstrapScript = $bootstrapScript.Replace('PLACEHOLDER_APPS_LIGHT_THEME', $appsLightTheme)
$bootstrapScript = $bootstrapScript.Replace('PLACEHOLDER_SYSTEM_LIGHT_THEME', $systemLightTheme)
```

## Bootstrap Script Generation

The bootstrap script is dynamically generated and executed inside the sandbox.

### Structure

```powershell
# Bootstrap script structure
$bootstrapScript = @"
# Pre-Install Initialization
Write-Host "Initializing sandbox environment..." -ForegroundColor Cyan

# Sync dark mode
Set-ItemProperty -Path "HKCU:\...\Personalize" -Name "AppsUseLightTheme" -Value $appsLightTheme
Set-ItemProperty -Path "HKCU:\...\Personalize" -Name "SystemUsesLightTheme" -Value $systemLightTheme

# Enable clipboard history
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Clipboard" -Name "EnableClipboardHistory" -Value 1 -Type DWord -Force

# Create desktop shortcuts
# ... (shortcut creation code)

# Configure Explorer settings
# ... (Explorer settings code)

# Set PowerShell execution policy
Set-ExecutionPolicy Bypass -Scope CurrentUser -Force

# WinGet Installation (if networking enabled and not skipped)
if ((\$Networking -eq "Enable") -and -not \$SkipWinGetInstallation) {
    # ... (WinGet installation code)
}

# Package Installation (if package list specified)
# ... (package installation code)

# User Script Execution
& "C:\Users\WDAGUtilityAccount\Desktop\SandboxTest\BoundParameterScript.ps1"

# Cleanup
# ... (cleanup code)

# Wait for keypress (if Verbose)
if (\$Verbose) {
    Read-Host "Press Enter to close sandbox..."
}
"@
```

### Writing to Files

**Bootstrap script:**
```powershell
# Write bootstrap script to file
$bootstrapScriptPath = "$script:TestDataFolder\SandboxTest.ps1"
$bootstrapScript | Out-File $bootstrapScriptPath -Encoding UTF8
```

**User script (BoundParameterScript.ps1):**
```powershell
# Combine pre-install + user script
$boundScript = $preInstallScript + "`n`n" + $userScript

# Write to file
$boundScriptPath = "$script:TestDataFolder\BoundParameterScript.ps1"
$boundScript | Out-File $boundScriptPath -Encoding UTF8
```

**Package list:**
```powershell
# Write package list to file
if ($PackageList) {
    $packageListPath = "$script:TestDataFolder\packages.txt"
    Get-Content $PackageList | Out-File $packageListPath -Encoding ASCII
}
```

## WSB File Structure

The `.wsb` file is an XML configuration file for Windows Sandbox.

### XML Structure

```xml
<Configuration>
  <Networking>Enable|Disable</Networking>
  <MemoryInMB>4096</MemoryInMB>
  <vGPU>Default|Enable|Disable</vGPU>
  <MappedFolders>
    <MappedFolder>
      <HostFolder>C:\Path\To\Folder</HostFolder>
      <SandboxFolder>C:\Users\WDAGUtilityAccount\Desktop\FolderName</SandboxFolder>
      <ReadOnly>false</ReadOnly>
    </MappedFolder>
    <!-- More mapped folders... -->
  </MappedFolders>
  <LogonCommand>
    <Command>PowerShell Start-Process PowerShell -WindowStyle Maximized -ArgumentList '-ExecutionPolicy Bypass -File "C:\Users\WDAGUtilityAccount\Desktop\SandboxTest\SandboxTest.ps1"'</Command>
  </LogonCommand>
</Configuration>
```

### Generation Logic

```powershell
# Create .wsb configuration
$wsbConfig = @"
<Configuration>
  <Networking>$Networking</Networking>
  <MemoryInMB>$MemoryInMB</MemoryInMB>
  <vGPU>$vGPU</vGPU>
  <MappedFolders>
    <!-- Primary mapped folder -->
    <MappedFolder>
      <HostFolder>$PrimaryMappedFolder</HostFolder>
      <SandboxFolder>$script:SandboxWorkingDirectory</SandboxFolder>
      <ReadOnly>$ReadOnly</ReadOnly>
    </MappedFolder>

    <!-- Cache folder (for WinGet dependencies and scripts) -->
    <MappedFolder>
      <HostFolder>$script:TestDataFolder</HostFolder>
      <SandboxFolder>C:\Users\WDAGUtilityAccount\Desktop\SandboxTest</SandboxFolder>
      <ReadOnly>true</ReadOnly>
    </MappedFolder>
  </MappedFolders>
  <LogonCommand>
    <Command>PowerShell Start-Process PowerShell -WindowStyle Maximized -ArgumentList '-ExecutionPolicy Bypass -File "C:\Users\WDAGUtilityAccount\Desktop\SandboxTest\SandboxTest.ps1"'</Command>
  </LogonCommand>
</Configuration>
"@

# Write .wsb file (UTF-8 with BOM for XML parsing with international characters)
$wsbConfig | Out-File $script:ConfigurationFile -Encoding UTF8
```

### Mapped Folders

**Primary mapped folder:**
- Host path: User-selected folder (e.g., `C:\Downloads\MyApp`)
- Sandbox path: `C:\Users\WDAGUtilityAccount\Desktop\$SandboxFolderName`
- Read-only: User-configured (default: false)

**Cache folder:**
- Host path: `%LOCALAPPDATA%\...\SandboxTest`
- Sandbox path: `C:\Users\WDAGUtilityAccount\Desktop\SandboxTest`
- Read-only: true (always)
- Contains: WinGet dependencies, bootstrap scripts, package lists

### Launching Sandbox

```powershell
# Kill existing sandbox processes (if any)
Get-Process -Name WindowsSandbox -ErrorAction SilentlyContinue | Stop-Process -Force

# Wait for file handles to release
Start-Sleep -Seconds 3

# Launch sandbox with configuration
Start-Process $script:ConfigurationFile
```

**Note:** Windows Sandbox only allows one instance at a time, so existing processes must be killed first.

## Next Steps

- Review [Developer Guide](Developer-Guide) for contribution guidelines
- Check [Use Cases](Use-Cases) for real-world examples
- See [Troubleshooting](Troubleshooting) for debugging techniques
- Explore [Advanced Features](Advanced-Features) for customization options
