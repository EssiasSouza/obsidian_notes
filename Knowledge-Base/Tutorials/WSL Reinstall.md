# Complete Windows Subsystem for Linux (WSL) Removal and Reinstallation Guide

## 1. Introduction

This guide describes how to completely remove Windows Subsystem for Linux (WSL) from Windows and perform a clean installation.

The procedure is particularly useful when WSL becomes unstable, distributions fail to start, Docker Desktop cannot initialize its WSL backend, or commands return errors such as:

```text
The system cannot find the path specified.
```

The process includes:

- Removing Linux distributions and their virtual disks.
- Removing Docker Desktop's WSL data.
- Removing WSL application packages and legacy components.
- Removing the WSL Windows service.
- Disabling Windows optional features.
- Repairing Windows system components when necessary.
- Reinstalling WSL and Ubuntu.

**Important:** This procedure permanently deletes Linux distributions and their associated data. Back up any important files before proceeding.

Run PowerShell as Administrator unless otherwise specified.

---

## 2. Complete WSL Removal

### Step 1. Identify installed WSL distributions

Check the installed distributions:

```powershell
wsl --list --all --verbose
```

If WSL is already malfunctioning, this command may hang or fail. Do not repeatedly execute it if it does not respond.

### Step 2. Identify WSL distribution registry entries

WSL stores distribution registrations under the current user's registry:

```powershell
Get-ChildItem 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss' | ForEach-Object { Get-ItemProperty $_.PSPath | Select-Object DistributionName,Version,BasePath,State }
```

Identify all registered distributions, including:

- Ubuntu distributions.
- Docker Desktop distributions.
- Other Linux distributions.

### Step 3. Unregister Linux distributions

Whenever WSL is operational, unregister each distribution:

```powershell
wsl --unregister Ubuntu-24.04
```

Repeat for each installed distribution.

**Warning:** Unregistering a distribution permanently deletes its filesystem.

If WSL is not operational and unregistering fails, manual cleanup may be necessary.

First, identify the exact distribution registry entries. Only remove the corresponding GUID subkeys:

```powershell
Remove-Item -LiteralPath 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss\{DISTRIBUTION-GUID}' -Recurse -Force
```

Do not delete the entire Lxss registry key without understanding what is registered there.

### Step 4. Stop WSL-related processes and services

Identify running WSL processes:

```powershell
Get-Process | Where-Object { $_.ProcessName -match 'wsl|vmmem|vmcompute' } | Select-Object Id,ProcessName
```

Identify the WSL service:

```powershell
Get-Service WslService
```

If necessary, stop the service:

```powershell
Stop-Service WslService -Force
```

If the service remains stuck in `StopPending`, identify its PID:

```powershell
Get-CimInstance Win32_Service -Filter "Name='WslService'" | Select-Object Name,State,ProcessId,PathName
```

Only if the service process is confirmed to be stuck, terminate that specific process:

```powershell
Stop-Process -Id <PID> -Force
```

### Step 5. Remove WSL distribution data

Common locations include:

**Docker Desktop:**

```text
%LOCALAPPDATA%\Docker\wsl\main
```

**Ubuntu 24.04:**

```text
%LOCALAPPDATA%\Packages\CanonicalGroupLimited.Ubuntu24.04LTS_79rhkp1fndgsc
```

Remove the directories after confirming that the distributions are no longer needed:

```powershell
Remove-Item -LiteralPath "$env:LOCALAPPDATA\Docker\wsl\main" -Recurse -Force
```

```powershell
Remove-Item -LiteralPath "$env:LOCALAPPDATA\Packages\CanonicalGroupLimited.Ubuntu24.04LTS_79rhkp1fndgsc" -Recurse -Force
```

Other distributions may use different directories.

### Step 6. Remove the modern WSL application package

Identify installed WSL Appx packages:

```powershell
Get-AppxPackage -AllUsers *WindowsSubsystemForLinux* | Select-Object Name,PackageFullName,InstallLocation,PackageUserInformation
```

