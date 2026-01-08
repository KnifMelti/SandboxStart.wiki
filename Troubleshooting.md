# Troubleshooting

This page covers common issues and solutions for SandboxStart.

## Table of Contents

- [Windows Sandbox Issues](#windows-sandbox-issues)
- [Script Execution Issues](#script-execution-issues)
- [WinGet Installation Issues](#winget-installation-issues)
- [Permission Errors](#permission-errors)
- [Package List Issues](#package-list-issues)
- [File Encoding Issues](#file-encoding-issues)
- [International Characters](#international-characters)
- [Common Sandbox Errors](#common-sandbox-errors)
- [Debug Techniques](#debug-techniques)

## Windows Sandbox Issues

### Windows Sandbox Not Available

**Symptom:** Error message "Windows Sandbox is not available on this system"

**Cause:** Windows Sandbox feature is not installed or your Windows edition doesn't support it

**Solution 1: Check Windows Edition**

Windows Sandbox is only available on:
- Windows 10 Pro
- Windows 10 Enterprise
- Windows 10 Education
- Windows 11 Pro
- Windows 11 Enterprise
- Windows 11 Education

**Windows Home edition does NOT support Windows Sandbox.**

Check your Windows edition:
```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion
```

If you have Windows Home, you must upgrade to Pro, Enterprise, or Education.

**Solution 2: Enable Windows Sandbox Feature**

SandboxStart will automatically prompt to enable Windows Sandbox. If this didn't work:

**Via PowerShell (as Administrator):**
```powershell
Enable-WindowsOptionalFeature -Online -FeatureName "Containers-DisposableClientVM" -All
Restart-Computer
```

**Via Windows Features:**
1. Open **Control Panel**
2. Go to **Programs** → **Turn Windows features on or off**
3. Scroll down and check **Windows Sandbox**
4. Click **OK**
5. Restart when prompted

**Solution 3: Enable Virtualization in BIOS**

If installation fails or hangs:
1. Restart computer and enter BIOS/UEFI settings (usually Del, F2, or F12 during boot)
2. Find virtualization settings:
   - Intel: **Intel VT-x** or **Intel Virtualization Technology**
   - AMD: **AMD-V** or **SVM Mode**
3. Enable virtualization
4. Save and exit BIOS
5. Try installing Windows Sandbox again

**Verify virtualization is enabled:**
```powershell
Get-ComputerInfo | Select-Object HyperVisorPresent, HyperVRequirementVirtualizationFirmwareEnabled
```

Both should return `True`.

### Installation Hangs or Fails

**Symptom:** Windows Sandbox installation never completes or fails with error

**Cause 1: Insufficient permissions**

**Solution:** Run PowerShell as Administrator:
```powershell
Start-Process powershell -Verb RunAs
Enable-WindowsOptionalFeature -Online -FeatureName "Containers-DisposableClientVM" -All
```

**Cause 2: Conflicting virtualization software**

**Solution:** Temporarily disable or uninstall other virtualization software:
- VMware Workstation
- VirtualBox
- Hyper-V (if you don't need it)

Then try installing Windows Sandbox again.

**Cause 3: Windows Update required**

**Solution:**
1. Install all pending Windows Updates
2. Restart computer
3. Try installing Windows Sandbox again

### Sandbox Won't Start

**Symptom:** Windows Sandbox doesn't launch or closes immediately

**Cause 1: Pending reboot after feature installation**

**Solution:** Restart computer after enabling Windows Sandbox feature.

**Cause 2: Another sandbox instance is running**

**Solution:** SandboxStart automatically kills existing `WindowsSandbox.exe` processes, but you can manually check:

```powershell
Get-Process -Name WindowsSandbox -ErrorAction SilentlyContinue | Stop-Process -Force
```

Wait 3-5 seconds, then launch again.

**Cause 3: Corrupted .wsb file**

**Solution:** Delete cached configuration file:

```powershell
Remove-Item "$env:LOCALAPPDATA\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\*.wsb" -Force
```

Then launch SandboxStart again.

## Script Execution Issues

### Script Not Running in Sandbox

**Symptom:** Sandbox launches but script doesn't execute or nothing happens

**Cause 1: Script syntax errors**

**Solution:** Validate PowerShell syntax before running:

```powershell
# Test script syntax locally
$scriptPath = "C:\Path\To\YourScript.ps1"
$errors = $null
[void][System.Management.Automation.PSParser]::Tokenize((Get-Content $scriptPath -Raw), [ref]$errors)
if ($errors) { $errors }
```

**Cause 2: $SandboxFolderName variable not used correctly**

**Solution:** Ensure your custom scripts use the variable correctly:

**Correct:**
```powershell
$sandboxPath = "$env:USERPROFILE\Desktop\$SandboxFolderName"
```

**Incorrect:**
```powershell
$sandboxPath = "$env:USERPROFILE\Desktop\MyFolder"  # Hardcoded name
```

**Cause 3: File paths are incorrect**

**Solution:** Inside sandbox, always use sandbox desktop path:

```powershell
# Sandbox desktop is always:
$desktopPath = "C:\Users\WDAGUtilityAccount\Desktop"
$sandboxPath = "$desktopPath\$SandboxFolderName"
```

### Script Runs But Nothing Happens

**Symptom:** Script executes without errors but doesn't perform expected actions

**Solution 1: Use Verbose Mode**

1. Check **Verbose** checkbox in Runtime Options
2. Click **OK** to launch sandbox
3. PowerShell window will show detailed execution output
4. Press any key after script completes to close

**Solution 2: Check Script Logic**

Common issues:
- File not found (check file paths)
- Installer requires silent flag (add `/S` or `/silent`)
- Process exits before completion (add `-Wait` to `Start-Process`)

**Example fix:**
```powershell
# Without -Wait (process starts but script continues)
Start-Process "Setup.exe"

# With -Wait (script waits for completion)
Start-Process "Setup.exe" -Wait
```

### "Execution Policy" Error

**Symptom:** Error message about execution policy preventing script execution

**Cause:** PowerShell execution policy is too restrictive

**Solution:** SandboxStart automatically sets execution policy to Bypass inside sandbox. If you see this error:

**On host system:**
```powershell
# Right-click SandboxStart.ps1 and select "Run with PowerShell"
# Do NOT run from PowerShell terminal directly
```

**If running from terminal:**
```powershell
powershell.exe -ExecutionPolicy Bypass -File "C:\Path\To\SandboxStart.ps1"
```

## WinGet Installation Issues

### WinGet Installation Fails

**Symptom:** Error message "WinGet installation failed" or WinGet not available in sandbox

**Cause 1: No internet connection**

**Solution:** Check **Enable Networking** checkbox in WSB Configuration section.

**Cause 2: Corrupted cache**

**Solution:** Clear cached dependencies:

1. Click **Clean (cached dependencies)** button in WinGet Options
2. Click **OK** to launch sandbox
3. WinGet will be downloaded fresh

**Cause 3: GitHub API rate limit exceeded**

**Solution:** Wait for rate limit to reset (shown in error message), or cache has expired.

**Cache location:**
```
%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\GitHubCache\
```

**Cause 4: Specific WinGet version unavailable**

**Solution:**
1. Leave WinGet Version dropdown blank (uses latest stable)
2. Or select a different version from dropdown
3. Uncheck **Prerelease** if checked

### WinGet Commands Not Found

**Symptom:** Error "winget is not recognized as an internal or external command"

**Cause 1: Network-only mode enabled**

**Solution:** Uncheck **Skip WinGet installation (network only mode)** if you need WinGet.

**Cause 2: WinGet installation failed silently**

**Solution:** Enable Verbose mode to see detailed WinGet installation output:

1. Check **Verbose** checkbox
2. Click **OK** to launch sandbox
3. Watch for WinGet installation errors in PowerShell window

**Cause 3: Networking disabled**

**Solution:** Check **Enable Networking** checkbox (WinGet requires internet access).

### Package Installation Fails

**Symptom:** WinGet installs successfully but packages fail to install

**Cause 1: Package ID incorrect**

**Solution:** Verify package IDs using WinGet search on host system:

```powershell
winget search "Package Name"
```

Copy exact Package ID (e.g., `Microsoft.VisualStudioCode`, not `vscode`).

**Cause 2: Package requires specific WinGet version**

**Solution:** Check package manifest for `MinimumOSVersion` or WinGet version requirements. Select appropriate WinGet version from dropdown.

**Cause 3: Network timeout or download failure**

**Solution:**
- Check internet connection
- Try again (temporary network issue)
- Reduce number of packages in list (install in smaller batches)

## Permission Errors

### "Access Denied" Errors

**Symptom:** Error message "Access denied" or "Insufficient permissions"

**Cause 1: Trying to enable Windows Sandbox feature without admin rights**

**Solution:** Windows Sandbox feature installation requires elevation. SandboxStart will prompt for administrator credentials.

**Important:** Running SandboxStart itself does NOT require admin rights, only the initial Windows Sandbox feature installation.

**Cause 2: Mapped folder is inaccessible**

**Solution:** Ensure the folder you're mapping is accessible:

```powershell
# Test folder access
Test-Path "C:\Path\To\Folder"
Get-ChildItem "C:\Path\To\Folder"
```

If folder is on network drive or requires special permissions, try copying to local disk first.

**Cause 3: Antivirus blocking file access**

**Solution:**
- Temporarily disable antivirus
- Add SandboxStart folder to antivirus exclusions
- Check antivirus logs for blocked operations

### Start Menu Shortcut Not Created

**Symptom:** Shortcut doesn't appear in Start Menu after first run

**Cause 1: Permission issue**

**Solution:** Check Start Menu folder is accessible:

```powershell
$startMenuPath = "$env:APPDATA\Microsoft\Windows\Start Menu\Programs"
Test-Path $startMenuPath
```

**Cause 2: Antivirus blocking shortcut creation**

**Solution:** Check antivirus logs and add exception if needed.

**Cause 3: Script execution policy**

**Solution:** Run `SandboxStart.ps1` by right-clicking and selecting "Run with PowerShell".

**Manual shortcut creation:**
1. Right-click Start Menu
2. Select **Open** or **Open File Location**
3. Create shortcut manually:
   - Target: `powershell.exe -ExecutionPolicy Bypass -File "C:\Path\To\SandboxStart.ps1"`
   - Icon: `C:\Path\To\startmenu-icon.ico`

## Package List Issues

### Package List Not Appearing in Dropdown

**Symptom:** Created package list doesn't show up in dropdown

**Cause 1: File extension wrong**

**Solution:** Ensure file has `.txt` extension (not `.txt.txt`):

```powershell
# Check actual file extension
Get-ChildItem "C:\Path\To\SandboxStart\wsb\" -Filter "*.txt"
```

**Windows may hide extensions by default.** To show extensions:
1. Open File Explorer
2. Click **View** tab
3. Check **File name extensions**

**Cause 2: File not in wsb directory**

**Solution:** Ensure package list is in correct location:
```
C:\Path\To\SandboxStart\wsb\YourList.txt
```

**Cause 3: List is marked as deleted in .ini file**

**Solution:** Check `wsb\package-lists.ini`:

```ini
# If this line exists:
YourList=0

# Change to:
YourList=1
```

Or delete the line entirely.

**Cause 4: GUI hasn't refreshed**

**Solution:** Close and reopen SandboxStart GUI.

### AutoInstall Packages Not Installing

**Symptom:** AutoInstall list exists but packages don't install

**Cause 1: File is empty or only contains comments**

**Solution:** Open `wsb\AutoInstall.txt` and verify it contains actual package IDs:

```
# AutoInstall Package List
Notepad++.Notepad++  ← This is a package ID
7zip.7zip            ← This is a package ID
```

**Cause 2: Networking disabled**

**Solution:** Check **Enable Networking** checkbox (package installation requires internet).

**Cause 3: Skip WinGet installation enabled**

**Solution:** Uncheck **Skip WinGet installation** if you need packages to install.

**Cause 4: Verbose mode needed to see errors**

**Solution:** Enable Verbose mode to see detailed package installation output.

### Custom Override Not Working

**Symptom:** GitHub sync overwrites your changes to Std-*.txt or Std-*.ps1 files

**Cause 1: Header not at first line**

**Solution:** Ensure `# CUSTOM OVERRIDE` is the **very first line** of the file:

**Correct:**
```
# CUSTOM OVERRIDE
# My customizations
Python.Python.3.14
```

**Incorrect:**
```

# CUSTOM OVERRIDE  ← Blank line before header
# My customizations
```

**Cause 2: Typo in header**

**Solution:** Header must match exactly: `# CUSTOM OVERRIDE`

**Supported formats:**
- `# CUSTOM OVERRIDE` (standard)
- `#CUSTOM OVERRIDE` (no space after #)
- `  # CUSTOM OVERRIDE` (leading whitespace)

**NOT supported:**
- `# CUSTOM OVERIDE` (typo)
- `## CUSTOM OVERRIDE` (double ##)
- `# custom override` (lowercase)

**Cause 3: File encoding issue**

**Solution:** Save file with UTF-8 encoding and CRLF line endings:

```powershell
# Fix encoding using PowerShell
$content = Get-Content "wsb\Std-Python.txt" -Raw
$content | Out-File "wsb\Std-Python.txt" -Encoding UTF8 -NoNewline
```

### Delete Key Not Working

**Symptom:** Pressing Delete key doesn't delete package list

**Cause 1: List is not selected**

**Solution:** Click the list in dropdown to select it (should be highlighted), then press Delete key.

**Cause 2: Trying to delete protected list**

**Solution:** These lists cannot be deleted:
- ⚙ AutoInstall
- Empty selection (no list selected)
- [Create new list...]

**Cause 3: Focus is not on dropdown**

**Solution:**
1. Click the package list dropdown
2. Ensure list is selected (highlighted)
3. Press Delete key
4. Confirm deletion in dialog

## File Encoding Issues

### International Characters Appear as "???"

**Symptom:** Folder names with international characters (ä, ö, ü, é, etc.) appear as "???" in sandbox

**Cause:** File is saved with ASCII encoding instead of UTF-8

**Solution:** Convert file to UTF-8 encoding:

**Via PowerShell:**
```powershell
# Fix script encoding
$scriptPath = "wsb\YourScript.ps1"
$content = Get-Content $scriptPath -Raw
$content | Out-File $scriptPath -Encoding UTF8 -NoNewline
```

**Via Text Editor:**
1. Open file in Notepad++, VS Code, or similar
2. Change encoding to **UTF-8** (not UTF-8 BOM, not ASCII)
3. Save file

**Which files need UTF-8:**
- Custom scripts (`.ps1`)
- Default scripts with international folder names
- Package lists with international characters

**Which files can use ASCII:**
- Script mappings (`script-mappings.txt`)
- Package lists with only English text
- Configuration files

### Line Ending Issues

**Symptom:** Scripts fail to execute or behave unexpectedly

**Cause:** File has Unix line endings (LF) instead of Windows line endings (CRLF)

**Solution:** Convert to CRLF line endings:

**Via PowerShell:**
```powershell
# Convert LF to CRLF
$filePath = "wsb\YourScript.ps1"
$content = Get-Content $filePath -Raw
$content | Set-Content $filePath
```

**Via unix2dos (if available):**
```bash
cd "C:\Path\To\SandboxStart\wsb"
unix2dos YourScript.ps1
```

**Via Text Editor:**
1. Open file in Notepad++, VS Code, or similar
2. Change line endings to **CRLF** (Windows)
3. Save file

**Verify line endings:**
```bash
file YourScript.ps1
# Should output: ASCII text, with CRLF line terminators
```

## International Characters

### Error 0x8007007b with International Characters

**Symptom:** Error code 0x8007007b when folder name contains international characters (ä, ö, ü, é, etc.)

**Cause:** This was Issue #8 - .wsb files used ASCII encoding which converted non-ASCII characters to "???"

**Solution:** This is fixed in current versions. If you still encounter this:

1. Ensure you're using latest version of SandboxStart
2. Verify .wsb files are created with UTF-8 encoding
3. Check that scripts use UTF-8 encoding

**Technical details:**
- Prior to fix: `.wsb` files used ASCII encoding
- After fix: `.wsb` files use UTF-8 encoding with BOM
- UTF-8 BOM is required for Windows Sandbox XML parsing with international characters

### Script Can't Find Folder with International Characters

**Symptom:** Script executes but reports "folder not found" when folder name has international characters

**Cause:** Script is saved with ASCII encoding instead of UTF-8

**Solution:**
1. Open script in text editor
2. Save with UTF-8 encoding (not ASCII)
3. Ensure CRLF line endings
4. Restart SandboxStart

**Why this happens:**
- Folder name "Testmäp" is embedded in script as `$SandboxFolderName`
- ASCII encoding converts "ä" to "?"
- Script looks for "Test?äp" instead of "Testmäp"
- UTF-8 encoding preserves "ä" correctly

**See CLAUDE.md for detailed explanation of Issue #8.**

## Common Sandbox Errors

### Sandbox Crashes on Startup

**Symptom:** Sandbox window appears briefly then closes immediately

**Cause 1: GPU driver issue**

**Solution:** Disable GPU virtualization:
1. In WSB Configuration section, change **GPU Virtualization** to **Disable**
2. Click **OK** to launch

**Cause 2: Insufficient memory**

**Solution:** Reduce memory allocation:
1. In WSB Configuration section, reduce **Memory (MB)** value
2. Try 4096 MB (4 GB) or lower
3. Click **OK** to launch

**Cause 3: Corrupted Windows Sandbox**

**Solution:** Reinstall Windows Sandbox feature:

```powershell
# Remove feature
Disable-WindowsOptionalFeature -Online -FeatureName "Containers-DisposableClientVM"

# Restart
Restart-Computer

# Reinstall feature
Enable-WindowsOptionalFeature -Online -FeatureName "Containers-DisposableClientVM" -All

# Restart again
Restart-Computer
```

### Sandbox Performance Issues

**Symptom:** Sandbox is slow or unresponsive

**Cause 1: Insufficient memory allocated**

**Solution:** Increase memory allocation (if host system has enough RAM):
1. Change **Memory (MB)** to higher value
2. Don't exceed 75% of total system RAM

**Cause 2: Too many packages installing**

**Solution:** Reduce number of packages in list or split into multiple smaller lists.

**Cause 3: GPU virtualization disabled**

**Solution:** If GPU drivers are working correctly, enable GPU virtualization:
1. Change **GPU Virtualization** to **Default** or **Enable**
2. Click **OK** to launch

### Files Missing in Sandbox

**Symptom:** Mapped folder appears empty or files are missing

**Cause 1: Folder path incorrect**

**Solution:** Verify folder path is valid on host:
```powershell
Test-Path "C:\Path\To\Folder"
Get-ChildItem "C:\Path\To\Folder"
```

**Cause 2: Folder is read-only and script tries to create files**

**Solution:** Uncheck **R/O** checkbox if script needs write access.

**Cause 3: Script is looking in wrong location**

**Solution:** Verify script uses correct sandbox desktop path:
```powershell
$desktopPath = "C:\Users\WDAGUtilityAccount\Desktop"
$sandboxPath = "$desktopPath\$SandboxFolderName"
```

## Debug Techniques

### Using Verbose Mode

Verbose mode is the most powerful debugging tool for SandboxStart.

**How to enable:**
1. Check **Verbose** checkbox in Runtime Options
2. Click **OK** to launch sandbox

**What you see:**
- Detailed pre-install initialization output
- WinGet download and installation progress
- Package installation output (each package)
- User script execution output
- Waits for keypress before closing (can review errors)

**Example output:**
```
Initializing sandbox environment...
Syncing dark mode settings...
Creating desktop shortcuts...
Installing WinGet...
  Downloading VCLibs...
  Downloading UI.Xaml...
  Installing WinGet CLI...
Installing packages from AutoInstall.txt...
  Installing Notepad++.Notepad++...
  Installing 7zip.7zip...
Executing user script...
Done! Press any key to close...
```

### Checking Bootstrap Scripts

SandboxStart writes bootstrap scripts to a cache folder before executing them.

**Cache location:**
```
%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\
```

**Files to check:**
- `SandboxTest.ps1` - Main bootstrap script
- `BoundParameterScript.ps1` - Combined pre-install + user script
- `*.wsb` - Windows Sandbox configuration file

**How to inspect:**
1. Open File Explorer
2. Paste path into address bar: `%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\`
3. Open `.ps1` files in text editor
4. Look for errors in script logic

**Common issues found:**
- Incorrect variable replacement
- Missing file paths
- Syntax errors in generated script

### Checking Cache Locations

**WinGet dependencies cache:**
```
%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\
```

**GitHub API cache:**
```
%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\GitHubCache\
```

**What to check:**
- Verify WinGet `.msixbundle` files exist
- Check GitHub cache `*.json` files
- Look at `cache_metadata.json` for expiry times

**Clear cache if corrupted:**
1. Click **Clean (cached dependencies)** in GUI
2. Or manually delete cache folder

### Enabling PowerShell Transcript

Add transcript logging to your script for detailed execution logs:

```powershell
# Add to beginning of custom script
$logFile = "$env:USERPROFILE\Desktop\ScriptLog.txt"
Start-Transcript -Path $logFile

# Your script code here

# Add to end of script
Stop-Transcript
```

**Result:** Detailed execution log is saved to sandbox desktop (can copy before closing).

### Testing Scripts Locally First

Before running in sandbox, test scripts on your host system:

```powershell
# Test script syntax
$scriptPath = "C:\Path\To\YourScript.ps1"
$errors = $null
[void][System.Management.Automation.PSParser]::Tokenize((Get-Content $scriptPath -Raw), [ref]$errors)
if ($errors) {
    Write-Host "Syntax errors found:" -ForegroundColor Red
    $errors
} else {
    Write-Host "No syntax errors" -ForegroundColor Green
}
```

**Test script execution (dry run):**
```powershell
# Set variables manually for testing
$SandboxFolderName = "TestFolder"
$env:USERPROFILE = "C:\Users\YourName"

# Run script
& "C:\Path\To\YourScript.ps1"
```

## Still Need Help?

If you've tried the solutions above and still have issues:

1. Enable **Verbose** mode and note exact error messages
2. Check cache and log locations for more details
3. Review the [FAQ](FAQ) for additional common questions
4. [Open an issue](https://github.com/KnifMelti/SandboxStart/issues) on GitHub with:
   - Detailed description of the problem
   - Steps to reproduce
   - Error messages (full text)
   - Screenshots (if applicable)
   - Your Windows version and SandboxStart version
