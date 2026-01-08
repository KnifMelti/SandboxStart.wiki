# Developer Guide

Technical information for contributors and developers working with SandboxStart.

## Table of Contents

- [Source Code Structure](#source-code-structure)
- [Running from Source](#running-from-source)
- [Git Submodule Management](#git-submodule-management)
- [Development Workflow](#development-workflow)
- [File Encoding Requirements](#file-encoding-requirements)
- [GitHub API Integration and Caching](#github-api-integration-and-caching)
- [Contributing Guidelines](#contributing-guidelines)
- [Pull Request Process](#pull-request-process)

## Source Code Structure

SandboxStart source code is organized in the `Source/` directory.

### Directory Layout

```
SandboxStart/
├── Source/                          # Development directory
│   ├── SandboxStart.ps1            # Main launcher
│   ├── startmenu-icon.ico          # Icon for Start Menu shortcut
│   ├── Test-WindowsSandbox.ps1     # WSB detection/installation
│   ├── Update-StartMenuShortcut.ps1 # Shortcut management
│   ├── shared/                      # Git submodule (SandboxTest-Shared)
│   │   ├── SandboxTest.ps1         # Core sandbox function
│   │   ├── Shared-Helpers.ps1      # Helper functions (GitHub API, etc.)
│   │   └── Show-SandboxTestDialog.ps1 # GUI dialog
│   ├── assets/                      # Assets for releases
│   │   ├── icon.png                # Project icon
│   │   ├── GUI.png                 # Screenshot for README
│   │   ├── scripts/                # Default scripts (uploaded to GitHub releases)
│   │   │   ├── Std-WAU.ps1
│   │   │   ├── Std-Manifest.ps1
│   │   │   ├── Std-Install.ps1
│   │   │   └── Std-File.ps1
│   │   └── IntuneWinAppUtilDecoder.exe # Intune package decoder
│   └── wsb/                         # Working directory (created at runtime)
│       ├── script-mappings.txt     # Pattern → Script mappings
│       ├── package-lists.ini       # Package list configuration
│       ├── AutoInstall.txt         # Special auto-install list
│       ├── Std-*.ps1               # Default scripts (downloaded at runtime)
│       ├── Std-*.txt               # Default package lists (from GitHub)
│       └── [custom scripts/lists]  # User-created files
├── README.md                        # Project documentation
├── CLAUDE.md                        # Claude Code instructions
└── wiki/                            # Wiki pages
    ├── Home.md
    ├── Getting-Started.md
    └── ... (other wiki pages)
```

### Key Files

**Main Launcher (SandboxStart.ps1):**
- Entry point for the application
- Loads required functions from other scripts
- Creates/updates Start Menu shortcut
- Checks Windows Sandbox availability
- Launches GUI dialog

**Windows Sandbox Detection (Test-WindowsSandbox.ps1):**
- Detects if Windows Sandbox is installed
- Offers to enable the feature (requires admin)
- Handles pending reboot scenarios

**Shortcut Management (Update-StartMenuShortcut.ps1):**
- Creates Start Menu shortcut on first run
- Updates shortcut when script location changes ("follow-script-location" feature)
- Returns `$true` if shortcut was just created

**GUI Dialog (shared/Show-SandboxTestDialog.ps1):**
- Windows Forms dialog for configuration
- Handles script mapping logic
- Downloads default scripts from GitHub
- Calls `SandboxTest` function with configured parameters

**Core Sandbox Function (shared/SandboxTest.ps1):**
- Downloads and caches WinGet CLI and dependencies
- Generates Windows Sandbox configuration (`.wsb` XML file)
- Creates bootstrap script executed inside sandbox
- Launches Windows Sandbox with configured parameters

**Helper Functions (shared/Shared-Helpers.ps1):**
- GitHub API integration with caching
- Default script/package list synchronization
- Utility functions used across the project

## Running from Source

Always work in the `Source/` directory when developing.

### Development Environment Setup

1. **Clone the repository:**
   ```powershell
   git clone https://github.com/KnifMelti/SandboxStart.git
   cd SandboxStart
   ```

2. **Initialize submodules:**
   ```powershell
   git submodule update --init --recursive
   ```

3. **Navigate to Source directory:**
   ```powershell
   cd Source
   ```

4. **Run SandboxStart:**
   ```powershell
   .\SandboxStart.ps1
   ```

### Development vs Release Structure

**Development (Source/):**
```
Source/
├── SandboxStart.ps1
├── shared/
│   └── SandboxTest.ps1
└── ... (other files)
```

**Release (extracted ZIP):**
```
SandboxStart/
├── SandboxStart.ps1
├── shared/
│   └── SandboxTest.ps1
└── ... (other files)
```

**Important:** Release ZIPs extract scripts to root level (no `Source/` folder for end users), but development always happens in `Source/`.

### Testing Local Changes

**Test GUI changes:**
```powershell
cd Source
.\SandboxStart.ps1
```

**Test SandboxTest function directly:**
```powershell
cd Source
. .\shared\SandboxTest.ps1

# Call function with parameters
SandboxTest -FolderToMap "C:\Test" -SandboxFolderName "TestFolder"
```

**Test helper functions:**
```powershell
cd Source
. .\shared\Shared-Helpers.ps1

# Test GitHub API
$releases = Get-GitHubReleases -Owner "microsoft" -Repo "winget-cli"
$releases | Select-Object name, published_at
```

## Git Submodule Management

The `Source/shared/` directory is a git submodule containing shared code used by both SandboxStart and WAU-Settings-GUI.

### Submodule Repository

**Name:** SandboxTest-Shared
**URL:** https://github.com/KnifMelti/SandboxTest-Shared
**Purpose:** Share common functionality between SandboxStart and WAU-Settings-GUI

### Initial Setup

```powershell
# Clone with submodules (recommended)
git clone --recursive https://github.com/KnifMelti/SandboxStart.git

# Or initialize submodules after cloning
git clone https://github.com/KnifMelti/SandboxStart.git
cd SandboxStart
git submodule update --init --recursive
```

### Updating Submodule to Latest

```powershell
# Navigate to submodule directory
cd Source/shared

# Pull latest changes from submodule repository
git pull origin master

# Return to parent repository
cd ../..

# Commit submodule update
git add Source/shared
git commit -m "Update submodule commit reference (description of changes)"
```

### Making Changes to Shared Code

When editing files in `Source/shared/`:

**Step 1: Make changes in submodule**
```powershell
cd Source/shared
# Edit files (SandboxTest.ps1, Shared-Helpers.ps1, etc.)
git add .
git commit -m "Your commit message"
git push origin master
```

**Step 2: Update parent repository**
```powershell
cd ../..
git add Source/shared
git commit -m "Update submodule commit reference (description of changes)"
git push origin master
```

**Important:** Always commit changes in the submodule repository first, then update the parent repository to reference the new commit.

### Checking Submodule Status

```powershell
# View submodule status
git submodule status

# Output example:
# +abc123def456 Source/shared (heads/master)
# The "+" indicates uncommitted changes in parent repo
```

### Common Submodule Issues

**Issue: Submodule directory is empty**

**Solution:**
```powershell
git submodule update --init --recursive
```

**Issue: Submodule shows modified in git status**

**Cause:** Parent repository references a different commit than what's checked out in submodule.

**Solution:**
```powershell
# Update submodule to referenced commit
git submodule update

# Or commit new submodule reference
git add Source/shared
git commit -m "Update submodule reference"
```

## Development Workflow

Follow these best practices when developing SandboxStart.

### Making Changes

**1. Create a feature branch:**
```powershell
git checkout -b feature/your-feature-name
```

**2. Make your changes:**
- Edit files in `Source/` directory
- Test thoroughly
- Follow coding standards

**3. Test changes:**
```powershell
cd Source
.\SandboxStart.ps1
```

**4. Commit changes:**
```powershell
git add .
git commit -m "Add feature: your feature description"
```

**5. Push to GitHub:**
```powershell
git push origin feature/your-feature-name
```

**6. Create Pull Request:**
- Go to GitHub repository
- Click "New Pull Request"
- Select your feature branch
- Describe your changes
- Submit PR

### Coding Standards

**PowerShell Scripts:**
- Use **TAB characters** for indentation (not spaces)
- Use **CRLF line endings** (Windows standard)
- Use **UTF-8 encoding** for scripts with international characters
- Use **ASCII encoding** for metadata files (script-mappings.txt, .ini files)
- Follow PowerShell naming conventions (Verb-Noun for functions)
- Add comments for complex logic
- Use descriptive variable names

**Example:**
```powershell
# Good - clear variable names, proper indentation (tabs)
function Get-SandboxConfiguration {
	[CmdletBinding()]
	param(
		[Parameter(Mandatory)]
		[string]$FolderPath
	)

	# Validate folder exists
	if (-not (Test-Path $FolderPath)) {
		Write-Error "Folder not found: $FolderPath"
		return $null
	}

	# Return configuration object
	return @{
		FolderPath = $FolderPath
		SandboxName = Split-Path $FolderPath -Leaf
	}
}
```

**GUI Code:**
- Keep layout consistent with existing design
- Test at multiple DPI scaling levels (100%, 125%, 150%, 175%)
- Ensure vertical scrollbar appears correctly when needed
- Maintain equal left/right margins (centered controls)

**Comments:**
- All comments must be in **English**
- Explain "why", not "what" (code shows what)
- Add documentation comments for functions

### Testing Checklist

Before submitting a pull request:

- [ ] Code runs without errors from `Source/` directory
- [ ] Tested at multiple DPI levels (100%, 125%, 150%)
- [ ] No horizontal scrollbar in GUI (all DPI levels)
- [ ] File encoding is correct (UTF-8 for scripts, ASCII for metadata)
- [ ] Line endings are CRLF (Windows standard)
- [ ] Indentation uses TAB characters
- [ ] Comments are in English
- [ ] Submodule changes committed first (if applicable)
- [ ] No hardcoded paths (use variables)
- [ ] Error handling is in place

## File Encoding Requirements

Critical: All PowerShell scripts and configuration files MUST use Windows CRLF line endings and consistent encoding.

### Encoding Rules

**PowerShell Scripts (.ps1):**
- **UTF-8 encoding** (with or without BOM)
- **CRLF line endings**
- **TAB characters for indentation**

**Why UTF-8?** Preserves international characters in `$SandboxFolderName` variable.

**Example:** Folder "Testmäp" becomes "Test???p" with ASCII encoding (breaks script).

**Configuration Files (.txt, .ini, .wsb):**

| File Type | Encoding | Line Endings | Indentation |
|-----------|----------|--------------|-------------|
| **script-mappings.txt** | ASCII | CRLF | Tabs |
| **package-lists.ini** | ASCII | CRLF | Tabs |
| **.wsb files** | UTF-8 with BOM | CRLF | Tabs |
| **packages.txt** | ASCII | CRLF | N/A (one ID per line) |
| **PowerShell scripts** | UTF-8 | CRLF | Tabs |

### Why UTF-8 with BOM for .wsb Files?

**Issue #8 Background:**
- Prior to fix: `.wsb` files used ASCII encoding
- ASCII converted non-ASCII characters to "???" (e.g., "Testmäp" → "Test???p")
- Caused error 0x8007007b when paths contained international characters
- Solution: Changed to UTF-8 encoding with BOM

**UTF-8 BOM is required for Windows Sandbox XML parsing with international characters.**

### Converting File Encoding

**Via PowerShell:**
```powershell
# Convert to UTF-8
$content = Get-Content "YourScript.ps1" -Raw
$content | Out-File "YourScript.ps1" -Encoding UTF8 -NoNewline

# Convert to ASCII
$content = Get-Content "script-mappings.txt" -Raw
$content | Set-Content "script-mappings.txt" -Encoding ASCII
```

**Via Text Editor:**

**Notepad++:**
1. Open file
2. Encoding → Convert to UTF-8 (or UTF-8-BOM)
3. Edit → EOL Conversion → Windows (CR LF)
4. Save

**VS Code:**
1. Open file
2. Bottom right: Click encoding (e.g., "UTF-8")
3. Select "Save with Encoding" → "UTF-8" or "UTF-8 with BOM"
4. Bottom right: Click "LF" or "CRLF"
5. Select "CRLF"
6. Save

### Verifying Encoding

**Via PowerShell:**
```powershell
# Check file encoding
$bytes = [System.IO.File]::ReadAllBytes("YourScript.ps1")
if ($bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF) {
    Write-Host "UTF-8 with BOM"
} else {
    Write-Host "UTF-8 without BOM or ASCII"
}
```

**Via unix2dos (if available):**
```bash
file YourScript.ps1
# Output: ASCII text, with CRLF line terminators
# Or: UTF-8 Unicode text, with CRLF line terminators
```

### Tab vs Spaces

**Rule:** Always use **TAB characters** for indentation, never spaces.

**Why?**
- Maintains consistency across all PowerShell files
- Project standard (all existing files use tabs)
- Easier to navigate with Tab key

**Configure Your Editor:**

**VS Code:**
```json
{
  "editor.insertSpaces": false,
  "editor.detectIndentation": false,
  "files.eol": "\r\n"
}
```

**Notepad++:**
1. Settings → Preferences → Language
2. Tab Settings: Check "Use tab character"
3. Tab size: 4

## GitHub API Integration and Caching

SandboxStart uses GitHub API with intelligent caching to minimize rate limiting.

### Overview

**Module:** `Source/shared/Shared-Helpers.ps1`

**API Usage:**
1. **WinGet CLI releases** (`microsoft/winget-cli`) - Fetch available WinGet versions
2. **Default scripts** (`KnifMelti/SandboxStart`) - Auto-download default scripts
3. **Update checking** (`KnifMelti/SandboxStart/releases/latest`) - Check for new releases

### Rate Limiting

**Without authentication:**
- 60 requests per hour per IP address

**With Personal Access Token (PAT):**
- 5,000 requests per hour

**For developers:** Configure PAT for higher rate limit during development.

### Caching System

**Cache Location:**
```
%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\SandboxTest\GitHubCache\
```

**Cache Structure:**
```
GitHubCache/
├── releases_microsoft_winget-cli.json      # Cached WinGet releases
├── releases_KnifMelti_SandboxStart.json    # SandboxStart releases
├── contents_KnifMelti_SandboxStart_scripts.json # Default scripts list
└── cache_metadata.json                      # Cache timestamps and expiry
```

**Cache Behavior:**
- **TTL:** 60 minutes (configurable)
- **Automatic validation:** Checks if cache is expired
- **Fallback:** Uses expired cache if API is unavailable
- **Clear cache:** Via "Clean (cached dependencies)" option in GUI

### Fallback Chain

When fetching GitHub data, the system follows this fallback chain:

1. **Try local cache** (if < 60 minutes old)
2. **Try API with PAT** (if `$env:GITHUB_PAT` is set)
3. **Try API without authentication**
4. **Use expired cache** (if available)
5. **Try Atom feed** (for releases only)
6. **Return error** (with clear user message)

### Performance Benefits

- **First run:** 3-4 API calls (cached for 60 minutes)
- **Subsequent runs:** 0 API calls (within cache window)
- **95%+ reduction** in API usage for typical workflows

### Developer Setup: Personal Access Token (Optional)

**For repository owners and developers only.** End users do not need PAT.

**Why Use PAT?**
- Increases rate limit from 60 to 5,000 requests/hour
- Useful during development/testing with frequent runs
- No downside if not configured (system falls back gracefully)

**Setup Instructions:**

**1. Create PAT on GitHub:**
- Go to: GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)
- Click "Generate new token"
- Name: "SandboxStart Development"
- Scopes: Select **"public_repo"** (read access to public repositories)
- Expiration: Choose appropriate duration
- Click "Generate token" and **copy the token immediately**

**2. Set Environment Variable:**

**Temporary (current PowerShell session):**
```powershell
$env:GITHUB_PAT = "ghp_xxxxxxxxxxxx"
```

**Permanent (PowerShell profile):**
```powershell
# Edit profile
notepad $PROFILE

# Add this line:
$env:GITHUB_PAT = "ghp_xxxxxxxxxxxx"

# Save and restart PowerShell
```

**3. Verify PAT is Working:**
```powershell
# Run SandboxStart with Verbose mode
.\SandboxStart.ps1 -Verbose

# Look for message: "Using authenticated API request (PAT)"
```

**Security Warning:**
- **NEVER commit your PAT to Git!**
- PAT tokens provide access to your GitHub account
- Always use environment variables (not tracked by Git)
- If token is exposed, immediately revoke it on GitHub

### API Helper Functions

The `Shared-Helpers.ps1` module provides these functions:

**Get-GitHubReleases:**
```powershell
# Fetch releases with caching
$releases = Get-GitHubReleases -Owner "microsoft" -Repo "winget-cli"
```

**Get-GitHubFolderContents:**
```powershell
# List folder contents with caching
$scripts = Get-GitHubFolderContents -Owner "KnifMelti" -Repo "SandboxStart" -Path "Source/assets/scripts"
```

**Get-GitHubLatestRelease:**
```powershell
# Get latest release info
$latest = Get-GitHubLatestRelease -Owner "KnifMelti" -Repo "SandboxStart"
```

**Test-GitHubApiLimit:**
```powershell
# Check rate limit status
Test-GitHubApiLimit

# Output:
# Remaining : 4998
# Limit     : 5000
# ResetTime : 12/29/2025 11:30:00 AM
```

**Clear-GitHubCache:**
```powershell
# Clear all cached data
Clear-GitHubCache
```

### Cache Management

**Manual cache clearing:**
```powershell
# Load module
. "Source\shared\Shared-Helpers.ps1"

# Clear cache
Clear-GitHubCache
```

**Automatic cache clearing:**
- User clicks "Clean (cached dependencies)" in GUI
- All cached data is deleted (GitHub API cache + WinGet dependencies)

## Contributing Guidelines

We (maybe) welcome contributions! Please follow these guidelines.

### Before You Start

1. **Check existing issues:**
   - Search [GitHub Issues](https://github.com/KnifMelti/SandboxStart/issues)
   - See if someone is already working on it

2. **Open an issue first:**
   - Describe the feature or bug
   - Discuss approach with maintainers
   - Get feedback before writing code

3. **Fork the repository:**
   - Click "Fork" on GitHub
   - Clone your fork locally

### Types of Contributions

**Bug Fixes:**
- Clearly describe the bug
- Provide steps to reproduce
- Test the fix thoroughly
- Include screenshots if applicable

**New Features:**
- Describe the feature and use case
- Discuss implementation approach first
- Follow existing code patterns
- Add documentation

**Documentation:**
- Fix typos or clarify instructions
- Add examples
- Improve README or wiki pages
- Keep language clear and concise

**Default Scripts:**
- Create new `Std-*.ps1` script
- Add to `Source/assets/scripts/`
- Update `script-mappings.txt`
- Upload to GitHub releases as asset
- Document in README

**Package Lists:**
- Create new `Std-*.txt` package list
- Add to GitHub releases as asset
- Document packages included
- Test installation thoroughly

### Code Review

All contributions go through code review:

**What reviewers check:**
- Code quality and clarity
- Follows coding standards
- Proper error handling
- Test coverage
- Documentation updates
- No breaking changes (unless discussed)

**Be patient:**
- Maintainers may have limited time
- Be open to feedback and suggestions
- Make requested changes promptly

### Language Requirements

**All code and documentation must be in English:**
- Comments in code
- Documentation files (README, wiki)
- Commit messages
- Pull request descriptions
- Issue reports

**Why?**
- Ensures all contributors can understand and collaborate
- Maintains consistency across project
- Facilitates code reviews

## Pull Request Process

Follow these steps to submit a pull request.

### Step 1: Prepare Your Changes

```powershell
# Fork and clone repository
git clone https://github.com/YOUR_USERNAME/SandboxStart.git
cd SandboxStart

# Initialize submodules
git submodule update --init --recursive

# Create feature branch
git checkout -b feature/your-feature-name

# Make your changes in Source/ directory
cd Source
# ... edit files ...

# Test changes
.\SandboxStart.ps1
```

### Step 2: Commit Changes

```powershell
# Stage changes
git add .

# Commit with descriptive message
git commit -m "Add feature: your feature description

- Detailed change 1
- Detailed change 2
- Fixes #123 (if applicable)"

# Push to your fork
git push origin feature/your-feature-name
```

### Step 3: Create Pull Request

1. Go to your fork on GitHub
2. Click "New Pull Request"
3. Select base repository: `KnifMelti/SandboxStart`
4. Select base branch: `master`
5. Select compare branch: `feature/your-feature-name`
6. Fill in PR template:

**Title:**
```
Add feature: Brief description
```

**Description:**
```
## Summary
Brief description of changes.

## Changes
- Change 1
- Change 2
- Change 3

## Testing
- [ ] Tested at 100% DPI
- [ ] Tested at 125% DPI
- [ ] Tested at 150% DPI
- [ ] No horizontal scrollbar
- [ ] All controls accessible
- [ ] No errors in console

## Screenshots
(if applicable)

## Related Issues
Fixes #123
```

### Step 4: Code Review

- Respond to reviewer comments
- Make requested changes:
  ```powershell
  # Make changes
  git add .
  git commit -m "Address review comments"
  git push origin feature/your-feature-name
  ```
- Be patient and respectful

### Step 5: Merge

Once approved:
- Maintainer will merge your PR
- Your changes will be included in next release
- Congratulations! You're a contributor!

### Common PR Mistakes

**Avoid these common mistakes:**

1. **Not testing thoroughly**
   - Always test at multiple DPI levels
   - Test all affected features
   - Test edge cases

2. **Wrong encoding/line endings**
   - Use UTF-8 for scripts
   - Use CRLF line endings
   - Use TAB characters for indentation

3. **Hardcoded paths**
   - Always use variables (e.g., `$SandboxFolderName`)
   - No absolute paths like `C:\MyFolder`

4. **Breaking changes without discussion**
   - Discuss major changes first
   - Maintain backward compatibility
   - Update documentation

5. **Committing submodule changes incorrectly**
   - Commit in submodule first
   - Then commit submodule reference in parent repo

6. **Missing documentation**
   - Update README if adding features
   - Add code comments
   - Update wiki if needed

### After Your PR is Merged

1. **Sync your fork:**
   ```powershell
   git checkout master
   git pull upstream master
   git push origin master
   ```

2. **Delete feature branch:**
   ```powershell
   git branch -d feature/your-feature-name
   git push origin --delete feature/your-feature-name
   ```

3. **Celebrate!** Your contribution is now part of SandboxStart!

## Next Steps

- Review [Architecture](Architecture) for technical deep dive
- Check [Use Cases](Use-Cases) for real-world scenarios
- See [Troubleshooting](Troubleshooting) for common issues
- Explore [Advanced Features](Advanced-Features) for customization

## Resources

**Official Documentation:**
- [Windows Sandbox Overview](https://docs.microsoft.com/windows/security/threat-protection/windows-sandbox/windows-sandbox-overview)
- [WinGet Documentation](https://docs.microsoft.com/windows/package-manager/)
- [PowerShell Documentation](https://docs.microsoft.com/powershell/)

**Related Projects:**
- [SandboxTest-Shared](https://github.com/KnifMelti/SandboxTest-Shared) (submodule)
- [WAU-Settings-GUI](https://github.com/KnifMelti/WAU-Settings-GUI) (parent project)
- [Microsoft SandboxTest](https://github.com/microsoft/winget-pkgs/blob/master/Tools/SandboxTest.ps1) (original inspiration)

**Community:**
- [GitHub Issues](https://github.com/KnifMelti/SandboxStart/issues)
- [GitHub Discussions](https://github.com/KnifMelti/SandboxStart/discussions)