Remove the package using its actual package identity:

```powershell
Remove-AppxPackage -Package "<PACKAGE-FULL-NAME>" -AllUsers
```

In our case, the package was:

```text
MicrosoftCorporationII.WindowsSubsystemForLinux_3.0.5.0_x64__8wekyb3d8bbwe
```

After removal, verify that no WSL Appx package remains.

### Step 7. Remove the legacy WSL kernel update MSI

Older WSL installations may contain a separate MSI package called:

```text
Windows Subsystem for Linux Update
```

Identify the package if necessary:

```powershell
Get-CimInstance Win32_Product | Where-Object { $_.Name -Match 'Windows Subsystem for Linux|WSL' } | Select-Object Name,Version,IdentifyingNumber
```

**Note:** Querying `Win32_Product` can trigger Windows Installer consistency checks. Prefer a targeted uninstall registry lookup when possible.

If the package is identified, uninstall it using its actual product GUID:

```powershell
msiexec.exe /x "{PRODUCT-GUID}"
```

In our case, the product GUID was:

```text
{F8474A47-8B5D-4466-ACE3-78EAB3BF21A8}
```

### Step 8. Remove the WSL Windows service

Identify the service:

```powershell
Get-CimInstance Win32_Service -Filter "Name='WslService'"
```

After stopping it, remove its registration:

```powershell
sc.exe delete WslService
```

Verify that the service no longer exists:

```powershell
sc.exe query WslService
```

Expected result:

```text
The specified service does not exist as an installed service.
```

### Step 9. Remove residual WSL installation files

The modern WSL installation directory is commonly:

```text
C:\Program Files\WSL
```

After removing the package and service, try:

```powershell
Remove-Item -LiteralPath "C:\Program Files\WSL" -Recurse -Force
```

If access is denied, do not immediately force ownership changes or modify permissions.

Restart Windows and try again.

If the directory still cannot be removed, investigate the specific file and its owner, permissions, and possible open handles.

### Step 10. Disable Windows optional features

Disable the two Windows features required by WSL 2:

```powershell
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux -NoRestart; Disable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -NoRestart
```

Restart Windows.

At this point, the WSL environment has been removed.

---

## 3. Repair Windows Before Reinstallation

During our troubleshooting, WSL continued returning:

```text
The system cannot find the path specified.
```

Even after enabling the required Windows features.

We discovered that Windows had corrupted system files.

### Step 11. Run System File Checker (SFC)

Execute:

```powershell
sfc /scannow
```

Wait until the scan completes.

Possible successful repair message:

```text
Windows Resource Protection found corrupt files and successfully repaired them.
```

### Step 12. Repair the Windows component store using DISM

Execute:

```powershell
DISM /Online /Cleanup-Image /RestoreHealth
```

Wait until the operation completes.

Expected result:

```text
The restore operation completed successfully.
The operation completed successfully.
```

Restart Windows after completing both repair procedures.

**Important:** SFC and DISM are repair procedures, not mandatory WSL installation steps. Use them when Windows reports corruption or when troubleshooting indicates system component problems.

---

## 4. Clean WSL Reinstallation

### Step 13. Re-enable Windows optional features

