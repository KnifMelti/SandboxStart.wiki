# Getting Started

This guide will help you install and start using SandboxStart.

## Requirements

Before installing SandboxStart, ensure your system meets these requirements:

### System Requirements
- **Windows 10/11 Pro, Enterprise, or Education**
  - Windows Home edition does NOT support Windows Sandbox
- **Hardware virtualization** must be enabled in BIOS/UEFI
- **Minimum 4GB RAM** (8GB+ recommended)
- **Administrator access** (only needed for initial Windows Sandbox installation)

### Software Requirements
- PowerShell 5.1 or higher (included in Windows 10/11)
- Windows Sandbox feature (SandboxStart will help you install this)

## Installation

### Step 1: Download

1. Go to the [Releases page](https://github.com/KnifMelti/SandboxStart/releases/latest)
2. Download `SandboxStart-v#.#.#.#.zip`
3. Save to a location on your computer

### Step 2: Extract

1. **Right-click** the downloaded ZIP file
2. Select **Properties**
3. Check **Unblock** (if present) and click **OK**
4. **Extract** the ZIP file to your desired location (e.g., `C:\Tools\SandboxStart`)

> **Important:** Extract to a permanent location. If you move the folder later, you'll need to run `SandboxStart.ps1` manually once from the new location to update the Start Menu shortcut.

### Step 3: First Run

1. Navigate to the extracted folder
2. **Right-click** `SandboxStart.ps1`
3. Select **Run with PowerShell**

On first run, SandboxStart will:
1. Create a shortcut in your Start Menu (`Start Menu\Programs\SandboxStart`)
2. Check if Windows Sandbox is installed
3. If not installed, prompt you to enable it (requires elevation)
4. Restart computer if Windows Sandbox was just enabled

### Step 4: Subsequent Runs

After the first run, you can launch SandboxStart from:
- **Start Menu** - Search for "SandboxStart"
- **PowerShell** - Right-click `SandboxStart.ps1` and select "Run with PowerShell"

## Enabling Windows Sandbox

If Windows Sandbox is not installed, SandboxStart will display a prompt asking if you want to enable it.

### Automatic Installation (Recommended)

1. Click **Yes** when prompted
2. Enter administrator credentials if required
3. Wait for installation to complete
4. Click **Yes** to restart your computer
5. After restart, run SandboxStart again

### Manual Installation

If you prefer to install Windows Sandbox manually:

**Using PowerShell (as Administrator):**
```powershell
Enable-WindowsOptionalFeature -Online -FeatureName "Containers-DisposableClientVM" -All
Restart-Computer
```

**Using Windows Features:**
1. Open **Control Panel** → **Programs** → **Turn Windows features on or off**
2. Check **Windows Sandbox**
3. Click **OK**
4. Restart when prompted

## Quick Start Guide

Once SandboxStart is running, you'll see the configuration dialog.

### Basic Workflow

1. **Select what to test:**
   - Click **[Folder...]** to select a folder containing files to test
   - OR click **[File...]** to select a specific file to run

2. **Configure options (optional):**
   - Select a package list to install applications
   - Adjust memory allocation if needed
   - Enable/disable networking

3. **Click OK** to launch the sandbox

4. **Wait for sandbox to start:**
   - Sandbox window will appear
   - WinGet will be installed automatically (if networking enabled)
   - Your script will execute
   - Files/folders will be accessible on sandbox desktop

### Example: Testing a Downloaded Program

Let's say you downloaded `MyApp-Setup.exe` and want to test it before installing on your main system:

1. Extract/move `MyApp-Setup.exe` to a folder (e.g., `C:\Downloads\MyApp`)
2. Run SandboxStart
3. Click **[Folder...]** and select `C:\Downloads\MyApp`
4. The script editor will auto-populate with `Std-Install.ps1` (smart installer detector)
5. Click **OK**
6. Sandbox launches, maps your folder to the desktop, and runs the installer
7. Test the application inside the sandbox
8. Close the sandbox when done (all changes are discarded)

## Understanding the Interface

The SandboxStart dialog has several sections:

### Folder Mapping
- **Map Folder** - Select a folder to make available inside the sandbox
- **Sandbox Folder Name** - What the folder will be named on the sandbox desktop
- **R/O** - Check to make the folder read-only inside the sandbox
- **[File...]** - Select a specific file to run (automatically maps its parent folder)

### Package Lists
- **Install Packages** - Choose a package list to install applications via WinGet
- Lists are stored in `wsb\` folder as `.txt` files
- Special **⚙ AutoInstall** list always runs first (for common tools)

### WinGet Options
- **WinGet Version** - Select a specific version or leave blank for latest
- **Prerelease** - Use pre-release/beta version of WinGet
- **Clean** - Clear cached WinGet dependencies before starting

### Runtime Options
- **Verbose** - Show detailed progress and wait for keypress before closing
- **Skip WinGet installation** - Enable networking without installing WinGet (~30-60s faster)

### WSB Configuration
- **Enable Networking** - Allow sandbox to access the internet
- **Memory (MB)** - RAM allocated to sandbox (auto-detected, max 75% of system RAM)
- **GPU Virtualization** - Hardware acceleration setting

### Script Editor
- Shows the PowerShell script that will run inside the sandbox
- Can be edited, loaded from file, or saved for reuse
- Auto-populated based on folder contents (see [Script Mapping System](Script-Mapping-System))

## Next Steps

Now that you have SandboxStart installed and understand the basics:

- Read the [User Guide](User-Guide) for detailed examples and workflows
- Learn about [Package Lists](Package-List-System) for installing applications
- Explore [Script Mapping](Script-Mapping-System) to understand how scripts are selected
- Check out [Advanced Features](Advanced-Features) like theming and context menu integration

## Troubleshooting Installation

### "Windows Sandbox is not available" Error

**Cause:** Your Windows edition doesn't support Windows Sandbox

**Solution:** Upgrade to Windows 10/11 Pro, Enterprise, or Education

### Installation Hangs or Fails

**Cause:** Hardware virtualization not enabled in BIOS

**Solution:**
1. Restart computer and enter BIOS/UEFI settings (usually Del, F2, or F12 during boot)
2. Find virtualization settings (Intel VT-x / AMD-V)
3. Enable virtualization
4. Save and exit BIOS
5. Try installing Windows Sandbox again

### "Script execution is disabled" Error

**Cause:** PowerShell execution policy is too restrictive

**Solution:** Right-click `SandboxStart.ps1` and select "Run with PowerShell" instead of running from PowerShell terminal

### Shortcut Not Created in Start Menu

**Cause:** Permission issue or antivirus blocking

**Solution:**
1. Run `SandboxStart.ps1` again (right-click → Run with PowerShell)
2. Check your antivirus logs for blocked actions
3. Manually create shortcut if needed (target: `powershell.exe -ExecutionPolicy Bypass -File "C:\Path\To\SandboxStart.ps1"`)

## Still Need Help?

- Check the [Troubleshooting](Troubleshooting) page for more solutions
- Review the [FAQ](FAQ) for common questions
- [Open an issue](https://github.com/KnifMelti/SandboxStart/issues) on GitHub
