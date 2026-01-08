# Use Cases

Real-world scenarios and examples for using SandboxStart.

## Table of Contents

- [For Home Users](#for-home-users)
- [For Developers](#for-developers)
- [For IT Professionals](#for-it-professionals)
- [For Package Maintainers](#for-package-maintainers)
- [For Security Professionals](#for-security-professionals)

## For Home Users

Home users can safely test software before installing it on their main system.

### Scenario 1: Testing Downloaded Software

**Problem:** You downloaded a program from the internet but aren't sure if it's safe or if you'll actually use it.

**Solution with SandboxStart:**

1. Download the installer (e.g., `NewApp-Setup.exe`)
2. Run SandboxStart
3. Click **[Folder...]** and select download folder
4. Click **OK** to launch sandbox
5. Test the application in isolated environment
6. If you like it, install on main system
7. If you don't like it, close sandbox (everything is discarded)

**Benefits:**
- No risk to main system
- No leftover files or registry entries
- No uninstaller needed if you don't like it
- Safe to test potentially unwanted programs (PUPs)

**Example:**
```
Downloaded: FreeVideoConverter-Setup.exe
Testing in sandbox reveals: Bundled adware and toolbars
Decision: Don't install on main system
Result: Main system remains clean
```

### Scenario 2: Trying New Applications

**Problem:** You want to try several similar applications to find the best one.

**Solution with SandboxStart:**

1. Download installers for all applications
2. Test each one in sandbox
3. Compare features and performance
4. Install your favorite on main system

**Example workflow:**
```
Testing 5 video editors:
1. Test Editor A in sandbox → Too complex
2. Test Editor B in sandbox → Missing features
3. Test Editor C in sandbox → Perfect!
4. Close sandbox (A and B are discarded)
5. Install Editor C on main system
```

**Benefits:**
- No need to install and uninstall multiple programs
- No accumulated bloatware
- Clean comparison environment
- Fast evaluation

### Scenario 3: Testing System Tweaks

**Problem:** You want to try registry tweaks or system modifications without risking your main system.

**Solution with SandboxStart:**

1. Create a PowerShell script with your tweaks
2. Load script in SandboxStart
3. Test tweaks in sandbox
4. Observe effects
5. If satisfied, apply to main system manually

**Example script:**
```powershell
# Test registry tweak in sandbox
Set-ItemProperty -Path "HKCU:\Control Panel\Desktop" -Name "MenuShowDelay" -Value "0"

# Test Explorer setting
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" -Name "LaunchTo" -Value 1

# Restart Explorer to see effect
Stop-Process -Name explorer -Force
```

**Benefits:**
- Safe experimentation
- No risk of breaking main system
- Can test multiple configurations quickly
- Easy to revert (just close sandbox)

### Scenario 4: Experimenting with Software Configurations

**Problem:** You want to test different configuration options for an application.

**Solution with SandboxStart:**

1. Create package list with the application
2. Create different configuration scripts
3. Test each configuration in sandbox
4. Choose the best one for main system

**Example (testing Notepad++ themes):**

**Package list (Notepad++.txt):**
```
Notepad++.Notepad++
```

**Test script:**
```powershell
# Wait for Notepad++ installation
Start-Sleep -Seconds 10

# Copy custom theme files
$themePath = "$env:APPDATA\Notepad++\themes"
Copy-Item "C:\Users\WDAGUtilityAccount\Desktop\MyThemes\*.xml" $themePath

# Launch Notepad++ to see theme
Start-Process "notepad++"
```

**Benefits:**
- Test different settings safely
- No need to modify main installation
- Quick iterations
- Clean environment each time

### Scenario 5: Testing Scripts from the Internet

**Problem:** You found a useful PowerShell script online but want to test it before running on your main system.

**Solution with SandboxStart:**

1. Download the script
2. Load it in SandboxStart script editor
3. Review the code
4. Test in sandbox
5. If safe and useful, run on main system

**Example:**
```
Found: Windows optimization script on Reddit
Review: Script modifies registry and services
Test in sandbox: Works well, no issues
Decision: Safe to run on main system
```

**Benefits:**
- Verify script behavior before running
- Detect malicious code
- Safe experimentation
- No system damage from bad scripts

## For Developers

Developers can test installers, validate builds, and debug installation issues.

### Scenario 1: Testing Application Installers

**Problem:** You created an installer for your application and need to test it in a clean environment.

**Solution with SandboxStart:**

1. Build your installer (e.g., `MyApp-Setup.msi`)
2. Run SandboxStart
3. Map folder containing installer
4. Test installation process
5. Verify application works correctly
6. Test uninstaller
7. Close sandbox and rebuild if issues found

**Benefits:**
- Always test in pristine environment
- No residual files from previous tests
- Fast iteration (new sandbox every time)
- Detect installation issues early

**Example workflow:**
```
Build 1: Test installer → Missing DLL
Build 2: Test installer → Registry key error
Build 3: Test installer → Perfect!
```

### Scenario 2: Testing Different WinGet Package Versions

**Problem:** You need to verify your application works with different WinGet CLI versions.

**Solution with SandboxStart:**

1. Select specific WinGet version from dropdown
2. Create test script that installs your package
3. Launch sandbox
4. Verify installation works
5. Repeat with different WinGet versions

**Example test matrix:**
```
WinGet v1.7.10582 → Package installs successfully
WinGet v1.6.3133  → Package installs successfully
WinGet v1.5.2201  → Error: MinimumOSVersion not met
```

**Benefits:**
- Validate minimum WinGet version requirements
- Test backward compatibility
- Identify version-specific issues
- Ensure broad compatibility

### Scenario 3: Validating Installation Scripts

**Problem:** You wrote a complex installation script that needs testing before deployment.

**Solution with SandboxStart:**

1. Create script in SandboxStart editor
2. Add verbose logging:
   ```powershell
   Start-Transcript -Path "$env:USERPROFILE\Desktop\InstallLog.txt"
   ```
3. Enable **Verbose** mode
4. Test in sandbox
5. Review logs
6. Fix issues
7. Test again

**Benefits:**
- Detailed execution logs
- Clean test environment every time
- Fast debugging cycles
- No impact on development machine

**Example debugging:**
```powershell
# Test script
Start-Transcript -Path "$env:USERPROFILE\Desktop\InstallLog.txt"

Write-Host "Step 1: Download dependencies..." -ForegroundColor Green
# ... download code ...

Write-Host "Step 2: Extract files..." -ForegroundColor Green
# ... extract code ...

Write-Host "Step 3: Configure application..." -ForegroundColor Green
# ... config code ...

Stop-Transcript
```

### Scenario 4: Debugging Installation Issues

**Problem:** Users report installation failures, but you can't reproduce on your machine.

**Solution with SandboxStart:**

1. Enable **Verbose** mode
2. Disable networking (if testing offline installer)
3. Test exact scenario user reported
4. Review error messages
5. Add error handling to installer
6. Test again

**Benefits:**
- Clean environment (no conflicting software)
- Reproducible test conditions
- Detailed error output
- Isolate installation issues

**Example troubleshooting:**
```
User report: "Installer fails with error 0x80070005"
Test in sandbox: Reproduces error
Root cause: Missing prerequisite (VC++ Redistributable)
Fix: Add prerequisite to installer
Test again: Success!
```

### Scenario 5: Testing Cross-Platform Scripts

**Problem:** You need to test PowerShell scripts on clean Windows installation.

**Solution with SandboxStart:**

1. Load script in editor
2. Test in sandbox (minimal Windows environment)
3. Identify dependencies not available in clean Windows
4. Add dependency checks to script
5. Test again

**Example dependency checking:**
```powershell
# Check for required module
if (-not (Get-Module -ListAvailable -Name "PSScriptAnalyzer")) {
    Write-Host "Installing PSScriptAnalyzer..." -ForegroundColor Yellow
    Install-Module PSScriptAnalyzer -Force -Scope CurrentUser
}

# Now use module
Invoke-ScriptAnalyzer -Path ".\MyScript.ps1"
```

**Benefits:**
- Detect missing dependencies
- Verify script works on clean system
- Improve script portability
- Better user experience

### Scenario 6: Testing Build Processes

**Problem:** You want to test your build script in isolated environment.

**Solution with SandboxStart:**

1. Map project folder to sandbox
2. Create build script or load existing one
3. Install required build tools via package list (e.g., Git, Python, Node.js)
4. Run build in sandbox
5. Verify build artifacts
6. Copy artifacts to mapped folder

**Package list (BuildTools.txt):**
```
Git.Git
Python.Python.3.11
Node.js
Microsoft.VisualStudioCode
```

**Build script:**
```powershell
$projectPath = "$env:USERPROFILE\Desktop\$SandboxFolderName"
cd $projectPath

# Install dependencies
npm install

# Run build
npm run build

# Verify output
if (Test-Path ".\dist\") {
    Write-Host "Build successful!" -ForegroundColor Green
} else {
    Write-Host "Build failed!" -ForegroundColor Red
}
```

**Benefits:**
- Test build in clean environment
- Verify all dependencies are documented
- Catch environment-specific issues
- Ensure reproducible builds

## For IT Professionals

IT professionals can test deployment scripts, validate installers, and check for conflicts.

### Scenario 1: Testing Deployment Scripts

**Problem:** You need to test enterprise deployment script before rolling out to thousands of machines.

**Solution with SandboxStart:**

1. Create package list with required software
2. Load deployment script
3. Test in sandbox
4. Verify all software installs correctly
5. Check for errors
6. Refine script
7. Test again

**Example deployment script:**
```powershell
# Enterprise software deployment
$logFile = "$env:USERPROFILE\Desktop\DeploymentLog.txt"
Start-Transcript -Path $logFile

# Install required software
$packages = @(
    "Microsoft.Office",
    "Adobe.Acrobat.Reader.64-bit",
    "Google.Chrome",
    "Mozilla.Firefox"
)

foreach ($package in $packages) {
    Write-Host "Installing $package..." -ForegroundColor Cyan
    winget install --id $package --silent --accept-source-agreements --accept-package-agreements
    if ($LASTEXITCODE -eq 0) {
        Write-Host "  SUCCESS" -ForegroundColor Green
    } else {
        Write-Host "  FAILED (Exit code: $LASTEXITCODE)" -ForegroundColor Red
    }
}

Stop-Transcript
```

**Benefits:**
- Safe testing before production rollout
- Identify issues early
- Verify silent installation parameters
- Test error handling

### Scenario 2: Validating MSI/EXE Installers

**Problem:** You received vendor installer and need to validate it before deployment.

**Solution with SandboxStart:**

1. Map folder containing installer
2. Enable **Verbose** mode
3. Test installation
4. Check for:
   - Silent installation support
   - Exit codes
   - Installation location
   - Registry keys
   - Shortcuts created
   - Services installed
5. Document findings
6. Create deployment package

**Validation checklist:**
```powershell
# Test installer in sandbox
Start-Transcript -Path "$env:USERPROFILE\Desktop\ValidationLog.txt"

# Test silent installation
Write-Host "Testing silent installation..." -ForegroundColor Yellow
Start-Process "Setup.exe" -ArgumentList "/S" -Wait -PassThru | ForEach-Object {
    Write-Host "Exit code: $($_.ExitCode)" -ForegroundColor Cyan
}

# Check installation path
$installPath = "C:\Program Files\VendorApp"
if (Test-Path $installPath) {
    Write-Host "Install path found: $installPath" -ForegroundColor Green
    Get-ChildItem $installPath -Recurse | Select-Object FullName, Length
} else {
    Write-Host "Install path not found!" -ForegroundColor Red
}

# Check registry keys
$regPath = "HKLM:\SOFTWARE\VendorApp"
if (Test-Path $regPath) {
    Write-Host "Registry keys created:" -ForegroundColor Green
    Get-ItemProperty $regPath
}

# Check services
$service = Get-Service -Name "VendorAppService" -ErrorAction SilentlyContinue
if ($service) {
    Write-Host "Service installed: $($service.Name) - Status: $($service.Status)" -ForegroundColor Green
}

Stop-Transcript
```

**Benefits:**
- Thorough installer validation
- Document installation behavior
- Verify vendor claims
- Prepare for deployment

### Scenario 3: Checking for Installation Conflicts

**Problem:** You need to verify new software doesn't conflict with existing applications.

**Solution with SandboxStart:**

1. Create package list with existing software
2. Install in sandbox
3. Install new software
4. Test both applications
5. Check for conflicts

**Example (testing Office add-in):**

**Existing software list (OfficeEnvironment.txt):**
```
Microsoft.Office
Adobe.Acrobat.Reader.64-bit
```

**Test script:**
```powershell
# Wait for Office installation
Write-Host "Waiting for Office installation..." -ForegroundColor Yellow
Start-Sleep -Seconds 60

# Install add-in
Write-Host "Installing add-in..." -ForegroundColor Cyan
Start-Process "MyAddIn-Setup.exe" -ArgumentList "/quiet" -Wait

# Launch Word to test
Write-Host "Launching Word to test add-in..." -ForegroundColor Green
Start-Process "winword.exe"

Read-Host "Test the add-in, then press Enter to continue..."
```

**Benefits:**
- Detect compatibility issues
- Test in realistic environment
- Verify add-in loads correctly
- Prevent production issues

### Scenario 4: Finding Installer Prerequisites

**Problem:** Installer fails with cryptic errors about missing dependencies.

**Solution with SandboxStart:**

1. Test installer in sandbox (minimal Windows)
2. Note error messages
3. Install suspected prerequisites
4. Test again
5. Document all required prerequisites

**Example troubleshooting:**
```
Test 1: Installer fails with "VCRUNTIME140.dll missing"
Fix: Add VC++ Redistributable to prerequisites

Test 2: Installer fails with ".NET Framework error"
Fix: Add .NET Framework to prerequisites

Test 3: Installer succeeds
Document: Requires VC++ 2015-2022 and .NET Framework 4.8
```

**Updated deployment script:**
```powershell
# Install prerequisites first
Write-Host "Installing prerequisites..." -ForegroundColor Yellow

# VC++ Redistributable
winget install --id Microsoft.VCRedist.2015+.x64 --silent

# .NET Framework
winget install --id Microsoft.DotNet.Framework.DeveloperPack_4 --silent

# Now install main application
Write-Host "Installing main application..." -ForegroundColor Cyan
Start-Process "Setup.exe" -ArgumentList "/S" -Wait
```

**Benefits:**
- Identify all dependencies
- Create complete deployment package
- Prevent installation failures
- Improve documentation

### Scenario 5: Testing Group Policy Scripts

**Problem:** You need to test login/logoff scripts before deploying via Group Policy.

**Solution with SandboxStart:**

1. Create script that simulates login environment
2. Load in SandboxStart
3. Test script execution
4. Verify all actions complete successfully
5. Check for errors

**Example login script test:**
```powershell
# Simulate login script
$logFile = "$env:USERPROFILE\Desktop\LoginScriptLog.txt"
Start-Transcript -Path $logFile

Write-Host "Simulating user login..." -ForegroundColor Yellow

# Map network drives (simulated)
Write-Host "Mapping network drives..." -ForegroundColor Cyan
# Test drive mapping logic

# Install printer (simulated)
Write-Host "Installing printers..." -ForegroundColor Cyan
# Test printer installation logic

# Configure user settings
Write-Host "Configuring user settings..." -ForegroundColor Cyan
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" -Name "Hidden" -Value 1

# Launch startup applications
Write-Host "Launching startup applications..." -ForegroundColor Cyan
# Test application launch logic

Write-Host "Login script completed!" -ForegroundColor Green
Stop-Transcript

Read-Host "Press Enter to close..."
```

**Benefits:**
- Test before production deployment
- Verify all steps execute correctly
- Identify timing issues
- Improve error handling

### Scenario 6: Validating Software Updates

**Problem:** You need to test software update before deploying to production.

**Solution with SandboxStart:**

1. Install current version via package list
2. Test update installer
3. Verify update applies correctly
4. Check for issues
5. Document update process

**Example update test:**
```powershell
# Install current version
Write-Host "Installing current version (v1.0)..." -ForegroundColor Cyan
winget install --id VendorApp.VendorApp --version "1.0" --silent

# Wait for installation
Start-Sleep -Seconds 30

# Apply update
Write-Host "Applying update (v1.1)..." -ForegroundColor Yellow
Start-Process "VendorApp-v1.1-Update.exe" -ArgumentList "/quiet" -Wait

# Verify version
$version = (Get-ItemProperty "HKLM:\SOFTWARE\VendorApp").Version
Write-Host "Current version: $version" -ForegroundColor Green

if ($version -eq "1.1") {
    Write-Host "Update successful!" -ForegroundColor Green
} else {
    Write-Host "Update failed!" -ForegroundColor Red
}
```

**Benefits:**
- Test update process safely
- Verify version compatibility
- Detect update issues early
- Plan rollback strategy

## For Package Maintainers

Package maintainers can test WinGet manifests, validate updates, and verify installations.

### Scenario 1: Testing WinGet Manifests

**Problem:** You created a WinGet manifest for your package and need to validate it before submitting to winget-pkgs repository.

**Solution with SandboxStart:**

1. Create manifest files (`.yaml`)
2. Place in folder
3. Run SandboxStart
4. Select folder with manifest
5. Std-Manifest.ps1 auto-loads
6. Click **OK** to test
7. Verify installation works

**Example workflow:**
```
1. Create MyApp.installer.yaml
2. Select folder in SandboxStart
3. Sandbox launches and validates manifest
4. Package installs successfully
5. Submit to winget-pkgs repository
```

**Benefits:**
- Validate manifest syntax
- Test installation in clean environment
- Verify installer URLs work
- Catch issues before submission

### Scenario 2: Validating Package Updates

**Problem:** You need to test new version of your package before publishing.

**Solution with SandboxStart:**

1. Install current version via WinGet
2. Install new version over it
3. Verify update works correctly
4. Test for upgrade issues

**Test script:**
```powershell
# Install current version
Write-Host "Installing current version..." -ForegroundColor Cyan
winget install --id Publisher.MyApp --version "1.0.0" --silent

Start-Sleep -Seconds 20

# Install new version (upgrade)
Write-Host "Upgrading to new version..." -ForegroundColor Yellow
winget install --id Publisher.MyApp --version "2.0.0" --silent --force

# Verify upgrade
$version = (Get-ItemProperty "HKLM:\SOFTWARE\MyApp").Version
Write-Host "Installed version: $version" -ForegroundColor Green

# Test application launches
Start-Process "MyApp.exe"
Read-Host "Test the application, then press Enter..."
```

**Benefits:**
- Test upgrade path
- Verify version detection
- Detect upgrade issues
- Ensure smooth user experience

### Scenario 3: Testing Different Installation Scenarios

**Problem:** Your package supports multiple installation types (user vs system, custom paths, etc.).

**Solution with SandboxStart:**

1. Create different test scripts for each scenario
2. Test each one in sandbox
3. Verify all scenarios work

**Scenario 1: System-wide installation**
```powershell
winget install --id Publisher.MyApp --scope machine --silent
```

**Scenario 2: User installation**
```powershell
winget install --id Publisher.MyApp --scope user --silent
```

**Scenario 3: Custom installation path**
```powershell
winget install --id Publisher.MyApp --location "C:\CustomPath" --silent
```

**Benefits:**
- Validate all installation options
- Ensure manifest supports all scenarios
- Test installer flexibility
- Improve documentation

### Scenario 4: Verifying Clean Uninstallation

**Problem:** You need to ensure your package uninstalls cleanly without leaving residual files.

**Solution with SandboxStart:**

1. Install package via WinGet
2. Document installed files and registry keys
3. Uninstall package
4. Verify all files and registry keys are removed

**Test script:**
```powershell
# Install package
Write-Host "Installing package..." -ForegroundColor Cyan
winget install --id Publisher.MyApp --silent

# Document installation
Write-Host "`nDocumenting installation..." -ForegroundColor Yellow
$installPath = "C:\Program Files\MyApp"
$beforeFiles = Get-ChildItem $installPath -Recurse | Select-Object FullName
$beforeFiles | Out-File "$env:USERPROFILE\Desktop\FilesBeforeUninstall.txt"

$regPath = "HKLM:\SOFTWARE\MyApp"
$beforeReg = Get-ItemProperty $regPath
$beforeReg | Out-File "$env:USERPROFILE\Desktop\RegistryBeforeUninstall.txt"

# Uninstall package
Write-Host "`nUninstalling package..." -ForegroundColor Magenta
winget uninstall --id Publisher.MyApp --silent

# Wait for uninstall
Start-Sleep -Seconds 10

# Check for residual files
Write-Host "`nChecking for residual files..." -ForegroundColor Yellow
if (Test-Path $installPath) {
    Write-Host "WARNING: Installation directory still exists!" -ForegroundColor Red
    Get-ChildItem $installPath -Recurse | Select-Object FullName
} else {
    Write-Host "Installation directory removed successfully" -ForegroundColor Green
}

# Check for residual registry keys
if (Test-Path $regPath) {
    Write-Host "WARNING: Registry keys still exist!" -ForegroundColor Red
    Get-ItemProperty $regPath
} else {
    Write-Host "Registry keys removed successfully" -ForegroundColor Green
}
```

**Benefits:**
- Ensure clean uninstallation
- Detect residual files
- Improve uninstaller
- Better user experience

### Scenario 5: Creating Custom Package Lists

**Problem:** You maintain multiple related packages and want to provide pre-configured lists for users.

**Solution with SandboxStart:**

1. Create package list with your packages
2. Test installation order
3. Verify all packages install correctly
4. Provide list to users

**Example (Python development stack):**

**PythonStack.txt:**
```
# Python Development Stack
# Created by: Package Maintainer
# Last updated: 2024-01-08

# Core
Python.Python.3.11

# Package managers
Python.pip
Python.virtualenv

# Development tools
Git.Git
Microsoft.VisualStudioCode

# Python extensions
ms-python.python
ms-python.vscode-pylance
```

**Test in SandboxStart:**
1. Select PythonStack.txt from dropdown
2. Click **OK**
3. Verify all packages install in correct order
4. Test for conflicts
5. Publish list for users

**Benefits:**
- Provide curated package collections
- Test dependency chains
- Ensure compatibility
- Improve user experience

### Scenario 6: Testing Package Dependencies

**Problem:** Your package has dependencies that must be installed first.

**Solution with SandboxStart:**

1. Test installation without dependencies (should fail gracefully)
2. Test installation with dependencies (should succeed)
3. Document dependency requirements
4. Update manifest

**Test 1: Without dependencies**
```powershell
# Test package without dependencies
Write-Host "Testing package without dependencies..." -ForegroundColor Yellow
winget install --id Publisher.MyApp --silent

# Expected: Should fail or warn about missing dependencies
```

**Test 2: With dependencies**
```powershell
# Install dependencies first
Write-Host "Installing dependencies..." -ForegroundColor Cyan
winget install --id Publisher.Dependency1 --silent
winget install --id Publisher.Dependency2 --silent

# Install main package
Write-Host "Installing main package..." -ForegroundColor Green
winget install --id Publisher.MyApp --silent

# Expected: Should succeed
```

**Update manifest to include dependencies:**
```yaml
Dependencies:
  WindowsFeatures:
    - NetFx3
  ExternalDependencies:
    - Publisher.Dependency1
    - Publisher.Dependency2
```

**Benefits:**
- Identify all dependencies
- Improve manifest accuracy
- Better installation experience
- Prevent installation failures

## For Security Professionals

Security professionals can analyze suspicious executables and conduct malware research safely.

### Scenario 1: Analyzing Suspicious Executables

**Problem:** You received a suspicious executable and need to analyze its behavior without risking your main system.

**Solution with SandboxStart:**

1. Copy executable to isolated folder
2. Map folder to sandbox (read-only)
3. Enable networking (if analyzing network behavior) or disable (for isolation)
4. Enable **Verbose** mode
5. Execute file in sandbox
6. Monitor behavior
7. Document findings
8. Close sandbox (all changes discarded)

**Analysis script:**
```powershell
# Suspicious file analysis
$logFile = "$env:USERPROFILE\Desktop\AnalysisLog.txt"
Start-Transcript -Path $logFile

Write-Host "=== Malware Analysis ===" -ForegroundColor Red

# Document file properties
$filePath = "$env:USERPROFILE\Desktop\$SandboxFolderName\suspicious.exe"
Write-Host "`nFile Properties:" -ForegroundColor Yellow
Get-Item $filePath | Select-Object Name, Length, CreationTime, LastWriteTime | Format-List

# Check digital signature
Write-Host "`nDigital Signature:" -ForegroundColor Yellow
Get-AuthenticodeSignature $filePath | Format-List

# Calculate hashes
Write-Host "`nFile Hashes:" -ForegroundColor Yellow
Get-FileHash $filePath -Algorithm SHA256 | Format-List
Get-FileHash $filePath -Algorithm MD5 | Format-List

# Document before state
Write-Host "`nSystem State (Before Execution):" -ForegroundColor Yellow
$processesBefore = Get-Process | Select-Object Name, Id
$servicesBefore = Get-Service | Where-Object {$_.Status -eq "Running"} | Select-Object Name

# Execute file
Write-Host "`nExecuting suspicious file..." -ForegroundColor Red
Start-Process $filePath

# Wait and observe
Start-Sleep -Seconds 30

# Document after state
Write-Host "`nSystem State (After Execution):" -ForegroundColor Yellow
$processesAfter = Get-Process | Select-Object Name, Id
$servicesAfter = Get-Service | Where-Object {$_.Status -eq "Running"} | Select-Object Name

# Compare
Write-Host "`nNew Processes:" -ForegroundColor Cyan
Compare-Object $processesBefore $processesAfter -Property Name, Id | Where-Object {$_.SideIndicator -eq "=>"} | Format-Table

Write-Host "`nNew Services:" -ForegroundColor Cyan
Compare-Object $servicesBefore $servicesAfter -Property Name | Where-Object {$_.SideIndicator -eq "=>"} | Format-Table

# Check network connections
Write-Host "`nNetwork Connections:" -ForegroundColor Cyan
Get-NetTCPConnection | Where-Object {$_.State -eq "Established"} | Format-Table

# Check registry changes (sample)
Write-Host "`nRegistry Run Keys:" -ForegroundColor Cyan
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -ErrorAction SilentlyContinue
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" -ErrorAction SilentlyContinue

Stop-Transcript

Read-Host "`nAnalysis complete. Review log file. Press Enter to close..."
```

**Benefits:**
- Safe malware analysis
- No risk to main system
- Document behavior thoroughly
- Reproducible analysis

### Scenario 2: Testing Potentially Unwanted Programs (PUPs)

**Problem:** You need to verify if software bundles adware or unwanted toolbars.

**Solution with SandboxStart:**

1. Map folder with installer
2. Run installer in sandbox
3. Observe installation process
4. Check for bundled software
5. Document findings
6. Close sandbox

**Detection script:**
```powershell
# PUP Detection
$logFile = "$env:USERPROFILE\Desktop\PUP-Report.txt"
Start-Transcript -Path $logFile

Write-Host "=== PUP Detection Report ===" -ForegroundColor Yellow

# Capture before state
$programsBefore = Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*" | Select-Object DisplayName, Publisher
$browserExtBefore = Get-ChildItem "HKCU:\Software\Google\Chrome\Extensions" -ErrorAction SilentlyContinue

# Run installer
Write-Host "`nRunning installer..." -ForegroundColor Cyan
$installer = "$env:USERPROFILE\Desktop\$SandboxFolderName\Setup.exe"
Start-Process $installer -Wait

# Capture after state
$programsAfter = Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*" | Select-Object DisplayName, Publisher
$browserExtAfter = Get-ChildItem "HKCU:\Software\Google\Chrome\Extensions" -ErrorAction SilentlyContinue

# Detect bundled software
Write-Host "`nInstalled Programs:" -ForegroundColor Yellow
Compare-Object $programsBefore $programsAfter -Property DisplayName, Publisher | Where-Object {$_.SideIndicator -eq "=>"} | Format-Table

# Detect browser extensions
Write-Host "`nBrowser Extensions:" -ForegroundColor Yellow
Compare-Object $browserExtBefore $browserExtAfter | Where-Object {$_.SideIndicator -eq "=>"} | Format-Table

# Check for toolbars
Write-Host "`nBrowser Helper Objects:" -ForegroundColor Yellow
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Browser Helper Objects\*" -ErrorAction SilentlyContinue | Format-Table

# Check scheduled tasks
Write-Host "`nScheduled Tasks:" -ForegroundColor Yellow
Get-ScheduledTask | Where-Object {$_.State -eq "Ready"} | Select-Object TaskName, TaskPath | Format-Table

Stop-Transcript

Read-Host "Detection complete. Review report. Press Enter to close..."
```

**Benefits:**
- Identify bundled software
- Detect adware and toolbars
- Document PUP behavior
- Protect users

### Scenario 3: Safe Security Research

**Problem:** You need to test proof-of-concept exploits or security tools without risking your main system.

**Solution with SandboxStart:**

1. Create package list with security tools
2. Load PoC script
3. Test in sandbox
4. Document results
5. Close sandbox

**Security tools package list (SecurityTools.txt):**
```
# Security Research Tools
Sysinternals.ProcessExplorer
Sysinternals.ProcessMonitor
Wireshark.Wireshark
Nmap.Nmap
```

**PoC test script:**
```powershell
# Security PoC Test
$logFile = "$env:USERPROFILE\Desktop\SecurityTest.txt"
Start-Transcript -Path $logFile

Write-Host "=== Security PoC Test ===" -ForegroundColor Magenta

# Wait for tools installation
Start-Sleep -Seconds 30

# Test PoC
Write-Host "`nExecuting PoC..." -ForegroundColor Yellow
& "$env:USERPROFILE\Desktop\$SandboxFolderName\PoC.ps1"

# Monitor with Sysinternals
Write-Host "`nLaunching Process Monitor..." -ForegroundColor Cyan
Start-Process "C:\Program Files\SysinternalsSuite\procmon.exe"

Write-Host "`nLaunching Process Explorer..." -ForegroundColor Cyan
Start-Process "C:\Program Files\SysinternalsSuite\procexp.exe"

Stop-Transcript

Read-Host "Test complete. Review results. Press Enter to close..."
```

**Benefits:**
- Safe PoC testing
- Isolated research environment
- No risk to main system
- Professional security research

### Scenario 4: Investigating Network Behavior

**Problem:** You need to analyze network traffic generated by suspicious application.

**Solution with SandboxStart:**

1. Enable networking
2. Install Wireshark via package list
3. Start packet capture
4. Execute suspicious application
5. Analyze captured traffic
6. Document findings

**Network analysis script:**
```powershell
# Network Behavior Analysis
Write-Host "=== Network Analysis ===" -ForegroundColor Cyan

# Wait for Wireshark installation
Start-Sleep -Seconds 30

# Start Wireshark capture (manual)
Write-Host "Starting Wireshark..." -ForegroundColor Yellow
Start-Process "C:\Program Files\Wireshark\Wireshark.exe"

Write-Host "`nStart packet capture in Wireshark, then press Enter..." -ForegroundColor Yellow
Read-Host

# Execute suspicious application
Write-Host "Executing application..." -ForegroundColor Red
$appPath = "$env:USERPROFILE\Desktop\$SandboxFolderName\suspicious.exe"
Start-Process $appPath

# Monitor network connections
Write-Host "`nMonitoring network connections..." -ForegroundColor Cyan
Start-Sleep -Seconds 10

Get-NetTCPConnection | Where-Object {$_.State -eq "Established"} | Format-Table LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess

# DNS cache
Write-Host "`nDNS Cache:" -ForegroundColor Yellow
Get-DnsClientCache | Format-Table Entry, Data

Read-Host "`nStop Wireshark capture and save. Press Enter to close..."
```

**Benefits:**
- Analyze network behavior
- Detect C&C communication
- Identify malicious domains
- Document network indicators

### Scenario 5: Using SandboxStart as FLARE-VM Alternative

**Problem:** You need lightweight malware analysis environment without full FLARE-VM setup.

**Solution with SandboxStart:**

FLARE-VM is a comprehensive malware analysis environment, but it's heavy and requires dedicated VM. SandboxStart can serve as a lightweight alternative for quick analysis.

**Comparison:**

| Feature | FLARE-VM | SandboxStart |
|---------|----------|--------------|
| **Setup time** | Hours (initial setup) | Seconds (sandbox startup) |
| **Disk space** | 60+ GB | Minimal (temporary) |
| **Persistence** | Yes (VM state saved) | No (disposable) |
| **Tools included** | 100+ tools pre-installed | Install on demand via WinGet |
| **Startup time** | Minutes | ~30-45 seconds |
| **Use case** | Comprehensive malware analysis | Quick analysis, initial triage |

**When to use SandboxStart instead of FLARE-VM:**
- Quick initial triage
- Simple behavioral analysis
- Testing unknown files before deep analysis
- Fast disposable environment
- Don't need persistence

**When to use FLARE-VM:**
- Deep malware analysis
- Reverse engineering
- Need specialized tools (IDA, x64dbg, etc.)
- Long analysis sessions
- Need to save state/snapshots

**SandboxStart quick analysis package list (QuickAnalysis.txt):**
```
# Quick Malware Analysis Tools
Sysinternals.ProcessExplorer
Sysinternals.ProcessMonitor
Wireshark.Wireshark
7zip.7zip
Notepad++.Notepad++
```

**Benefits:**
- Fast initial triage
- No VM overhead
- Disposable (safe for unknown malware)
- On-demand tool installation
- Good for initial assessment before FLARE-VM analysis

### Scenario 6: Testing Antivirus Bypass Techniques

**Problem:** You're a security researcher testing AV bypass techniques ethically.

**Important:** Windows Sandbox does NOT include Windows Defender/Security, only SmartScreen.

**Solution with SandboxStart:**

1. Create test executable with obfuscation
2. Test in sandbox (no AV)
3. Document behavior
4. Responsibly disclose to AV vendors

**Note:** This is an ethical security research scenario only.

**Research script:**
```powershell
# AV Bypass Research (Ethical Only)
$logFile = "$env:USERPROFILE\Desktop\AVResearch.txt"
Start-Transcript -Path $logFile

Write-Host "=== AV Bypass Research ===" -ForegroundColor Magenta
Write-Host "NOTE: Windows Sandbox has no Defender - this is behavioral analysis only" -ForegroundColor Yellow

# Document Windows Security status
Write-Host "`nWindows Security Status:" -ForegroundColor Cyan
Get-MpComputerStatus -ErrorAction SilentlyContinue

# Test obfuscated payload
Write-Host "`nTesting obfuscated payload..." -ForegroundColor Yellow
$payload = "$env:USERPROFILE\Desktop\$SandboxFolderName\test-payload.exe"

# Execute and monitor
Start-Process $payload

# Behavioral monitoring
Start-Sleep -Seconds 10
Write-Host "`nProcess tree:" -ForegroundColor Cyan
Get-Process | Where-Object {$_.Name -like "*payload*" -or $_.Parent -like "*payload*"} | Format-Table

Write-Host "`nFile system activity:" -ForegroundColor Cyan
Get-ChildItem "$env:TEMP" -Recurse | Where-Object {$_.CreationTime -gt (Get-Date).AddMinutes(-5)} | Format-Table

Stop-Transcript

Read-Host "Research complete. Press Enter to close..."
```

**Benefits:**
- Safe PoC testing
- No AV interference (behavioral analysis only)
- Document techniques
- Ethical security research

**Important ethical guidelines:**
- Only test your own code or with explicit permission
- Never use for malicious purposes
- Responsibly disclose vulnerabilities
- Follow security research ethics

## Next Steps

- Review [User Guide](User-Guide) for step-by-step instructions
- Explore [Advanced Features](Advanced-Features) for customization
- Check [Troubleshooting](Troubleshooting) if you encounter issues
- See [Developer Guide](Developer-Guide) for technical details
