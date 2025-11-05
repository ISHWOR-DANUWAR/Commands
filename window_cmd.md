# Windows CMD Commands for Programmers

A comprehensive guide to essential Windows Command Prompt commands for daily programming tasks.

## Table of Contents
- [Navigation & File Management](#navigation--file-management)
- [Programming Essentials](#programming-essentials)
- [Git Version Control](#git-version-control)
- [Database Operations](#database-operations)
- [System Information](#system-information)
- [Process Management](#process-management)
- [Network & Connectivity](#network--connectivity)
- [Productivity Tips](#productivity-tips)
- [Advanced Commands](#advanced-commands)

---

## Navigation & File Management

### Directory Navigation
```text
cd [path]              # Change directory
cd ..                  # Go up one directory
cd \                   # Go to root directory
cd /d D:\projects      # Change drive and directory
pushd [path]           # Push current directory to stack
popd                   # Pop directory from stack
```

### Viewing Files
```text
dir                    # List files and folders
dir /a                 # Show hidden files
dir /s                 # List files in subdirectories
tree                   # Display folder structure as tree
tree /f                # Include files in tree view
ls                     # List files (Git Bash alternative)
```

### File Operations
```text
mkdir foldername       # Create new folder
rmdir foldername       # Remove empty folder
rmdir /s /q foldername # Remove folder silently (no prompt)
del filename           # Delete file
del *.txt              # Delete all .txt files
copy source dest       # Copy files
xcopy /s /e src dest   # Copy directories recursively
move oldname newname   # Move or rename files
attrib +h filename     # Hide file
attrib -h filename     # Unhide file
fc file1 file2         # Compare files
```

### File Search & Content
```text
find "text" filename   # Search for text in file
findstr "pattern" *.*  # Search pattern in multiple files
dir /s /b *.py         # Find all Python files recursively
where /r C:\ filename  # Search for file recursively
```

---

## Programming Essentials

### Python
```text
python --version       # Check Python version
python script.py       # Run Python script
python -m pip install package           # Install package
pip list               # List installed packages
pip freeze > requirements.txt           # Export dependencies
pip install -r requirements.txt         # Install from requirements
pip uninstall package  # Remove package
python -m venv venv    # Create virtual environment
venv\Scripts\activate  # Activate virtual environment
deactivate             # Deactivate virtual environment
python -m py_compile script.py  # Compile Python to bytecode
python -m pydoc -b     # Start Python documentation server
```

### Node.js & npm
```text
node --version         # Check Node version
node app.js            # Run Node application
npm --version          # Check npm version
npm init               # Initialize new project
npm init -y            # Initialize with defaults
npm install            # Install dependencies
npm install package    # Install specific package
npm install -g package # Install globally
npm uninstall package  # Remove package
npm start              # Run start script
npm run dev            # Run development script
npm test               # Run tests
npm audit              # Check for vulnerabilities
npm audit fix          # Fix vulnerabilities
npx create-react-app myapp  # Create React app
npx degit user/repo    # Clone template repository
```

### Java
```text
java --version         # Check Java version
javac Program.java     # Compile Java file
java Program           # Run Java program
jar -cf archive.jar *.class  # Create JAR archive
javadoc -d docs *.java # Generate documentation
```

### C/C++
```text
gcc program.c -o program.exe             # Compile C program
g++ program.cpp -o program.exe           # Compile C++ program
gcc -Wall program.c -o program.exe       # Compile with warnings
gdb program.exe        # Debug with GDB
```

### .NET & PowerShell
```text
dotnet --version       # Check .NET version
dotnet new console -n MyApp  # Create new console app
dotnet run             # Run .NET application
dotnet build           # Build project
dotnet publish         # Publish application
dotnet test            # Run tests
powershell             # Start PowerShell
powershell -File script.ps1  # Run PowerShell script
```

### Ruby & PHP
```text
ruby --version         # Check Ruby version
ruby script.rb         # Run Ruby script
php --version          # Check PHP version
php script.php         # Run PHP script
php -S localhost:8000  # Start local PHP server
```

---

## Git Version Control

```text
git --version          # Check Git version
git init               # Initialize repository
git clone [url]        # Clone repository
git clone [url] [directory]  # Clone to specific folder
git status             # Check status
git add .              # Stage all changes
git add filename       # Stage specific file
git commit -m "message"        # Commit changes
git commit -am "message"       # Stage and commit tracked files
git push               # Push to remote
git push origin [branch]       # Push specific branch
git pull               # Pull from remote
git fetch              # Fetch updates without merging
git branch             # List branches
git branch [name]      # Create new branch
git branch -d [name]   # Delete branch
git checkout [branch]  # Switch branch
git checkout -b [branch]  # Create and switch branch
git merge [branch]     # Merge branch
git rebase [branch]    # Rebase current branch
git log                # View commit history
git log --oneline      # View shortened history
git diff               # Show unstaged changes
git diff --staged      # Show staged changes
git stash              # Temporarily save changes
git stash pop          # Restore stashed changes
git reset HEAD~1       # Undo last commit (keep changes)
git reset --hard HEAD~1  # Undo last commit (discard changes)
git tag [version]      # Create version tag
git remote -v          # Show remote repositories
git config user.name "Name"   # Set Git username
git config user.email "email" # Set Git email
```

---

## Database Operations

### SQLite
```text
sqlite3 database.db             # Open SQLite database
sqlite3 database.db < schema.sql  # Execute SQL file
.tables                         # List all tables
.schema table_name              # View table structure
.mode column                    # Display results as columns
.headers on                     # Show column headers
.quit                           # Exit SQLite
SELECT * FROM table_name;       # Query data
```

### MySQL
```text
mysql -u username -p            # Connect to MySQL
mysql -u user -p -h host database  # Connect to remote database
mysql> SHOW DATABASES;          # List databases
mysql> USE database_name;       # Select database
mysql> SHOW TABLES;             # List tables
mysql> DESCRIBE table_name;     # Show table structure
mysql> EXIT;                    # Exit MySQL
mysqldump -u user -p db > backup.sql  # Backup database
mysql -u user -p db < backup.sql     # Restore database
```

---

## System Information

```text
systeminfo             # Display system information
ver                    # Show Windows version
hostname               # Display computer name
whoami                 # Display current user
whoami /all            # Display detailed user info
wmic os get version    # Get OS version via WMI
wmic logicaldisk get name  # List all drives
wmic process list      # List running processes
set                    # Display all environment variables
echo %PATH%            # Display PATH variable
echo %USERNAME%        # Display current username
echo %USERPROFILE%     # Display user profile path
date /t                # Display current date
time /t                # Display current time
```

---

## Process Management

```text
tasklist               # List running processes
tasklist /v            # List processes with details
tasklist | findstr python  # Find specific process
taskkill /IM process.exe   # Kill process by name
taskkill /PID 1234         # Kill process by ID
taskkill /F /PID 1234      # Force kill process
taskkill /F /IM process.exe /T  # Kill process and children
Get-Process            # List processes (PowerShell)
Stop-Process -Name process  # Stop process (PowerShell)
Start-Process "program.exe" # Start process (PowerShell)
```

---

## Network & Connectivity

```text
ipconfig               # Show network configuration
ipconfig /all          # Detailed network info
ipconfig /flushdns     # Clear DNS cache
ping google.com        # Test connectivity
ping -n 4 google.com   # Ping with specific count
tracert google.com     # Trace route to host
nslookup google.com    # Lookup DNS records
netstat -an            # Show network connections
netstat -ano           # Show connections with PIDs
netstat -an | findstr :3000  # Find service on port 3000
arp -a                 # Show ARP table
ipconfig /renew        # Renew DHCP lease
ipconfig /release      # Release DHCP lease
netsh wlan show profiles  # List WiFi networks
netsh wlan show profile name="SSID" key=clear  # Show WiFi password
```

---

## Productivity Tips

### Keyboard Shortcuts
```text
F7 - View command history in popup
Tab - Autocomplete file/folder names
Ctrl + C - Cancel current command
Ctrl + V - Paste
Ctrl + A - Select all text
Ctrl + L - Clear screen (alternative to cls)
↑ / ↓ - Navigate command history
Ctrl + ← / → - Move cursor by word
```

### Command Chaining
```text
command1 && command2   # Run command2 if command1 succeeds
command1 || command2   # Run command2 if command1 fails
command1 & command2    # Run both commands in parallel
command1 | command2    # Pipe output of command1 to command2
(command1 & command2) && command3  # Complex chaining
```

### Useful Shortcuts
```text
cls                    # Clear screen
exit                   # Close CMD window
start .                # Open current folder in Explorer
start filename         # Open file with default program
explorer .             # Open Explorer in current directory
code .                 # Open VS Code in current folder
notepad filename       # Open file in Notepad
pause                  # Wait for user input
title My Window Title  # Set CMD window title
color 0a               # Change text color (green on black)
```

### Command History & Aliases
```text
doskey /history        # Display command history
doskey /macros         # Show all macros/aliases
doskey ls=dir /b       # Create alias for ls
doskey ..=cd ..        # Create alias for cd ..
F7                     # Interactive history browser
```

---

## Advanced Commands

### Environment Variables
```text
set                    # Display all environment variables
set VARNAME=value      # Set temporary variable
setx VARNAME value     # Set permanent variable
setx PATH "%PATH%;C:\MyFolder"  # Add to PATH permanently
echo %VARNAME%         # Display variable value
```

### File Content & Manipulation
```text
type filename          # Display file contents
more filename          # Display file page by page
type file1.txt file2.txt > combined.txt  # Concatenate files
findstr /n "text" file.txt  # Search with line numbers
```

### Redirects & Piping
```text
command > file.txt     # Redirect output to file (overwrite)
command >> file.txt    # Redirect output to file (append)
command 2> error.txt   # Redirect errors to file
command 2>&1 output.txt  # Redirect both output and errors
command > NUL          # Discard output
```

### Batch Files & Scripting
```text
@echo off               # Disable command echoing
setlocal enabledelayedexpansion  # Enable variables in loops
for /l %%i in (1,1,10) do echo %%i  # Loop counter
for %%f in (*.txt) do type %%f  # Loop through files
if exist filename (echo Found)   # Conditional check
pause                  # Wait for user input
timeout /t 5           # Wait 5 seconds
goto label             # Jump to label
:label                 # Define label
cls & echo Starting    # Clear and echo on one line
```

### Compression & Archives
```text
tar -czf archive.tar.gz folder/    # Create tar archive
tar -xzf archive.tar.gz            # Extract tar archive
compact /c filename    # Compress file
compact /u filename    # Uncompress file
```

### Permissions & Ownership
```text
icacls filename /grant Users:F     # Grant full permissions
icacls filename /remove Users      # Remove permissions
takeown /f filename    # Take ownership of file
```

---

## Common Workflows

### Starting a New Project
```text
mkdir myproject && cd myproject
git init
npm init -y
code .
```

### Quick Git Workflow
```text
git add . && git commit -m "Update" && git push
```

### Clean Build
```text
rmdir /s /q node_modules && npm install
```

### Python Project Setup
```text
mkdir myproject && cd myproject
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

### Check Running Servers
```text
netstat -ano | findstr :3000
netstat -ano | findstr :8080
netstat -ano | findstr :5000
```

### Backup Important Files
```text
xcopy /s /e /y C:\projects D:\backup\projects
tar -czf backup.tar.gz important_folder/
```

---

## Tips for Efficiency

1. **Use Tab Completion** - Start typing and press Tab to autocomplete
2. **Create Aliases** - Use `doskey` for shortcuts (`doskey ls=dir /b`)
3. **Save Common Commands** - Create batch files for frequent tasks
4. **Use Git Bash** - For Unix-like commands on Windows
5. **Consider PowerShell** - More powerful scripting capabilities
6. **Windows Terminal** - Modern alternative with tabbed interface
7. **Command History** - Press Up/Down arrows to navigate previous commands
8. **Combine Commands** - Use `&&` to run dependent commands

---

## Resources

- [Microsoft CMD Documentation](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [SS64 CMD Reference](https://ss64.com/nt/)
- [Windows PowerShell Documentation](https://docs.microsoft.com/en-us/powershell/)

---

**Note:** For modern Windows development, consider using **PowerShell** or **Windows Terminal** for enhanced functionality and better scripting capabilities.

Happy coding! 🚀
