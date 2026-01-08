# Advanced Features

This page covers advanced features and customization options in SandboxStart.

## Table of Contents

- [Network-Only Mode](#network-only-mode)
- [Dark Mode and Theming](#dark-mode-and-theming)
- [Windows Explorer Context Menu Integration](#windows-explorer-context-menu-integration)
- [High-DPI Support](#high-dpi-support)
- [WinGet Version Selection](#winget-version-selection)
- [Update Checking](#update-checking)

## Network-Only Mode

Network-only mode enables networking in the sandbox without installing WinGet, providing faster startup times.

### Overview

**What it does:**
- Enables internet access in sandbox
- Skips WinGet installation and package installation
- Preserves pre-install initialization (dark mode sync, shortcuts, Explorer settings, clipboard history)
- Significantly faster startup time

**Startup time comparison:**
- Original WSB (empty): ~15 seconds
- SandboxStart Full Install: ~45 seconds
- SandboxStart Network Only/Full Offline: ~25-30 seconds
- **Time saved:** ~30-60 seconds

### Use Cases

**Quick browser testing:**
- Test websites without WinGet overhead
- Verify browser compatibility
- Test web applications in clean environment

**Manual file downloads:**
- Download files from websites
- Test download managers
- Verify file integrity

**Network-based tool testing:**
- Test network utilities without WinGet installation
- Validate connectivity scripts
- Debug network issues

**Security analysis:**
- Quick sandbox for URL analysis
- Test suspicious links
- Download potentially harmful files safely

### Three Operating Modes

SandboxStart supports three distinct modes of operation:

| Mode | Networking | Skip WinGet | Result |
|------|-----------|-------------|--------|
| **Full Offline** | Disabled | Unchecked (disabled) | No network, no WinGet, pre-install only |
| **Network Only** | Enabled | Checked | Network enabled, no WinGet, pre-install + internet |
| **Full Install** | Enabled | Unchecked | Network + WinGet + packages (default) |

**Full Offline Mode:**
- Maximum isolation
- No internet access
- No WinGet installation
- Fastest startup (~25-30 seconds)
- Best for: Testing offline installers, maximum security isolation

**Network Only Mode:**
- Internet access enabled
- No WinGet installation
- Medium startup time (~25-30 seconds)
- Best for: Quick browser tests, manual downloads, network tools

**Full Install Mode:**
- Internet access enabled
- WinGet installed automatically
- Package lists supported
- Slower startup (~45 seconds)
- Best for: Complete testing environment, package installations

### How to Enable

1. Run SandboxStart
2. Check **Enable Networking** checkbox
3. Check **Skip WinGet installation (network only mode)** checkbox
4. Click **OK**

**Note:** The "Skip WinGet installation" checkbox is only enabled when "Enable Networking" is checked.

### What's Included

**Enabled features:**
- Pre-install initialization
- Dark mode sync from host system
- Clipboard history enabled
- Desktop shortcuts (CMTrace, Sysinternals Live, NirSoft Utilities, CTT Windows Utility)
- Explorer settings (show file extensions, hidden files)
- PowerShell execution policy set to Bypass
- User script execution
- Networking enabled

**Disabled features:**
- WinGet installation
- Package installation from lists
- WinGet version selection
- Prerelease WinGet builds

### Implementation Details

All WinGet operations are guarded by this condition in the code:

```powershell
if (($Networking -eq "Enable") -and -not $SkipWinGetInstallation) {
    # WinGet operations here
}
```

This ensures WinGet-related code only runs when both networking is enabled AND the skip flag is not set.

## Dark Mode and Theming

SandboxStart supports automatic and manual theming for both the GUI and the sandbox environment.

### UI Theming

The SandboxStart GUI automatically adapts to your Windows theme (dark/light mode).

**Automatic behavior:**
- Detects Windows system theme on startup
- Applies dark mode if Windows is in dark mode
- Applies light mode if Windows is in light mode

**Manual theme switching:**
1. Right-click anywhere on the main dialog
2. Context menu appears with theme options:
   - **Auto** - Follow Windows system theme (default)
   - **Light** - Force light theme
   - **Dark** - Force dark theme
   - **Custom** - Use custom theme colors
3. Select your preferred theme
4. Theme preference is saved to registry: `HKEY_CURRENT_USER\Software\SandboxStart`

**Custom themes:**
- You can define custom color schemes
- Colors are saved in registry for persistence
- Example custom theme: "Hacker Terminal" (green text on black background)

### WSB Theme Sync

Windows Sandbox always syncs with the Windows system theme, regardless of GUI theme setting.

**How it works:**
1. SandboxStart reads Windows theme settings from host registry:
   - `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize`
   - `AppsUseLightTheme` (app theme)
   - `SystemUsesLightTheme` (system theme)
2. Settings are embedded in sandbox bootstrap script
3. Sandbox applies same theme settings on startup
4. If Notepad++ is installed later, theme is automatically synced

**Registry values:**
- `0` = Dark mode
- `1` = Light mode

**Example:**
```powershell
# Host system in dark mode
AppsUseLightTheme = 0
SystemUsesLightTheme = 0

# Sandbox will also use dark mode
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize" -Name "AppsUseLightTheme" -Value 0
```

### Right-Click Context Menu

Right-clicking the main dialog opens a context menu with advanced options:

**Menu items:**
- **Theme Options** (submenu)
  - Auto (follow Windows theme)
  - Light
  - Dark
  - Custom
- **Context Menu Integration** - Enable/disable Windows Explorer integration
- **About** - Version information

**Theme independence:**
- GUI theme setting does NOT affect sandbox theme
- Sandbox always follows Windows system theme
- GUI theme is a personal preference for the dialog only

### Custom Theme Example

**Hacker Terminal theme:**
- Background: Black (`#000000`)
- Foreground: Bright Green (`#00FF00`)
- Button background: Dark Green (`#003300`)
- Textbox background: Very Dark Green (`#001100`)

This theme is shown in the README screenshots.

## Windows Explorer Context Menu Integration

SandboxStart can add "Test in Windows Sandbox" to the Windows Explorer context menu for quick testing.

### How to Enable

**Method 1: Via GUI Right-Click Menu**

1. Run SandboxStart
2. Right-click anywhere on the main dialog
3. Select **Context Menu Integration**
4. Choose:
   - **Add to context menu** - Enables integration
   - **Remove from context menu** - Disables integration

**Method 2: Via Registry (Manual)**

The integration adds registry keys to:
```
HKEY_CLASSES_ROOT\*\shell\SandboxStart
HKEY_CLASSES_ROOT\Directory\shell\SandboxStart
```

### How It Works

When enabled:
1. Registry entries are created for files and folders
2. "Test in Windows Sandbox" appears in context menu
3. Right-click any file or folder in Windows Explorer
4. Select "Test in Windows Sandbox"
5. SandboxStart launches with the selected item pre-configured

### Windows 11 Note

**Important:** On Windows 11, the context menu appears in the **classic context menu only**.

**How to access on Windows 11:**

**Method 1: Shift+Right-click**
- Hold **Shift** key
- Right-click file or folder
- Classic context menu appears with "Test in Windows Sandbox"

**Method 2: "Show more options"**
- Right-click file or folder
- Click **"Show more options"** at bottom of menu
- Classic context menu appears with "Test in Windows Sandbox"

**Why this happens:**
- Windows 11 uses new simplified context menu by default
- Classic menu is still available via "Show more options"
- SandboxStart integrates with classic menu (standard registry approach)

### Removing Integration

**Via GUI:**
1. Right-click SandboxStart main dialog
2. Select **Context Menu Integration**
3. Choose **Remove from context menu**
4. Registry entries are deleted

**Via Manual Registry Cleanup:**
1. Open Registry Editor (`regedit`)
2. Delete these keys if they exist:
   - `HKEY_CLASSES_ROOT\*\shell\SandboxStart`
   - `HKEY_CLASSES_ROOT\Directory\shell\SandboxStart`

## High-DPI Support

SandboxStart includes automatic high-DPI scaling support for monitors with >100% DPI scaling.

### Automatic Scrollbar

The GUI automatically adds a vertical scrollbar when the form exceeds the screen's working area.

**How it works:**
1. Form detects screen working area (excludes taskbar)
2. Compares form content height to available screen height
3. If content exceeds available height, enables vertical scrollbar
4. Automatically resizes form to fit screen

**DPI scaling behavior:**

| DPI Scaling | Form Height | Scrollbar |
|-------------|-------------|-----------|
| 100% (1920x1080) | ~740px | No scrollbar |
| 125% | ~925px | No scrollbar (fits on most screens) |
| 150% | ~1110px | Vertical scrollbar appears |
| 175% | ~1295px | Vertical scrollbar appears |
| 200%+ | ~1480px+ | Vertical scrollbar appears |

**Scrollbar characteristics:**
- Only vertical scrollbar (never horizontal)
- Smooth scrolling with mouse wheel
- Preserves control centering (equal left/right margins)
- All controls remain accessible via scrolling

### Layout Dimensions

**Form specifications:**
- Form Size: 465 x 740 pixels (at 100% DPI)
- Control Width: 409 pixels
- Left Margin: 20 pixels
- Right Margin: ~20 pixels
- Scrollbar Width: 17 pixels (when visible)

**Auto-scaling:**
- All dimensions scale proportionally with DPI
- Layout remains consistent across DPI levels
- Controls maintain proper spacing and alignment

### Testing at Different DPI

To test SandboxStart at different DPI levels:

1. Right-click Desktop
2. Select **Display settings**
3. Change **Scale and layout** percentage
4. Run SandboxStart
5. Verify scrollbar appears (if needed) and all controls are accessible

**Recommended DPI levels for testing:**
- 100% - Standard (no scrollbar)
- 125% - Common laptop setting (no scrollbar)
- 150% - High-DPI laptop (scrollbar appears)
- 175% - Very high-DPI (scrollbar appears)

## WinGet Version Selection

SandboxStart allows you to select specific WinGet versions for testing compatibility.

### Version Dropdown

**How it works:**
1. Dropdown is dynamically populated from GitHub API
2. Lists all stable WinGet releases
3. Sorted by version (newest first)
4. Includes release date and version number

**Example versions:**
- v1.7.10582 (2024-03-15)
- v1.6.3133 (2024-01-20)
- v1.5.2201 (2023-11-10)

### When to Specify a Version

**Testing compatibility:**
- Verify package works with specific WinGet version
- Test minimum WinGet version requirements
- Reproduce bugs in older versions

**Avoiding bleeding-edge issues:**
- Latest version may have new bugs
- Use stable previous version for critical testing
- Validate manifests before submitting to winget-pkgs

**Package manifest testing:**
- Test `MinimumOSVersion` and `WinGetVersion` requirements
- Validate package behavior across WinGet versions
- Ensure backward compatibility

### Prerelease Option

**What it does:**
- Uses latest pre-release/beta version of WinGet
- Checkbox is independent of version dropdown
- Overrides version selection if checked

**When to use:**
- Testing new WinGet features before stable release
- Contributing to WinGet development
- Debugging issues reported in prerelease builds
- Early adoption of new functionality

**Warning:** Prerelease versions may be unstable, have bugs, or breaking changes.

### Leaving Version Blank

**Default behavior:**
- If version dropdown is empty, latest stable release is used
- WinGet is downloaded from official GitHub releases
- Most common and recommended option

### Version Caching

**Cache behavior:**
- Downloaded WinGet versions are cached locally
- Cache location: `%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\`
- Reused across sandbox launches (faster startup)
- Cleared via "Clean (cached dependencies)" option

## Update Checking

SandboxStart automatically checks for updates and notifies you when a new version is available.

### Automatic Check

**When it happens:**
- On every GUI startup
- Uses GitHub API to check latest release
- Compares local version with GitHub latest release

**What you see:**
- If update available: Notification message appears
- Message includes version number and download link
- If no update: No message (silent check)

**Example notification:**
```
A new version of SandboxStart is available!
Current version: v1.2.0.0
Latest version: v1.3.0.0

Click here to download: https://github.com/KnifMelti/SandboxStart/releases/latest
```

### GitHub API Caching

**To prevent rate limiting:**
- Update check results are cached for 60 minutes
- Subsequent startups within 60 minutes use cached data
- Cache location: `%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\GitHubCache\`

**API rate limits:**
- Without authentication: 60 requests per hour per IP
- With Personal Access Token: 5,000 requests per hour
- Caching reduces API usage by 95%+

**See [Developer Guide](Developer-Guide#github-api-integration) for detailed GitHub API information.**

### Manual Update

**How to update:**
1. Visit [Releases page](https://github.com/KnifMelti/SandboxStart/releases/latest)
2. Download latest `SandboxStart-v#.#.#.#.zip`
3. Extract to new location (or overwrite existing)
4. Run `SandboxStart.ps1` from new location
5. Start Menu shortcut will auto-update

**Follow-script-location feature:**
- If you move SandboxStart folder, run `SandboxStart.ps1` once from new location
- Start Menu shortcut automatically updates to new path
- No manual shortcut editing required

### Version Information

**Check current version:**
1. Right-click SandboxStart main dialog
2. Select **About**
3. Version information is displayed

**Version format:** `vMajor.Minor.Build.Revision` (e.g., v1.2.0.0)

### Release Notes

**View changes:**
- Visit [Releases page](https://github.com/KnifMelti/SandboxStart/releases)
- Each release includes detailed changelog
- Release notes describe new features, bug fixes, and improvements

## Next Steps

- Explore [Script Mapping System](Script-Mapping-System) for custom script creation
- Learn about [Package List System](Package-List-System) for package management
- Check [Troubleshooting](Troubleshooting) if you encounter issues
- See [Developer Guide](Developer-Guide) for contributing to SandboxStart
