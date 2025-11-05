# Windows Productivity Guide for Programmers

A comprehensive reference guide for Windows 11, Windows Server, and Command Prompt to boost productivity and efficiency in daily development tasks.

![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![CMD](https://img.shields.io/badge/CMD-4D4D4D?style=for-the-badge&logo=windows-terminal&logoColor=white)

## 📋 Table of Contents

### [Windows 11 Essentials](#windows-11-essentials-1)
- [Keyboard Shortcuts](#windows-11-shortcuts)
- [Productivity Features](#windows-11-productivity-features)
- [System Configuration](#windows-11-system-configuration)
- [Developer Tools](#windows-11-developer-tools)
- [Performance Optimization](#windows-11-performance-optimization)

### [Windows Server Administration](#windows-server-administration-1)
- [Server Management](#server-management)
- [Active Directory](#active-directory)
- [IIS Management](#iis-management)
- [Network Configuration](#server-network-configuration)
- [Security & Permissions](#security--permissions)

### [Command Prompt (CMD)](#command-prompt-reference-1)
- [Navigation & Files](#navigation--file-management)
- [Programming Tools](#programming-essentials)
- [Git Commands](#git-version-control)
- [Database Operations](#database-operations)
- [System & Network](#system--network)

### [PowerShell](#powershell-essentials-1)

---

## Windows 11 Essentials

### Windows 11 Shortcuts

#### **Essential Keyboard Shortcuts**
```text
Win + X                    # Quick Link menu (Power User menu)
Win + I                    # Open Settings
Win + E                    # Open File Explorer
Win + D                    # Show/Hide Desktop
Win + L                    # Lock computer
Win + V                    # Clipboard history
Win + Shift + S            # Screenshot tool (Snipping Tool)
Win + H                    # Voice typing
Win + .                    # Emoji panel
Win + ;                    # Emoji panel (alternative)
Win + A                    # Quick Settings
Win + N                    # Notification Center
Win + P                    # Project/Display options
Win + K                    # Connect (casting)
Win + G                    # Xbox Game Bar (screen recording)
Win + Tab                  # Task View
Win + Ctrl + D             # Create new virtual desktop
Win + Ctrl + Arrow         # Switch between virtual desktops
Win + Ctrl + F4            # Close current virtual desktop
```

#### **Window Management**
```text
Win + Arrow Up             # Maximize window
Win + Arrow Down           # Minimize/Restore window
Win + Arrow Left/Right     # Snap window to left/right
Win + Shift + Arrow        # Move window to another monitor
Alt + Tab                  # Switch between apps
Alt + F4                   # Close active window
Ctrl + Shift + Esc         # Task Manager
Win + Number               # Open app from taskbar (1-9)
Win + T                    # Cycle through taskbar apps
```

#### **File Explorer Shortcuts**
```text
Ctrl + N                   # New window
Ctrl + W                   # Close window
Ctrl + Shift + N           # Create new folder
Ctrl + L                   # Focus address bar
Alt + Arrow Up             # Go to parent folder
Alt + Arrow Left/Right     # Navigate back/forward
F2                         # Rename selected item
F5                         # Refresh
Shift + Delete             # Permanent delete (skip Recycle Bin)
Ctrl + Shift + E           # Expand all folders in tree
Alt + Enter                # Properties of selected item
```

#### **Command Line Shortcuts**
```text
Win + X, then I            # Open PowerShell (Admin)
Win + X, then A            # Open Terminal (Admin)
Win + R                    # Run dialog
Ctrl + Shift + Enter       # Run as Administrator (in Run dialog)
```

---

### Windows 11 Productivity Features

#### **Windows Terminal Configuration**
```powershell
# Install Windows Terminal from Microsoft Store
# Settings location: %LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_*\LocalState\settings.json

# Set default profile
"defaultProfile": "{guid}"

# Custom color scheme
"schemes": [
  {
    "name": "Custom Dark",
    "background": "#1E1E1E",
    "foreground": "#D4D4D4"
  }
]
```

#### **PowerToys Installation**
```powershell
# Install via Windows Package Manager
winget install Microsoft.PowerToys

# Key Features:
# - FancyZones: Advanced window layouts
# - PowerRename: Bulk file renaming
# - Run: Quick launcher (Alt + Space)
# - Color Picker: Color picker tool (Win + Shift + C)
# - Image Resizer: Batch image resizing
# - Keyboard Manager: Remap keys
```

#### **WSL2 (Windows Subsystem for Linux)**
```powershell
# Enable WSL
wsl --install

# Install specific distribution
wsl --install -d Ubuntu-22.04

# List available distributions
wsl --list --online

# Set default WSL version
wsl --set-default-version 2

# Access WSL files from Windows
\\wsl$\Ubuntu-22.04\home\username

# Access Windows files from WSL
cd /mnt/c/Users/YourUsername
```

#### **Package Manager (winget)**
```powershell
# Search for packages
winget search "package-name"

# Install package
winget install "package-name"

# Common developer tools
winget install Git.Git
winget install Microsoft.VisualStudioCode
winget install Docker.DockerDesktop
winget install Postman.Postman
winget install Microsoft.PowerToys
winget install JetBrains.IntelliJIDEA.Community

# Upgrade all packages
winget upgrade --all

# List installed packages
winget list
```

---

### Windows 11 System Configuration

#### **Settings via CMD/PowerShell**

```powershell
# System Information
systeminfo
Get-ComputerInfo

# Windows Version
winver

# Installed Updates
wmic qfe list

# Environment Variables
rundll32 sysdm.cpl,EditEnvironmentVariables

# Add to PATH (PowerShell)
$env:Path += ";C:\MyFolder"
[Environment]::SetEnvironmentVariable("Path", $env:Path, "User")

# Windows Features
optionalfeatures

# Enable/Disable Windows Features (PowerShell)
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
Disable-WindowsOptionalFeature -Online -FeatureName Internet-Explorer-Optional-amd64
```

#### **Performance Settings**
```powershell
# Disable Startup Programs
Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, Location

# Disable via Task Manager
taskmgr /0 /startup

# System Properties
sysdm.cpl

# Adjust Visual Effects
SystemPropertiesPerformance.exe

# Disk Cleanup
cleanmgr

# Defragment Drives
defrag C: /O

# Check Disk
chkdsk C: /f /r
```

---

### Windows 11 Developer Tools

#### **Hyper-V Management**
```powershell
# Enable Hyper-V
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All

# List VMs
Get-VM

# Start/Stop VM
Start-VM -Name "VMName"
Stop-VM -Name "VMName"

# Create VM
New-VM -Name "TestVM" -MemoryStartupBytes 2GB -NewVHDPath "C:\VMs\TestVM.vhdx" -NewVHDSizeBytes 40GB
```

#### **Docker Commands**
```cmd
# Docker installation check
docker --version

# Run container
docker run -d -p 80:80 nginx

# List containers
docker ps -a

# Build image
docker build -t myapp .

# Docker Compose
docker-compose up -d
docker-compose down
```

#### **IIS Express (Development)**
```cmd
# Start IIS Express
"C:\Program Files\IIS Express\iisexpress.exe" /path:C:\MyApp /port:8080

# Configuration file
%USERPROFILE%\Documents\IISExpress\config\applicationhost.config
```

---

### Windows 11 Performance Optimization

#### **Startup Optimization**
```powershell
# Check startup impact
Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, Location, User

# Disable services
services.msc

# Common services to disable (if not needed):
# - Windows Search (if you don't use search)
# - Print Spooler (if no printer)
# - Bluetooth Support Service (if no Bluetooth)
# - Windows Update (set to manual)
```

#### **Memory & Storage Management**
```powershell
# Check Memory Usage
Get-Process | Sort-Object -Property WS -Descending | Select-Object -First 10

# Clear Temp Files
Remove-Item -Path "$env:TEMP\*" -Recurse -Force -ErrorAction SilentlyContinue

# Storage Sense
cleanmgr /sageset:1
cleanmgr /sagerun:1

# Disk Space Analysis
Get-ChildItem -Path C:\ -Recurse -ErrorAction SilentlyContinue | 
  Measure-Object -Property Length -Sum | 
  Select-Object @{Name="Size(GB)";Expression={[math]::Round($_.Sum/1GB,2)}}
```

#### **Network Optimization**
```powershell
# Flush DNS
ipconfig /flushdns

# Reset Network
netsh winsock reset
netsh int ip reset

# Disable IPv6 (if causing issues)
Disable-NetAdapterBinding -Name "*" -ComponentID ms_tcpip6

# Network Adapter Settings
Get-NetAdapter
Set-NetAdapterAdvancedProperty -Name "Ethernet" -DisplayName "Speed & Duplex" -DisplayValue "1.0 Gbps Full Duplex"
```

---

## Windows Server Administration

### Server Management

#### **Server Core Commands**
```powershell
# Configure Server
sconfig

# Computer Name
Rename-Computer -NewName "SERVER01" -Restart

# Join Domain
Add-Computer -DomainName "domain.local" -Credential (Get-Credential) -Restart

# Windows Update
Install-WindowsFeature -Name UpdateServices-UI

# Check Windows Version
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsHardwareAbstractionLayer

# Server Manager
servermanager.msc
```

#### **Role & Feature Management**
```powershell
# List all features
Get-WindowsFeature

# Install Role/Feature
Install-WindowsFeature -Name Web-Server -IncludeManagementTools
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-WindowsFeature -Name DHCP -IncludeManagementTools
Install-WindowsFeature -Name DNS -IncludeManagementTools

# Remove Role/Feature
Uninstall-WindowsFeature -Name Web-Server

# Install multiple features
Install-WindowsFeature Web-Server, Web-Asp-Net45, Web-Mgmt-Tools
```

#### **Remote Server Management**
```powershell
# Enable Remote Management
Enable-PSRemoting -Force

# Connect to remote server
Enter-PSSession -ComputerName SERVER01 -Credential (Get-Credential)

# Execute command on remote server
Invoke-Command -ComputerName SERVER01 -ScriptBlock {Get-Service}

# Remote Desktop
mstsc /v:SERVER01
mstsc /admin /v:SERVER01  # Console session
```

---

### Active Directory

#### **Domain Controller Setup**
```powershell
# Install AD DS Role
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Promote to Domain Controller
Install-ADDSForest `
  -DomainName "contoso.local" `
  -DomainNetbiosName "CONTOSO" `
  -ForestMode "WinThreshold" `
  -DomainMode "WinThreshold" `
  -InstallDns:$true `
  -Force:$true

# Join existing domain as DC
Install-ADDSDomainController `
  -DomainName "contoso.local" `
  -InstallDns:$true `
  -Credential (Get-Credential) `
  -Force:$true
```

#### **User Management**
```powershell
# Create User
New-ADUser -Name "John Doe" `
  -GivenName "John" `
  -Surname "Doe" `
  -SamAccountName "jdoe" `
  -UserPrincipalName "jdoe@contoso.local" `
  -AccountPassword (ConvertTo-SecureString "P@ssw0rd123" -AsPlainText -Force) `
  -Enabled $true `
  -Path "OU=Users,DC=contoso,DC=local"

# Modify User
Set-ADUser -Identity jdoe -Department "IT" -Title "Developer"

# Reset Password
Set-ADAccountPassword -Identity jdoe -Reset -NewPassword (ConvertTo-SecureString "NewP@ssw0rd" -AsPlainText -Force)

# Disable User
Disable-ADAccount -Identity jdoe

# Delete User
Remove-ADUser -Identity jdoe -Confirm:$false

# List Users
Get-ADUser -Filter * -Properties * | Select-Object Name, SamAccountName, EmailAddress
```

#### **Group Management**
```powershell
# Create Group
New-ADGroup -Name "Developers" `
  -GroupScope Global `
  -GroupCategory Security `
  -Path "OU=Groups,DC=contoso,DC=local"

# Add User to Group
Add-ADGroupMember -Identity "Developers" -Members jdoe

# Remove User from Group
Remove-ADGroupMember -Identity "Developers" -Members jdoe -Confirm:$false

# List Group Members
Get-ADGroupMember -Identity "Developers"

# List User's Groups
Get-ADPrincipalGroupMembership -Identity jdoe | Select-Object Name
```

#### **Organizational Units**
```powershell
# Create OU
New-ADOrganizationalUnit -Name "IT Department" -Path "DC=contoso,DC=local"

# Move Object to OU
Move-ADObject -Identity "CN=John Doe,CN=Users,DC=contoso,DC=local" `
  -TargetPath "OU=IT Department,DC=contoso,DC=local"

# Delete OU
Remove-ADOrganizationalUnit -Identity "OU=IT Department,DC=contoso,DC=local" -Confirm:$false
```

#### **Group Policy Management**
```powershell
# Open Group Policy Management
gpmc.msc

# Create GPO
New-GPO -Name "Security Policy" -Comment "Company security settings"

# Link GPO to OU
New-GPLink -Name "Security Policy" -Target "OU=IT Department,DC=contoso,DC=local"

# Update Group Policy
gpupdate /force

# View applied policies
gpresult /r
gpresult /h report.html

# Backup GPO
Backup-GPO -Name "Security Policy" -Path "C:\GPO_Backup"

# Restore GPO
Restore-GPO -Name "Security Policy" -Path "C:\GPO_Backup"
```

---

### IIS Management

#### **IIS Installation & Configuration**
```powershell
# Install IIS
Install-WindowsFeature -Name Web-Server -IncludeManagementTools

# Install additional features
Install-WindowsFeature Web-Asp-Net45, Web-Mgmt-Tools

# Import IIS Module
Import-Module WebAdministration

# Open IIS Manager
inetmgr
```

#### **Website Management**
```powershell
# Create Website
New-Website -Name "MyWebsite" `
  -Port 80 `
  -PhysicalPath "C:\inetpub\wwwroot\mysite" `
  -ApplicationPool "DefaultAppPool"

# Start/Stop Website
Start-Website -Name "MyWebsite"
Stop-Website -Name "MyWebsite"

# Remove Website
Remove-Website -Name "MyWebsite"

# List Websites
Get-Website

# Bind SSL Certificate
New-WebBinding -Name "MyWebsite" -Protocol "https" -Port 443
```

#### **Application Pool Management**
```powershell
# Create App Pool
New-WebAppPool -Name "MyAppPool"

# Configure App Pool
Set-ItemProperty IIS:\AppPools\MyAppPool -Name managedRuntimeVersion -Value "v4.0"
Set-ItemProperty IIS:\AppPools\MyAppPool -Name enable32BitAppOnWin64 -Value $true

# Start/Stop/Recycle App Pool
Start-WebAppPool -Name "MyAppPool"
Stop-WebAppPool -Name "MyAppPool"
Restart-WebAppPool -Name "MyAppPool"

# List App Pools
Get-ChildItem IIS:\AppPools
```

#### **IIS Logs**
```powershell
# Default log location
C:\inetpub\logs\LogFiles\W3SVC1\

# View logs with PowerShell
Get-Content "C:\inetpub\logs\LogFiles\W3SVC1\*.log" -Tail 50

# Parse IIS logs
Import-Csv -Path "C:\inetpub\logs\LogFiles\W3SVC1\u_ex*.log" -Delimiter " " | 
  Where-Object {$_.'sc-status' -eq '500'}
```

---

### Server Network Configuration

#### **Network Adapter Configuration**
```powershell
# View Network Adapters
Get-NetAdapter

# Set Static IP
New-NetIPAddress -InterfaceAlias "Ethernet" `
  -IPAddress 192.168.1.100 `
  -PrefixLength 24 `
  -DefaultGateway 192.168.1.1

# Set DNS Servers
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" `
  -ServerAddresses ("8.8.8.8", "8.8.4.4")

# Enable/Disable Adapter
Enable-NetAdapter -Name "Ethernet"
Disable-NetAdapter -Name "Ethernet"

# Rename Adapter
Rename-NetAdapter -Name "Ethernet" -NewName "LAN"
```

#### **Firewall Configuration**
```powershell
# Enable/Disable Firewall
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True

# Add Firewall Rule
New-NetFirewallRule -DisplayName "Allow HTTP" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 80 `
  -Action Allow

# Remove Firewall Rule
Remove-NetFirewallRule -DisplayName "Allow HTTP"

# List Firewall Rules
Get-NetFirewallRule | Where-Object {$_.Enabled -eq 'True'}

# Open Firewall GUI
wf.msc
```

#### **DNS Server Management**
```powershell
# Install DNS Role
Install-WindowsFeature -Name DNS -IncludeManagementTools

# Create Forward Lookup Zone
Add-DnsServerPrimaryZone -Name "contoso.local" -ZoneFile "contoso.local.dns"

# Create A Record
Add-DnsServerResourceRecordA -Name "www" -ZoneName "contoso.local" -IPv4Address "192.168.1.100"

# Create CNAME Record
Add-DnsServerResourceRecordCName -Name "blog" -HostNameAlias "www.contoso.local" -ZoneName "contoso.local"

# View DNS Records
Get-DnsServerResourceRecord -ZoneName "contoso.local"

# Flush DNS Cache
Clear-DnsServerCache
```

#### **DHCP Server Management**
```powershell
# Install DHCP Role
Install-WindowsFeature -Name DHCP -IncludeManagementTools

# Authorize DHCP Server in AD
Add-DhcpServerInDC -DnsName "server01.contoso.local" -IPAddress 192.168.1.10

# Create DHCP Scope
Add-DhcpServerv4Scope -Name "Main Scope" `
  -StartRange 192.168.1.100 `
  -EndRange 192.168.1.200 `
  -SubnetMask 255.255.255.0 `
  -State Active

# Set DHCP Options
Set-DhcpServerv4OptionValue -DnsServer 192.168.1.1 -Router 192.168.1.1

# View DHCP Leases
Get-DhcpServerv4Lease -ScopeId 192.168.1.0
```

---

### Security & Permissions

#### **NTFS Permissions**
```powershell
# View Permissions
Get-Acl "C:\Data" | Format-List

# Grant Full Control
$acl = Get-Acl "C:\Data"
$permission = "DOMAIN\User","FullControl","Allow"
$accessRule = New-Object System.Security.AccessControl.FileSystemAccessRule $permission
$acl.SetAccessRule($accessRule)
Set-Acl "C:\Data" $acl

# Remove Permissions
$acl = Get-Acl "C:\Data"
$acl.Access | Where-Object {$_.IdentityReference -eq "DOMAIN\User"} | ForEach-Object {$acl.RemoveAccessRule($_)}
Set-Acl "C:\Data" $acl

# Copy Permissions
Get-Acl "C:\Source" | Set-Acl "C:\Destination"
```

#### **Windows Defender Configuration**
```powershell
# Update Definitions
Update-MpSignature

# Run Quick Scan
Start-MpScan -ScanType QuickScan

# Run Full Scan
Start-MpScan -ScanType FullScan

# Check Threat Status
Get-MpThreatDetection

# Exclusions
Add-MpPreference -ExclusionPath "C:\MyApp"
Add-MpPreference -ExclusionExtension ".log"
```

#### **Event Viewer & Logging**
```powershell
# View Security Logs
Get-EventLog -LogName Security -Newest 100

# View System Logs
Get-EventLog -LogName System -Newest 100 | Where-Object {$_.EntryType -eq "Error"}

# View Application Logs
Get-EventLog -LogName Application -Newest 100

# Filter by Source
Get-EventLog -LogName System -Source "Disk" -Newest 50

# Export Logs
Get-EventLog -LogName System | Export-Csv C:\logs\system.csv

# Clear Event Log
Clear-EventLog -LogName Application
```

#### **Windows Updates Management**
```powershell
# Check for Updates
Install-Module PSWindowsUpdate
Get-WindowsUpdate

# Install Updates
Install-WindowsUpdate -AcceptAll -AutoReboot

# Hide Update
Hide-WindowsUpdate -KBArticleID "KB1234567"

# View Update History
Get-WUHistory

# WSUS Configuration (CMD)
wuauclt /detectnow
wuauclt /updatenow
```

---

## Command Prompt Reference

### Navigation & File Management

#### **Directory Commands**
```cmd
cd [path]                  # Change directory
cd ..                      # Go up one level
cd \                       # Go to root
cd /d D:\projects          # Change drive and directory
pushd [path]               # Save current directory and move
popd                       # Return to saved directory
dir                        # List files and folders
dir /a                     # Show hidden files
dir /s                     # Recursive listing
dir /b                     # Bare format (names only)
tree                       # Display folder structure
tree /f                    # Include files
```

#### **File Operations**
```cmd
mkdir foldername           # Create directory
md folder1\folder2         # Create nested directories
rmdir foldername           # Remove empty directory
rmdir /s /q foldername     # Remove with contents (quiet)
del filename               # Delete file
del /f /q *.tmp            # Force delete all .tmp files
copy source dest           # Copy files
xcopy /s /e src dest       # Copy directories recursively
move source dest           # Move/rename files
ren oldname newname        # Rename file
type filename              # Display file contents
more filename              # Display page by page
find "text" filename       # Search text in file
findstr "pattern" *.*      # Search pattern in files
fc file1 file2             # Compare files
attrib +h file             # Hide file
attrib -h file             # Unhide file
```

---

### Programming Essentials

#### **Python**
```cmd
python --version           # Version check
python script.py           # Run script
python -m pip install package          # Install package
pip list                   # List installed
pip freeze > requirements.txt          # Export dependencies
pip install -r requirements.txt        # Install from file
python -m venv venv        # Create virtual environment
venv\Scripts\activate      # Activate venv
deactivate                 # Deactivate venv
python -m py_compile script.py         # Compile to bytecode
python -m pydoc -b         # Documentation server
```

#### **Node.js & npm**
```cmd
node --version             # Version check
node app.js                # Run application
npm --version              # npm version
npm init                   # Initialize project
npm init -y                # Init with defaults
npm install                # Install dependencies
npm install package        # Install specific
npm install -g package     # Install globally
npm uninstall package      # Remove package
npm start                  # Run start script
npm run dev                # Run dev script
npm test                   # Run tests
npm audit                  # Security check
npm audit fix              # Fix vulnerabilities
npx create-react-app app   # Create React app
```

#### **Java Development**
```cmd
java --version             # Java version
javac Program.java         # Compile Java
java Program               # Run Java program
jar -cf app.jar *.class    # Create JAR
javadoc -d docs *.java     # Generate docs
```

#### **C/C++ Compilation**
```cmd
gcc program.c -o program.exe           # Compile C
g++ program.cpp -o program.exe         # Compile C++
gcc -Wall program.c -o program.exe     # With warnings
gdb program.exe            # Debug
```

#### **.NET Development**
```cmd
dotnet --version           # .NET version
dotnet new console -n App  # New console app
dotnet run                 # Run application
dotnet build               # Build project
dotnet publish             # Publish app
dotnet test                # Run tests
```

---

### Git Version Control

```cmd
git --version              # Git version
git config --global user.name "Name"   # Set username
git config --global user.email "email" # Set email
git init                   # Initialize repo
git clone [url]            # Clone repository
git status                 # Check status
git add .                  # Stage all changes
git add filename           # Stage specific file
git commit -m "message"    # Commit changes
git commit -am "message"   # Stage and commit
git push                   # Push to remote
git push origin branch     # Push specific branch
git pull                   # Pull from remote
git fetch                  # Fetch updates
git branch                 # List branches
git branch name            # Create branch
git branch -d name         # Delete branch
git checkout branch        # Switch branch
git checkout -b branch     # Create and switch
git merge branch           # Merge branch
git rebase branch          # Rebase
git log                    # View history
git log --oneline          # Compact history
git diff                   # Show changes
git diff --staged          # Show staged
git stash                  # Save changes
git stash pop              # Restore changes
git reset HEAD~1           # Undo last commit
git reset --hard HEAD~1    # Undo and discard
git tag v1.0.0             # Create tag
git remote -v              # Show remotes
git remote add origin url  # Add remote
```

---

### Database Operations

#### **SQLite**
```cmd
sqlite3 database.db        # Open database
sqlite3 db.db < schema.sql # Execute SQL file
.tables                    # List tables
.schema table_name         # View structure
.mode column               # Column display
.headers on                # Show headers
.quit                      # Exit
SELECT * FROM users;       # Query data
```

#### **MySQL**
```cmd
mysql -u root -p           # Connect to MySQL
mysql -u user -p -h host db            # Remote connection
mysql -e "SHOW DATABASES;"             # Execute query
mysqldump -u root -p db > backup.sql   # Backup
mysql -u root -p db < backup.sql       # Restore

# Inside MySQL:
SHOW DATABASES;            # List databases
USE database_name;         # Select database
SHOW TABLES;               # List tables
DESCRIBE table_name;       # Table structure
EXIT;                      # Exit MySQL
```

#### **PostgreSQL**
```cmd
psql -U postgres           # Connect
psql -U user -d db -h host # Remote connection
\l                         # List databases
\c database_name           # Connect to DB
\dt                        # List tables
\d table_name              # Table structure
\q                         # Quit

# Backup/Restore
pg_dump db > backup.sql
psql db < backup.sql
```

---

### System & Network

#### **System Information**
```cmd
systeminfo                 # System details
ver                        # Windows version
hostname                   # Computer name
whoami                     # Current user
whoami /all                # Detailed user info
wmic os get caption,version            # OS info
wmic cpu get name          # CPU info
wmic memorychip get capacity           # RAM info
wmic diskdrive get size,model          # Disk info
date /t                    # Current date
time /t                    # Current time
set                        # Environment variables
echo %PATH%                # Show PATH
echo %USERNAME%            # Show username
```

#### **Process Management**
```cmd
tasklist                   # List processes
tasklist /v                # Verbose listing
tasklist | findstr chrome  # Find specific process
taskkill /IM process.exe   # Kill by name
taskkill /PID 1234         # Kill by PID
taskkill /F /PID 1234      # Force kill
taskkill /F /IM chrome.exe /T          # Kill with children
```

#### **Network Commands**
```cmd
ipconfig                   # Network config
ipconfig /all              # Detailed info
ipconfig /flushdns         # Clear DNS cache
ipconfig /release          # Release DHCP
ipconfig /renew            # Renew DHCP
ping google.com            # Test connectivity
ping -n 10 google.com      # Ping 10 times
ping -t google.com         # Continuous ping
tracert google.com         # Trace route
nslookup google.com        # DNS lookup
netstat -an                # Network connections
netstat -ano               # With PIDs
netstat -ano | findstr :80 # Find port 80
arp -a                     # ARP table
route print                # Routing table
netsh wlan show profiles   # WiFi profiles
netsh wlan show profile name="SSID" key=clear  # WiFi password
```

#### **Disk Management**
```cmd
chkdsk C: /f               # Check disk
chkdsk C: /f /r            # Check and repair
defrag C:                  # Defragment
diskpart                   # Disk partition tool
format D: /fs:NTFS         # Format drive
label D: MyDrive           # Set drive label
vol                        # Volume info
fsutil volume diskfree C:  # Free space
```

---

## PowerShell Essentials

### PowerShell Basics

```powershell
# Get PowerShell Version
$PSVersionTable.PSVersion

# Get Help
Get-Help Get-Process
Get-Help Get-Process -Examples
Get-Help Get-Process -Full
Update-Help

# List Commands
Get-Command
Get-Command -Name *service*
Get-Command -Verb Get

# Aliases
Get-Alias
Set-Alias ll Get-ChildItem

# Execution Policy
Get-ExecutionPolicy
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### File & Directory Operations

```powershell
# Navigation
Get-Location              # pwd
Set-Location C:\path      # cd
Push-Location C:\path     # pushd
Pop-Location              # popd

# List Items
Get-ChildItem             # ls, dir
Get-ChildItem -Recurse    # Recursive
Get-ChildItem -Hidden     # Hidden files
Get-ChildItem *.txt       # Filter by extension

# File Operations
New-Item -ItemType File -Name "file.txt"
New-Item -ItemType Directory -Name "folder"
Copy-Item source dest
Move-Item source dest
Remove-Item file.txt
Remove-Item folder -Recurse -Force
Rename-Item old.txt new.txt
Get-Content file.txt
Set-Content file.txt "content"
Add-Content file.txt "more content"
```

### Process Management

```powershell
# List Processes
Get-Process
Get-Process -Name chrome
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10

# Start/Stop Process
Start-Process notepad
Stop-Process -Name notepad
Stop-Process -Id 1234

# Process Details
Get-Process | Select-Object Name, CPU, Memory
```

### Network Operations

```powershell
# Network Configuration
Get-NetAdapter
Get-NetIPAddress
Get-NetIPConfiguration

# Test Connection
Test-Connection google.com
Test-Connection google.com -Count 4

# DNS Operations
Resolve-DnsName google.com
Clear-DnsClientCache

# Download Files
Invoke-WebRequest -Uri "url" -OutFile "file.zip"
```

### System Administration

```powershell
# Services
Get-Service
Start-Service -Name "ServiceName"
Stop-Service -Name "ServiceName"
Restart-Service -Name "ServiceName"
Set-Service -Name "ServiceName" -StartupType Automatic

# Event Logs
Get-EventLog -LogName System -Newest 50
Get-EventLog -LogName Application -EntryType Error
Get-WinEvent -LogName System -MaxEvents 100

# Windows Features
Get-WindowsOptionalFeature -Online
Enable-WindowsOptionalFeature -Online -FeatureName "Microsoft-Windows-Subsystem-Linux"

# Scheduled Tasks
Get-ScheduledTask
Register-ScheduledTask -TaskName "MyTask" -Action (New-ScheduledTaskAction -Execute "notepad.exe")
Start-ScheduledTask -TaskName "MyTask"
```

---

## Quick Reference Scripts

### Batch File Examples

#### **Daily Development Setup**
```batch
@echo off
title Development Environment Setup
echo Starting development environment...

cd /d C:\projects\myapp
code .

start chrome "http://localhost:3000"

echo Starting servers...
start "Backend" cmd /k "cd backend && npm run dev"
start "Frontend" cmd /k "cd frontend && npm start"

echo Environment ready!
pause
```

#### **Git Workflow Script**
```batch
@echo off
set /p message="Commit message: "

git pull
git add .
git commit -m "%message%"
git push

echo Changes pushed successfully!
pause
```

#### **Cleanup Script**
```batch
@echo off
echo Cleaning temporary files...

del /f /s /q %temp%\*
del /f /s /q C:\Windows\Temp\*

echo Clearing browser caches...
RunDll32.exe InetCpl.cpl,ClearMyTracksByProcess 255

echo Cleanup complete!
pause
```

---

## Tips & Best Practices

### Productivity Boosters

1. **Windows Terminal Profile**
   - Customize profiles for different environments
   - Set up keyboard shortcuts
   - Use split panes for multitasking

2. **Command Aliases**
   ```cmd
   doskey ls=dir /b
   doskey ..=cd ..
   doskey clear=cls
   doskey history=doskey /history
   ```

3. **Environment Variables**
   - Add frequently used paths to PATH
   - Create shortcuts with custom variables
   - Use `%USERPROFILE%` for user-specific paths

4. **Keyboard Efficiency**
   - Master Win + number for quick app launching
   - Use Win + V for clipboard history
   - Learn Ctrl shortcuts in CMD/PowerShell

5. **Automation**
   - Create batch files for repetitive tasks
   - Use Task Scheduler for automated scripts
   - Leverage PowerShell for complex automation

---

## Useful Resources

- [Microsoft Docs - Windows Server](https://docs.microsoft.com/en-us/windows-server/)
- [Microsoft Docs - PowerShell](https://docs.microsoft.com/en-us/powershell/)
- [SS64 Command Line Reference](https://ss64.com/)
- [Windows Terminal Documentation](https://docs.microsoft.com/en-us/windows/terminal/)
- [PowerToys Documentation](https://docs.microsoft.com/en-us/windows/powertoys/)

---

## Contributing

Feel free to fork this repository and add your own productivity tips, scripts, and configurations. Pull requests are welcome!

---

## License

This reference guide is provided as-is for personal and educational use.

---

**Made with ❤️ for productive developers**

*Last updated: 2025*

---

### Quick Links
- [Back to Top](#windows-productivity-guide-for-programmers)
- [Windows 11](#windows-11-essentials-1)
- [Windows Server](#windows-server-administration-1)
- [Command Prompt](#command-prompt-reference-1)
- [PowerShell](#powershell-essentials-1)
