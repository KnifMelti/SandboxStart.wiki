# Frequently Asked Questions

Common questions about SandboxStart and Windows Sandbox.

## Table of Contents

- [General Questions](#general-questions)
- [Windows Sandbox Questions](#windows-sandbox-questions)
- [Package and WinGet Questions](#package-and-winget-questions)
- [Feature Questions](#feature-questions)
- [Technical Questions](#technical-questions)

## General Questions

### What is Windows Sandbox?

Windows Sandbox is a lightweight desktop environment built into Windows 10/11 Pro, Enterprise, and Education editions. It allows you to run applications in isolation without risk to your main system.

**Key characteristics:**
- Disposable - Everything is discarded when you close it
- Isolated - Separate from your host system
- Lightweight - Uses only necessary resources
- Fast - Starts in seconds
- Built-in - No separate installation needed (just enable the feature)

**How it works:**
- Based on Windows container technology
- Runs a minimal Windows installation
- Each session is pristine (always starts fresh)
- All changes are lost when closed

### What is SandboxStart?

SandboxStart is a GUI tool that makes Windows Sandbox easier to use. It automates common tasks like:
- Automatic WinGet installation
- Package management via WinGet
- Script mapping (automatic script selection)
- Folder/file mapping to sandbox
- Configuration management (networking, memory, GPU)
- Dark mode synchronization
- Desktop shortcuts creation

**Think of it as:** Windows Sandbox + WinGet + Automation + Convenience

### Why do I need Pro/Enterprise/Education?

Windows Sandbox is a feature of Windows Pro, Enterprise, and Education editions. It's not available in Windows Home edition.

**Reason:** Windows Sandbox uses virtualization-based security and container technology that requires enterprise features.

**Your options:**
1. Upgrade to Windows Pro (most common for home users)
2. Use Windows Enterprise (if available through work/school)
3. Use Windows Education (if available through school)

**Alternative virtualization solutions:**
- VirtualBox (free, works on all Windows editions)
- VMware Workstation Player (free for personal use)
- Hyper-V (requires Pro/Enterprise/Education like Windows Sandbox)

**Note:** These alternatives don't have the disposable/lightweight nature of Windows Sandbox.

### Can I run this on Windows Home?

**No.** Windows Sandbox is not available on Windows Home edition.

**You must upgrade to:**
- Windows 10 Pro
- Windows 10 Enterprise
- Windows 10 Education
- Windows 11 Pro
- Windows 11 Enterprise
- Windows 11 Education

**To upgrade:**
1. Open **Settings**
2. Go to **System** → **Activation**
3. Click **Change product key** or **Go to Microsoft Store**
4. Purchase Windows Pro upgrade
5. Follow activation instructions

**Cost:** Windows Pro upgrade typically costs around $99 USD.

### Is it safe to test malware in Windows Sandbox?

**Partially safe, with important caveats:**

**What Windows Sandbox protects:**
- Host file system (sandbox can't modify host files except mapped folders)
- Host registry (completely separate)
- Host processes (isolation from host system)
- Host network (separate network stack)

**What Windows Sandbox does NOT protect:**
- **Network attacks** - Sandbox can access internet if networking enabled
- **Network-based malware** - Can spread to other devices on your network
- **Ransomware targeting network drives** - Can encrypt network shares
- **Zero-day exploits** - Theoretical escape vulnerabilities

**Windows Sandbox limitations:**
- No Windows Defender/Security (only SmartScreen)
- No application control/whitelisting
- No advanced malware analysis tools

**Better alternatives for malware analysis:**
- **FLARE-VM** - Full malware analysis environment with tools
- **REMnux** - Linux-based malware analysis toolkit
- **Isolated VM** - Completely air-gapped virtual machine
- **Cloud sandbox services** - Any.run, Joe Sandbox, Hybrid Analysis

**Recommendation:**
- **Low-risk testing** (unknown installers, PUPs) - Windows Sandbox is adequate
- **High-risk testing** (known malware, advanced threats) - Use dedicated malware analysis environment

**See [Use Cases](Use-Cases#for-security-professionals) for more details.**

### What happens to files in the sandbox?

**Everything is discarded when you close the sandbox.**

**What's deleted:**
- All installed applications
- All registry changes
- All desktop files (not in mapped folders)
- All downloaded files
- All system modifications
- All user settings

**What's preserved:**
- Files in mapped folders (if not read-only)
- Files copied from sandbox to mapped folder before closing

**Example scenario:**
1. You install Notepad++ in sandbox
2. You download a file to sandbox desktop
3. You create a text file in sandbox
4. You close the sandbox
5. **Result:** Notepad++, downloaded file, and text file are all deleted

**To preserve files:**
1. Copy files to mapped folder before closing sandbox
2. Or use network share/cloud storage

### Can I save files from the sandbox?

**Yes, using mapped folders.**

**Method 1: Copy to Mapped Folder**

1. Create a folder on host (e.g., `C:\SandboxOutput`)
2. Map it to sandbox via SandboxStart
3. Inside sandbox, copy files to mapped folder:
   ```powershell
   Copy-Item "C:\Users\WDAGUtilityAccount\Desktop\MyFile.txt" "C:\Users\WDAGUtilityAccount\Desktop\MappedFolder\"
   ```
4. Files persist after sandbox closes

**Method 2: Use Network Share**

1. Inside sandbox, access network share:
   ```
   \\NetworkServer\Share\
   ```
2. Copy files to network share
3. Files are saved outside sandbox

**Method 3: Upload to Cloud Storage**

1. Inside sandbox, open browser
2. Upload files to OneDrive, Google Drive, Dropbox, etc.
3. Files are saved to cloud

**Important:** Plan file saving before closing sandbox. Once closed, everything is lost.

### Why does the sandbox close after I close a window?

**This is normal Windows Sandbox behavior.**

Windows Sandbox closes when:
- You close the sandbox window manually
- The logon command completes (PowerShell window closes)
- A fatal error occurs

**SandboxStart behavior:**
- PowerShell window appears (maximized) with script output
- Script runs (installation, user script, etc.)
- **With Verbose mode:** Window waits for keypress before closing
- **Without Verbose mode:** Window closes automatically after script completes
- Sandbox remains open until you manually close it or press key in Verbose mode

**To keep sandbox open:**
1. Enable **Verbose** mode in Runtime Options
2. Script will wait for keypress before closing
3. You can interact with installed applications
4. Press any key when done to close

**Or:** Add this to your custom script:
```powershell
# At end of script
Read-Host "Press Enter to close sandbox..."
```

### How much disk space does this use?

**SandboxStart itself:** ~5-10 MB (scripts and configuration files)

**WinGet cache:** Varies based on usage
- Initial WinGet download: ~60-80 MB
- Cached WinGet versions: ~60 MB per version
- GitHub API cache: <1 MB

**Windows Sandbox:** ~100-200 MB (feature installation)

**Sandbox instances:**
- Each sandbox starts fresh (no persistent disk usage)
- Temporary disk image created when sandbox starts
- Automatically deleted when sandbox closes
- No accumulation of disk usage

**Total cache location:**
```
%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\
```

**To clear cache:** Click **Clean (cached dependencies)** button in GUI.

### Can I run multiple sandboxes at once?

**No.** Only one Windows Sandbox instance can run at a time.

**If you try to launch another:**
- SandboxStart automatically detects running `WindowsSandbox.exe`
- Prompts to close existing sandbox
- Kills existing process if you confirm
- Launches new sandbox

**Workaround for multiple isolated environments:**
- Use Hyper-V virtual machines (can run multiple simultaneously)
- Use VirtualBox virtual machines
- Use VMware Workstation

**Note:** These alternatives require more resources and setup than Windows Sandbox.

### What is the difference between sandbox and virtual machine?

| Feature | Windows Sandbox | Virtual Machine |
|---------|----------------|-----------------|
| **Startup time** | Seconds | Minutes |
| **Disk space** | Minimal (temporary) | GBs (persistent virtual disk) |
| **Persistence** | Disposable (nothing saved) | Persistent (state saved) |
| **Configuration** | Lightweight (.wsb file) | Complex (VM settings, snapshots) |
| **Resource usage** | Minimal (only what's needed) | Higher (allocated RAM/CPU) |
| **Use case** | Quick testing, disposable sessions | Long-term environments, development |
| **Installation** | Built-in (just enable feature) | Requires hypervisor software |
| **Cost** | Free (included in Windows) | Free (VirtualBox) or paid (VMware) |

**When to use Windows Sandbox:**
- Quick software testing
- Temporary isolated environment
- Testing installers before installing on main system
- Disposable sessions (don't need to save state)

**When to use Virtual Machine:**
- Long-term development environment
- Need to save state/snapshots
- Need multiple simultaneous environments
- Complex network configurations
- Testing across different OS versions

## Windows Sandbox Questions

### Why is AutoInstall special?

AutoInstall is a special package list with unique characteristics:

**What makes it special:**
1. **Always installs first** - Before any other selected package list
2. **Cannot be deleted** - Protected from Delete key
3. **Local-only** - Never synced from GitHub
4. **Auto-created** - Created automatically if missing
5. **Appears first** - In dropdown with ⚙ gear icon

**Why it's useful:**
- Install common tools in every sandbox session (Notepad++, 7-Zip, etc.)
- Ensure dependencies are available for all tests
- Avoid repeating same package selections
- Personal preference applications

**Example workflow:**
1. You always want Notepad++ and 7-Zip
2. Add them to AutoInstall.txt
3. Every sandbox session installs them first
4. Then your selected package list installs
5. No need to manually select every time

**Installation order:**
```
1. AutoInstall packages (if exists and not empty)
2. Selected package list from dropdown (if any)
3. User script execution
```

**See [Package List System](Package-List-System#autoinstall-special-list) for detailed information.**

### How do I find WinGet package IDs?

**Method 1: WinGet Search (Recommended)**

```powershell
# Search by name
winget search "Visual Studio Code"

# Output:
Name                  Id
-----------------------------------------
Visual Studio Code    Microsoft.VisualStudioCode
```

Copy the **Id** column value.

**Method 2: WinGet Show**

```powershell
# Show package details
winget show Microsoft.VisualStudioCode

# Output includes package ID and version
```

**Method 3: Browse winget-pkgs Repository**

1. Visit https://github.com/microsoft/winget-pkgs
2. Navigate to `manifests/` folder
3. Browse by publisher (e.g., `m/Microsoft/`)
4. Find package folder (e.g., `VisualStudioCode/`)
5. Package ID is `Publisher.PackageName` (e.g., `Microsoft.VisualStudioCode`)

**Method 4: WinGet Export**

```powershell
# Export installed packages to JSON
winget export -o installed.json

# View package IDs in JSON file
```

**Tips:**
- Package IDs are case-sensitive
- Format is usually `Publisher.PackageName`
- Some packages have version-specific IDs (e.g., `Python.Python.3.11`)

### Can I use this offline?

**Yes, with limitations.**

**Full offline mode:**
1. Uncheck **Enable Networking** in WSB Configuration
2. Click **OK** to launch

**What works offline:**
- Pre-install initialization (dark mode, shortcuts, Explorer settings)
- User script execution
- Opening mapped folders
- Running local installers (from mapped folder)

**What doesn't work offline:**
- WinGet installation (requires internet)
- Package installation (requires internet)
- Downloading desktop shortcuts (Sysinternals, NirSoft, etc.)
- Updates check
- GitHub sync

**Startup time:**
- Full offline mode: ~25-30 seconds (faster than full install)
- Network only mode: ~25-30 seconds (internet enabled, no WinGet)
- Full install mode: ~45 seconds (internet + WinGet + packages)

**Use case:** Testing local installers without internet access.

### What are the startup time differences?

**Benchmark (approximate times):**

| Mode | Networking | Skip WinGet | Startup Time |
|------|-----------|-------------|--------------|
| **Original WSB (empty)** | N/A | N/A | ~15 seconds |
| **Full Offline** | Disabled | Disabled (N/A) | ~25-30 seconds |
| **Network Only** | Enabled | Checked | ~25-30 seconds |
| **Full Install** | Enabled | Unchecked | ~45 seconds |

**Breakdown of Full Install mode (~45 seconds):**
- Pre-install initialization: ~5-10 seconds
- WinGet download (from cache): ~0-2 seconds
- WinGet installation: ~15-20 seconds
- Package installation: Varies (depends on number of packages)
- User script execution: Varies (depends on script)

**Factors affecting startup time:**
- Network speed (for WinGet download)
- Number of packages to install
- Package download sizes
- System resources (CPU, RAM, disk speed)
- Cache status (cached vs fresh download)

**How to optimize:**
- Use **Network Only** mode if you don't need WinGet
- Use **Full Offline** mode if you don't need internet
- Reduce number of packages in AutoInstall
- Use cached WinGet versions (don't clear cache unnecessarily)
- Increase memory allocation if system has enough RAM

## Package and WinGet Questions

### Why doesn't my package list show up?

**Common causes:**

1. **File extension is wrong**
   - Check: File should be `.txt` (not `.txt.txt`)
   - Solution: Enable "File name extensions" in File Explorer

2. **File is not in wsb directory**
   - Check: File must be in `wsb\` folder
   - Solution: Move file to correct location

3. **List is marked as deleted in .ini file**
   - Check: Open `wsb\package-lists.ini`
   - Solution: Change `YourList=0` to `YourList=1` or delete line

4. **GUI hasn't refreshed**
   - Check: Dropdown populated on GUI startup
   - Solution: Close and reopen SandboxStart

**See [Troubleshooting](Troubleshooting#package-list-not-appearing-in-dropdown) for detailed solutions.**

### How do I customize a default package list?

**Quick method:**

1. Wait for `Std-ListName.txt` to download from GitHub (first run)
2. Open `wsb\Std-ListName.txt` in text editor
3. Add `# CUSTOM OVERRIDE` as the **first line**
4. Modify packages (add/remove WinGet package IDs)
5. Save changes
6. GitHub sync will now skip this file (your changes are protected)

**Example:**

**Original Std-Python.txt:**
```
# Python Development Environment
Python.Python.3.14
```

**Custom Override Version:**
```
# CUSTOM OVERRIDE
# My customized Python development environment
Python.Python.3.11
Git.Git
Microsoft.VisualStudioCode
```

**To revert:** Delete file or remove `# CUSTOM OVERRIDE` header.

**See [Package List System](Package-List-System#custom-override) for detailed information.**

### Can I specify package versions?

**Yes, in package lists.**

**Format:** `Publisher.PackageName.Version`

**Examples:**
```
# Specific Python version
Python.Python.3.11

# Specific Node.js version
Node.js.v18.17.0

# Latest version (no version specified)
Microsoft.VisualStudioCode
```

**How to find versions:**
```powershell
# Show available versions
winget show Python.Python --versions
```

**Note:** Not all packages support version-specific IDs. Check package manifest in winget-pkgs repository.

### What happens if a package fails to install?

**WinGet behavior:**
- Displays error message for failed package
- Continues with next package in list
- Installation doesn't stop on failure

**SandboxStart behavior:**
- Displays installation summary at end
- Shows which packages succeeded/failed (in Verbose mode)
- Sandbox remains open for troubleshooting

**Common causes of failure:**
- Package ID incorrect
- Network timeout
- Package requires specific WinGet version
- Dependency missing

**To troubleshoot:**
1. Enable **Verbose** mode
2. Note exact error message
3. Verify package ID is correct
4. Try installing package manually in sandbox

**See [Troubleshooting](Troubleshooting#package-installation-fails) for solutions.**

## Feature Questions

### How does script mapping work?

Script mapping automatically selects appropriate PowerShell scripts based on folder contents.

**How it works:**
1. You select a folder
2. SandboxStart scans folder for files
3. Files are matched against patterns in `wsb\script-mappings.txt`
4. First matching pattern determines which script to load
5. Script appears in editor (auto-populated)

**Example:**

**Folder contains:** `MyApp.installer.yaml`, `Setup.exe`, `README.md`

**Pattern evaluation:**
```
InstallWSB.cmd = Std-WAU.ps1       → No match
*.installer.yaml = Std-Manifest.ps1 → MATCH! (stops here)
*.* = Std-Install.ps1               → Not evaluated
```

**Result:** Std-Manifest.ps1 is loaded

**See [Script Mapping System](Script-Mapping-System) for complete details.**

### Can I create my own scripts?

**Yes, absolutely!**

**Method 1: Create script file**

1. Create `.ps1` file in `wsb\` directory (e.g., `MyInstaller.ps1`)
2. Write PowerShell script (use `$SandboxFolderName` variable)
3. Add mapping to `wsb\script-mappings.txt`:
   ```
   MyApp-*.exe = MyInstaller.ps1
   ```
4. Select folder containing `MyApp-v1.0.exe`
5. Script is automatically loaded

**Method 2: Custom override of default script**

1. Load default script (e.g., Std-Install.ps1)
2. Add `# CUSTOM OVERRIDE` as first line
3. Modify script as needed
4. Save (button is now enabled)
5. Your changes are protected from GitHub sync

**See [Script Mapping System](Script-Mapping-System#custom-scripts) for detailed guide.**

### What is Custom Override?

Custom Override is a system that lets you customize default scripts and package lists without them being overwritten by GitHub sync.

**How it works:**
1. Add `# CUSTOM OVERRIDE` as the first line of file
2. System detects the header
3. GitHub sync skips the file
4. Your changes are preserved

**What can be overridden:**
- Default scripts (`Std-Install.ps1`, `Std-Manifest.ps1`, `Std-WAU.ps1`, `Std-File.ps1`)
- Default package lists (`Std-Python.txt`, `Std-AHK.txt`, etc.)

**Supported header formats:**
- `# CUSTOM OVERRIDE` (standard)
- `#CUSTOM OVERRIDE` (no space after #)
- `  # CUSTOM OVERRIDE` (leading whitespace)

**To revert:** Delete file or remove `# CUSTOM OVERRIDE` line.

**See [Script Mapping System](Script-Mapping-System#custom-override-for-default-scripts) and [Package List System](Package-List-System#custom-override) for details.**

### How does GitHub sync work?

GitHub sync automatically downloads and updates default scripts and package lists from the SandboxStart repository.

**What's synced:**
- Default scripts (`Std-*.ps1`)
- Default package lists (`Std-*.txt`)

**When sync happens:**
- First GUI startup (downloads all defaults)
- Every GUI startup (checks for updates)
- After GitHub API cache expires (60 minutes)

**Sync behavior:**
- Downloads if file is missing
- Updates if content changed on GitHub
- **Skips if `# CUSTOM OVERRIDE` header present**
- **Skips if user deleted the list** (state=0 in .ini)

**GitHub API caching:**
- API responses cached for 60 minutes
- Reduces rate limiting (60 requests/hour without auth)
- Cache location: `%LOCALAPPDATA%\...\GitHubCache\`

**See [Developer Guide](Developer-Guide#github-api-integration) for technical details.**

## Technical Questions

### What is the $SandboxFolderName variable?

`$SandboxFolderName` is a special placeholder variable used in scripts.

**Why it exists:**
- Folder names are unknown at script creation time
- User can select any folder (e.g., `C:\Downloads\MyApp`)
- Sandbox Folder Name can be customized in GUI
- Drive roots are renamed (e.g., `D:\` becomes `Drive_D`)

**How it works:**
1. User selects folder or enters custom name
2. SandboxStart reads script file
3. `$SandboxFolderName` is replaced with actual folder name
4. Modified script is executed in sandbox

**Example transformation:**

**Original script:**
```powershell
$sandboxPath = "$env:USERPROFILE\Desktop\$SandboxFolderName"
```

**Runtime (user selected folder "MyTestApp"):**
```powershell
$sandboxPath = "$env:USERPROFILE\Desktop\MyTestApp"
```

**See [Script Mapping System](Script-Mapping-System#the-sandboxfoldername-variable) for detailed information.**

### What file encoding should I use?

**For scripts and files with international characters:**
- **UTF-8 encoding** (with or without BOM)
- **CRLF line endings** (Windows standard)

**For metadata files (ASCII only):**
- **ASCII encoding**
- **CRLF line endings**

**Which files need UTF-8:**
- Custom scripts (`.ps1`) with international folder names
- Default scripts when folder has international characters
- Package lists with international package names or comments

**Which files can use ASCII:**
- Script mappings (`script-mappings.txt`)
- Package lists with only English text
- Configuration files (`.ini`)

**Why UTF-8 for international characters:**
- Folder name "Testmäp" is embedded in script
- ASCII converts "ä" to "?" (breaks script)
- UTF-8 preserves "ä" correctly

**See [Troubleshooting](Troubleshooting#file-encoding-issues) for conversion methods.**

### Can I run SandboxStart from command line?

**Yes, with limitations.**

**Basic execution:**
```powershell
powershell.exe -ExecutionPolicy Bypass -File "C:\Path\To\SandboxStart.ps1"
```

**This will:**
- Check for Windows Sandbox
- Create/update Start Menu shortcut
- Launch GUI dialog

**Limitations:**
- SandboxStart is primarily a GUI tool
- No command-line parameters for automation
- Must interact with GUI to configure and launch

**For automation:**
- Use the underlying `SandboxTest.ps1` function directly
- See [Developer Guide](Developer-Guide) for API details
- Not recommended for end users

### Where are settings stored?

**GUI theme preference:**
```
HKEY_CURRENT_USER\Software\SandboxStart
```

**Package list configuration:**
```
wsb\package-lists.ini
```

**Script mappings:**
```
wsb\script-mappings.txt
```

**Cache and temporary files:**
```
%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\
```

**Start Menu shortcut:**
```
%APPDATA%\Microsoft\Windows\Start Menu\Programs\SandboxStart.lnk
```

**Windows Explorer context menu:**
```
HKEY_CLASSES_ROOT\*\shell\SandboxStart
HKEY_CLASSES_ROOT\Directory\shell\SandboxStart
```

### How do I completely uninstall SandboxStart?

**Step 1: Remove Context Menu Integration (if enabled)**

1. Right-click SandboxStart main dialog
2. Select **Context Menu Integration**
3. Choose **Remove from context menu**

**Step 2: Delete Start Menu Shortcut**

Delete: `%APPDATA%\Microsoft\Windows\Start Menu\Programs\SandboxStart.lnk`

**Step 3: Delete SandboxStart Folder**

Delete the folder where you extracted SandboxStart (e.g., `C:\Tools\SandboxStart`)

**Step 4: Delete Cache (Optional)**

Delete: `%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\`

**Note:** This also clears WinGet cache used by SandboxStart.

**Step 5: Delete Registry Settings (Optional)**

Delete: `HKEY_CURRENT_USER\Software\SandboxStart`

**Windows Sandbox feature:**
- Uninstalling SandboxStart does NOT remove Windows Sandbox feature
- Windows Sandbox can still be used independently
- To remove Windows Sandbox feature:
  ```powershell
  Disable-WindowsOptionalFeature -Online -FeatureName "Containers-DisposableClientVM"
  ```

## Still Have Questions?

- Check the [User Guide](User-Guide) for detailed feature explanations
- See [Troubleshooting](Troubleshooting) for common issues
- Explore [Advanced Features](Advanced-Features) for customization
- Visit [Developer Guide](Developer-Guide) for technical details
- [Open an issue](https://github.com/KnifMelti/SandboxStart/issues) on GitHub