Open PowerShell as Administrator and execute:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux,VirtualMachinePlatform -All -NoRestart
```

Restart Windows.

### Step 14. Check the hypervisor configuration

Verify the Windows hypervisor startup configuration:

```powershell
bcdedit /enum "{current}" | findstr /i hypervisorlaunchtype
```

Expected result:

```text
hypervisorlaunchtype    Auto
```

If the setting is missing or disabled, investigate the boot configuration before proceeding.

### Step 15. Attempt the native WSL installation

The initial installation attempts in our environment failed:

```powershell
wsl --install --no-distribution
```

And:

```powershell
wsl --install --inbox --no-distribution
```

Both returned:

```text
The system cannot find the path specified.
```

We also confirmed that `wsl.exe` existed under:

```text
C:\Windows\System32\wsl.exe
```

However, even the following command failed:

```powershell
wsl.exe --help
```

This indicated that the WSL installation was still incomplete or malfunctioning.

### Step 16. Reinstall WSL using Windows Package Manager (WinGet)

This was the procedure that successfully restored WSL in our environment.

Execute:

```powershell
winget install --id Microsoft.WSL -e
```

Expected output:

```text
Successfully installed
```

The installation in our case restored:

```text
Windows Subsystem for Linux Version 3.0.5
```

Restart Windows.

### Step 17. Verify the WSL installation

Execute:

```powershell
wsl.exe --version
```

Expected output should include the WSL version, kernel version, WSLg version, and Windows version.

Our successful installation returned:

```text
WSL version: 3.0.5.0
Kernel version: 6.18.58.1-1
WSLg version: 1.0.79
```

Then verify the WSL configuration:

```powershell
wsl.exe --status
```

Expected result:

```text
Default Version: 2
```

### Step 18. Install Ubuntu 24.04

Once WSL is responding correctly, install the Linux distribution:

```powershell
wsl.exe --install -d Ubuntu-24.04
```

Complete the initial Linux user and password configuration when prompted.

Verify the installed distribution:

```powershell
wsl.exe --list --verbose
```

Expected output:

```text
NAME            STATE           VERSION
Ubuntu-24.04    Running         2
```

The state may be `Stopped` if the distribution is not currently running. The important requirement is that its WSL version is `2`.

---

## 5. Final Validation Checklist

Use this checklist to confirm that the environment is working correctly.

- [ ] WSL package installed successfully.
- [ ] `wsl.exe --version` returns valid information.
- [ ] `wsl.exe --status` reports Default Version 2.
- [ ] Microsoft-Windows-Subsystem-Linux is enabled.
- [ ] VirtualMachinePlatform is enabled.
- [ ] Hypervisor startup is configured correctly.
- [ ] Ubuntu 24.04 is installed.
- [ ] Ubuntu starts successfully.
- [ ] Linux commands execute normally.
- [ ] WSL continues working after a Windows restart.

Useful Linux validation commands:

```bash
uname -a
```

```bash
cat /etc/os-release
```

```bash
df -h
```

---

## 6. Important Recommendations

### Do not reinstall Docker Desktop immediately

First, validate that Ubuntu works independently.

After confirming that WSL is stable, reinstall Docker Desktop and allow it to configure its own WSL integration.

### Avoid deleting WSL files manually without verification

The WSL installation includes Windows-managed components and files that may be protected by Windows servicing mechanisms.

Always identify the component before deleting it.

### Keep Linux distributions and Docker data backed up

Before any future cleanup, consider exporting distributions:

```powershell
wsl --export Ubuntu-24.04 Ubuntu-24.04-backup.tar
```

Remember that Docker Desktop may maintain its own WSL virtual disks and data.

---

## 7. Conclusion

In our environment, a simple WSL reinstall was insufficient because the native installation was malfunctioning.

The successful recovery required:

1. Removing existing distributions and their data.
2. Removing the modern WSL Appx package.
3. Removing the legacy WSL kernel update MSI.
4. Removing the WSL service and residual installation files.
5. Disabling and subsequently re-enabling Windows optional features.
6. Repairing Windows system files with SFC and DISM.
7. Reinstalling WSL through WinGet.
8. Restarting Windows and validating WSL 2.
9. Installing Ubuntu 24.04.

**The key recovery command in our case was:**

```powershell
winget install --id Microsoft.WSL -e
```

This restored the WSL installation after the native installation commands had repeatedly failed.

The main lesson is that when WSL itself cannot execute even `wsl.exe --help`, troubleshooting should focus on the Windows installation and WSL package components before attempting to reinstall Linux distributions or Docker Desktop.
---
Source: #source/internet_resources 
Project: #project/devops
Areas: #area/work
Subject: #subject/wsl 
Type: #type/tutorial
Related: [[Linux Roadmap]]
