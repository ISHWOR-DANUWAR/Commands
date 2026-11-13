# 🍎 macOS Productivity Guide — Daily Life, Student & Professional
 
A complete reference for macOS shortcuts, built-in features and Terminal commands, from **simple to advanced**. Every entry says **what it does**, **how to use it**, and **why you need it**.
> **Importance legend**
> 🟢 **Essential**: learn on day one, you will use it constantly
> 🟡 **Useful**: saves real time once you know it
> 🔵 **Advanced**: power-user, developer or admin territory
 
> **Key symbols:** `⌘` Command · `⌥` Option (Alt) · `⌃` Control · `⇧` Shift · `🌐/Fn` Globe key · `⌫` Delete · `⏎` Return
 
---

## 📋 Table of Contents
 
1. [Getting Started: Mac vs Windows Mindset](#1-getting-started-mac-vs-windows-mindset)
2. [Keyboard Shortcuts](#2-keyboard-shortcuts)
3. [Built-in Productivity Features](#3-built-in-productivity-features)
4. [Terminal Basics](#4-terminal-basics)
5. [Navigation & File Management](#5-navigation--file-management)
6. [macOS-Only Terminal Superpowers](#6-macos-only-terminal-superpowers)
7. [Homebrew: Package Manager](#7-homebrew-package-manager)
8. [System Information & Maintenance](#8-system-information--maintenance)
9. [Processes & Performance](#9-processes--performance)
10. [Network Commands](#10-network-commands)
11. [Disk, Backup & Archives](#11-disk-backup--archives)
12. [Hidden Settings with `defaults`](#12-hidden-settings-with-defaults)
13. [For Students](#13-for-students)
14. [For Professionals & Developers](#14-for-professionals--developers)
15. [Security & Privacy](#15-security--privacy)
16. [Automation & Scripts](#16-automation--scripts)
17. [Troubleshooting](#17-troubleshooting)
18. [Recommended Apps](#18-recommended-apps)
19. [Daily Habits Cheat Sheet](#19-daily-habits-cheat-sheet)
---

## 1. Getting Started: Mac vs Windows Mindset
 
| Windows | Mac equivalent | Why it matters |
|---|---|---|
| `Ctrl` | `⌘ Command` | Almost every shortcut uses ⌘ instead of Ctrl |
| `Alt` | `⌥ Option` | Unlocks hidden menu options and special characters |
| File Explorer | **Finder** | Your file manager |
| Task Manager | **Activity Monitor** (`⌘ Space` → "Activity") | See what's slowing your Mac |
| Control Panel / Settings | **System Settings** | All configuration |
| Start menu search | **Spotlight** (`⌘ Space`) | Launch anything instantly |
| CMD / PowerShell | **Terminal** (zsh shell) | Command line, Unix-based like Linux |
| winget | **Homebrew** (`brew`) | Install apps and tools from the command line |
| Ctrl + Alt + Del | `⌘ ⌥ Esc` | Force Quit frozen apps |
| Close window (X) | Red dot, or `⌘ W` | **Closing a window does NOT quit the app**; use `⌘ Q` |
| Recycle Bin | Trash | `⌘ ⌫` moves files to the Trash |
 
**Why this matters:** most beginner frustration on Mac comes from expecting Windows behaviour. Learn ⌘ = Ctrl and ⌘Q = quit, and you are 80% there.
 
---
 
## 2. Keyboard Shortcuts
 
### 2.1 Essential System Shortcuts 🟢
 
| Shortcut | What it does | Why / when to use it |
|---|---|---|
| `⌘ Space` | Spotlight search | Fastest way to open apps, files, do maths, convert units |
| `⌘ Tab` | Switch between apps | Multitasking without the mouse |
| `` ⌘ ` `` | Switch between windows of the **same** app | Two Chrome or Word windows open |
| `⌘ Q` | Quit app completely | Frees memory (closing a window doesn't) |
| `⌘ W` | Close current window/tab | Tidy up without quitting |
| `⌘ H` | Hide current app | Clear the screen instantly |
| `⌘ ⌥ H` | Hide all *other* apps | Focus on one thing |
| `⌘ M` | Minimise window | Park a window in the Dock |
| `⌘ ,` | Open the current app's Settings | Works in almost every app |
| `⌘ ⌥ Esc` | Force Quit menu | When an app freezes |
| `⌃ ⌘ Q` | Lock screen | **Always** do this when leaving your desk or library seat |
| `⌘ Z` / `⌘ ⇧ Z` | Undo / Redo | Everywhere |
| `⌘ C` / `⌘ V` / `⌘ X` | Copy / Paste / Cut | Text (for files see Finder section) |
| `⌘ ⌥ ⇧ V` | Paste **without formatting** | Pasting from web into notes/essays cleanly |
| `⌘ A` | Select all | |
| `⌘ F` | Find | Search inside any document or web page |
| `⌘ S` / `⌘ ⇧ S` | Save / Save As (Duplicate) | Save constantly |
| `⌘ P` | Print (also "Save as PDF") | Turn anything into a PDF |
| `⌘ N` / `⌘ T` | New window / New tab | |
| `⌘ ⇧ T` | Reopen last closed tab (browsers) | Undo an accidental tab close |
 
### 2.2 Screenshots & Recording 🟢
 
| Shortcut | What it does | Why |
|---|---|---|
| `⌘ ⇧ 3` | Screenshot whole screen | Quick capture |
| `⌘ ⇧ 4` | Select an area | Most-used: capture just what you need |
| `⌘ ⇧ 4`, then `Space` | Capture a single window (with shadow) | Clean app screenshots for reports |
| `⌘ ⇧ 5` | Screenshot & **screen recording** toolbar | Record tutorials, bugs, presentations |
| `⌃ ⌘ ⇧ 4` | Area screenshot **to clipboard** (no file) | Paste straight into chat/docs; no Desktop clutter |
| `⌘ ⇧ 6` | Capture Touch Bar (older MacBook Pros) | |
 
> 💡 In the `⌘ ⇧ 5` toolbar → **Options** you can change the save location (e.g. a `Screenshots` folder).
 
### 2.3 Window Management 🟡
 
| Shortcut | What it does | Why |
|---|---|---|
| `⌃ ↑` (or 3-finger swipe up) | **Mission Control**: see all windows & desktops | Find a lost window |
| `⌃ ↓` | App Exposé: all windows of current app | |
| `⌃ ←` / `⌃ →` | Switch desktops (Spaces) | One desktop for study, one for fun |
| `🌐 ⌃ ←` / `→` / `↑` / `↓` | Tile window left/right/top/bottom (macOS 15 Sequoia+) | Side-by-side work like Windows Snap |
| `🌐 F` or `⌃ ⌘ F` | Toggle full screen | Distraction-free mode |
| `⌥` + click green button | Zoom (fill) window without full screen | |
| Hold `⌥` while dragging window to edge | Tile instantly (Sequoia+) | |
| `🌐 D` / `F11` | Show desktop | |
 
### 2.4 Finder (File Manager) Shortcuts 🟢
 
| Shortcut | What it does | Why |
|---|---|---|
| `Space` | **Quick Look**: preview any file | Check PDFs, images, videos without opening apps |
| `⏎ Return` | Rename selected file | (Not "open" like Windows!) |
| `⌘ O` or `⌘ ↓` | Open file/folder | |
| `⌘ ↑` | Go to parent folder | |
| `⌘ [` / `⌘ ]` | Back / Forward | |
| `⌘ ⇧ N` | New folder | |
| `⌘ ⌫` | Move to Trash | |
| `⌘ ⌥ ⌫` | Delete immediately (skip Trash) | Careful: no undo |
| `⌘ C` then `⌘ ⌥ V` | **Move** a file (Mac's "cut & paste" for files) | ⌘X doesn't work on files |
| `⌘ D` | Duplicate file | |
| `⌘ I` | Get Info (size, dates, permissions) | |
| `⌘ ⇧ .` | Show/hide hidden files | See `.gitignore`, `.env`, `.zshrc` |
| `⌘ ⇧ G` | **Go to Folder** (type a path) | Jump to `~/Library`, `/usr/local` etc. |
| `⌘ ⇧ H` / `⌘ ⇧ D` / `⌘ ⌥ L` / `⌘ ⇧ A` | Home / Desktop / Downloads / Applications | Instant navigation |
| `⌘ ⇧ U` | Utilities folder | Terminal, Activity Monitor, Disk Utility live here |
| `⌘ 1` / `2` / `3` / `4` | Icon / List / Column / Gallery view | Column view is best for deep folders |
| `⌘ ⌥ P` | Show path bar | Always know where you are |
| `⌘ ⌥ C` (on a file) | Copy the file's full path | Paste paths into Terminal or code |
| `⌘ K` | Connect to server (SMB/FTP) | Uni/office network drives |
| `⌘ ⇧ ⌫` | Empty Trash | |
 
> 💡 **Drag a file into Terminal** and its full path is typed for you.
 
### 2.5 Text Editing (works in almost every app) 🟡
 
| Shortcut | What it does | Why |
|---|---|---|
| `⌥ ←` / `⌥ →` | Jump word by word | Edit essays/code much faster |
| `⌘ ←` / `⌘ →` | Start / end of line | |
| `⌘ ↑` / `⌘ ↓` | Start / end of document | |
| Add `⇧` to any of the above | Select while moving | Select a word/line instantly |
| `⌥ ⌫` | Delete previous word | |
| `⌘ ⌫` | Delete to start of line | |
| `🌐 ⌫` | Forward delete (like Windows "Del") | |
| `⌃ K` | Delete to end of line | |
| `⌃ A` / `⌃ E` | Start / end of line (Emacs-style, also in Terminal) | |
| `⌃ ⌘ D` (hover word) or force-click | **Dictionary lookup** | Instant definitions while reading |
| `🌐 E` or `⌃ ⌘ Space` | Emoji & symbols picker | |
| Press `🌐` twice / mic key | Dictation (voice typing) | Draft notes hands-free |
| Hold a letter key (e.g. `e`) | Accented characters (é, è, ê) | Languages, names |
| `⌥ ⇧ -` | Em dash (—) | Writing |
| `⌥ 2` / `⌥ 8` / `⌥ G` | ™ / • / © | Quick symbols |
 
### 2.6 Safari / Chrome Shortcuts 🟡
 
| Shortcut | What it does |
|---|---|
| `⌘ L` | Focus address bar |
| `⌘ 1`–`⌘ 9` | Jump to tab 1–9 (`⌘ 9` = last) |
| `⌘ ⌥ ←` / `→` | Previous/next tab |
| `⌘ ⇧ T` | Reopen closed tab |
| `⌘ +` / `⌘ -` / `⌘ 0` | Zoom in / out / reset |
| `⌘ ⇧ R` (Safari) | Reader mode, clean article view for reading |
| `⌘ ⌥ I` | Developer tools |
| `⌘ ⇧ N` (Chrome) / `⌘ ⇧ N` (Safari) | Private window |
 
### 2.7 Trackpad Gestures 🟢
 
| Gesture | Action |
|---|---|
| 2-finger click | Right-click |
| 2-finger swipe left/right | Back / forward in browser |
| 3-finger swipe up | Mission Control |
| 3/4-finger swipe left/right | Switch desktops |
| Pinch with thumb + 3 fingers | Launchpad / Apps |
| Spread thumb + 3 fingers | Show desktop |
| Force click (press harder) | Look up word, preview link, rename |
 
> Configure in **System Settings → Trackpad**. Turn on **Tap to click** and (under Accessibility → Pointer Control → Trackpad Options) **three-finger drag**: a huge time saver.
 
---
 
## 3. Built-in Productivity Features
 
| Feature | How to use | Why you need it | Level |
|---|---|---|---|
| **Spotlight** | `⌘ Space` → type app, file, `45*12`, `100 usd in gbp`, `5 km in miles` | Launcher + calculator + converter in one | 🟢 |
| **Quick Look** | Select a file → `Space` | Preview without opening apps | 🟢 |
| **Focus modes** | Control Centre → Focus | Block notifications while studying/working | 🟢 |
| **AirDrop** | Finder → AirDrop, or Share → AirDrop | Send files to iPhone/other Macs instantly | 🟢 |
| **Universal Clipboard** | Copy on iPhone → `⌘ V` on Mac (same Apple ID, Bluetooth & Wi-Fi on) | Move text/images between devices | 🟢 |
| **Handoff** | Start an email/page on iPhone, continue on Mac via Dock icon | Seamless switching | 🟡 |
| **Continuity Camera** | In Finder/Notes/Pages: right-click → *Import from iPhone* → Scan Documents | Scan handouts/receipts to PDF with your phone | 🟡 |
| **Live Text** | Select text inside any image/screenshot in Preview/Photos | Copy text from lecture slides, photos | 🟡 |
| **Quick Note** | `🌐 Q` or hot corner | Capture an idea from any app | 🟡 |
| **Hot Corners** | System Settings → Desktop & Dock → Hot Corners | Move mouse to a corner → lock screen / Quick Note / desktop | 🟡 |
| **Stage Manager** | Control Centre → Stage Manager | Group apps by task | 🟡 |
| **Text Replacements** | System Settings → Keyboard → Text Replacements (e.g. `@@` → your email) | Never type your email/address again | 🟡 |
| **Preview (PDF)** | Open PDF → markup toolbar; drag pages between PDFs in sidebar to merge | Sign, annotate, merge, split PDFs for free | 🟢 |
| **Sidecar** | Control Centre → Screen Mirroring → your iPad | iPad as second screen | 🔵 |
| **Universal Control** | System Settings → Displays → Advanced | One keyboard/mouse across Mac + iPad | 🔵 |
| **iPhone Mirroring** (macOS 15+) | Open *iPhone Mirroring* app | Use your phone from your Mac | 🟡 |
| **Shortcuts app** | Build automations (resize images, start study mode…) | No-code automation | 🔵 |
| **Passwords app** (macOS 15+) / Keychain | Open *Passwords* | Store & autofill passwords, 2FA codes | 🟢 |
| **Time Machine** | System Settings → General → Time Machine + external drive | **Automatic backups**, protects your thesis/work | 🟢 |
| **Screen Time** | System Settings → Screen Time | See and limit distracting apps | 🟡 |
| **Find My** | System Settings → Apple ID → Find My | Locate/lock/erase a lost Mac | 🟢 |
 
---
 
## 4. Terminal Basics
 
**Open Terminal:** `⌘ Space` → type `Terminal` → `⏎`
macOS uses **zsh** by default. Config file: `~/.zshrc`.
 
**Why learn Terminal?** It's faster for bulk tasks (rename 500 files, convert images), essential for coding, and unlocks settings with no button in the UI.
 
### 4.1 Terminal Shortcuts 🟢
 
| Shortcut | What it does |
|---|---|
| `Tab` | Auto-complete file/folder names (press twice to list options) |
| `↑` / `↓` | Previous / next command |
| `⌃ R` | **Search command history**, very powerful |
| `⌃ C` | Stop the running command |
| `⌃ A` / `⌃ E` | Start / end of line |
| `⌃ U` | Delete whole line before cursor |
| `⌃ W` | Delete previous word |
| `⌃ L` or `⌘ K` | Clear screen |
| `⌃ D` | Exit shell / end input |
| `⌘ T` | New tab |
| `⌥ + click` | Move cursor to click point |
| `!!` | Repeat last command (`sudo !!` = rerun with admin rights) |
 
### 4.2 Getting Help 🟢
 
```bash
man ls                  # Full manual page for a command (q to quit, / to search)
ls --help 2>&1 | head   # Some tools show quick help
tldr tar                # Simplified, example-based help (brew install tldr)
which python3           # Where is this command installed?
type ll                 # Is it an alias, function or program?
history                 # Your previous commands
history | grep git      # Find a previous git command
```
**Why:** You'll never memorise everything. Knowing how to look up help is the real skill.
 
### 4.3 Paths You Must Know 🟢
 
| Path | Meaning |
|---|---|
| `~` | Your home folder (`/Users/yourname`) |
| `.` / `..` | Current folder / parent folder |
| `/` | Root of the disk |
| `~/Desktop`, `~/Documents`, `~/Downloads` | Usual places |
| `/Applications` | Installed apps |
| `~/Library` | Your app settings, caches (hidden in Finder) |
| `/opt/homebrew` | Homebrew on Apple Silicon (M1–M5) Macs |
| `/usr/local` | Homebrew on Intel Macs |
| `/Volumes` | USB drives, external disks, mounted DMGs |
 
> ⚠️ Paths with spaces need quotes or escaping: `cd "My Files"` or `cd My\ Files`.
 
---
 
## 5. Navigation & File Management
 
### 5.1 Navigation 🟢
 
```bash
pwd                     # Print where you are
ls                      # List files
ls -la                  # Long list including hidden files (permissions, size, date)
ls -lh                  # Human-readable sizes (KB, MB, GB)
ls -lt                  # Sort by modified time (newest first)
cd Documents            # Go into a folder
cd ..                   # Up one level
cd ~  (or just cd)      # Go home
cd -                    # Go back to the previous folder (toggle)
pushd ~/projects        # Save current location and move
popd                    # Return to saved location
open .                  # Open current folder in Finder ← use this a lot!
```
 
### 5.2 Creating, Copying, Moving, Deleting 🟢
 
```bash
mkdir notes                     # Create folder
mkdir -p uni/year2/sem1         # Create nested folders in one go
touch todo.txt                  # Create empty file (or update timestamp)
cp file.txt backup.txt          # Copy file
cp -R folder/ folder_copy/      # Copy folder recursively
mv old.txt new.txt              # Rename
mv file.txt ~/Documents/        # Move
rm file.txt                     # Delete file (NO Trash, permanent!)
rm -i *.txt                     # Ask before each delete (safer)
rm -r folder                    # Delete folder and contents
rmdir emptyfolder               # Delete empty folder only
ln -s /long/path/to/dir shortcut   # Symbolic link (like a shortcut)
```
> ⚠️ **Why careful:** `rm` skips the Trash. `rm -rf` with a wrong path can wipe your work. Use `brew install trash` and then `trash file.txt` to send to Trash instead.
 
### 5.3 Viewing & Searching Files 🟢
 
```bash
cat notes.txt                   # Print whole file
less bigfile.log                # Scroll through big files (q to quit, / to search)
head -n 20 data.csv             # First 20 lines
tail -n 50 app.log              # Last 50 lines
tail -f app.log                 # Follow a log live (great for debugging)
wc -l data.csv                  # Count lines (e.g. rows in a dataset)
grep "error" app.log            # Find text in a file
grep -rni "todo" .              # Search recursively, case-insensitive, with line numbers
find . -name "*.pdf"            # Find files by name
find ~/Downloads -size +500M    # Find large files
find . -mtime -1                # Files modified in the last day
diff old.txt new.txt            # Compare two files
```
 
### 5.4 Permissions 🟡
 
```bash
chmod +x script.sh              # Make a script executable
chmod 600 ~/.ssh/id_ed25519     # Private key readable only by you (required by SSH)
chmod 755 folder                # Owner full, others read+execute
sudo chown $(whoami) file       # Take ownership of a file
ls -l                           # Read permissions: -rwxr-xr-x
```
**Why:** "Permission denied" is one of the most common errors; these fix it.
 
### 5.5 Text Processing (Data Superpowers) 🔵
 
```bash
sort names.txt                         # Sort lines
sort -u names.txt                      # Sort + remove duplicates
uniq -c                                # Count repeated lines (use after sort)
cut -d',' -f1,3 data.csv               # Extract columns 1 and 3 from a CSV
awk -F',' '{sum+=$3} END {print sum}' data.csv   # Sum column 3
sed 's/old/new/g' file.txt             # Find & replace (prints result)
sed -i '' 's/old/new/g' file.txt       # Replace in place (macOS needs '' after -i)
tr 'a-z' 'A-Z' < file.txt              # Uppercase everything
cat a.txt b.txt > combined.txt         # Merge files
echo "line" >> log.txt                 # Append to a file
command | tee output.txt               # Show output AND save it
```
**Why:** Quick data cleaning for assignments, reports and logs without opening Excel.
 
---
 
## 6. macOS-Only Terminal Superpowers
 
These don't exist on Windows or Linux and are what make the Mac Terminal special.
 
| Command | What it does | Why / example | Level |
|---|---|---|---|
| `open file.pdf` | Open with default app | Launch anything from Terminal | 🟢 |
| `open .` | Open current folder in Finder | Bridge between Terminal and GUI | 🟢 |
| `open -a "Visual Studio Code" .` | Open with a specific app | Open a project in your editor | 🟢 |
| `open https://google.com` | Open URL in default browser | Scripts that open dashboards | 🟢 |
| `pbcopy < file.txt` | Copy file contents to clipboard | Copy your SSH key: `pbcopy < ~/.ssh/id_ed25519.pub` | 🟢 |
| `pbpaste > file.txt` | Paste clipboard into a file | Save copied text instantly | 🟢 |
| `ls \| pbcopy` | Copy any command's output | Share output in chat/email | 🟡 |
| `say "Build finished"` | Text-to-speech | Audio alert when a long task ends | 🟡 |
| `say -f essay.txt -o essay.aiff` | Read a file into audio | Listen to your essay to proofread | 🟡 |
| `caffeinate` | Prevent sleep until `⌃ C` | Big downloads, presentations | 🟢 |
| `caffeinate -d -t 3600` | Keep display awake 1 hour | Reading, presenting | 🟢 |
| `caffeinate -i ./long_script.sh` | Stay awake while a command runs | Model training, backups | 🔵 |
| `mdfind "invoice"` | Spotlight search from Terminal | Search file *contents* instantly | 🟡 |
| `mdfind -name report.docx` | Spotlight by filename | Faster than `find` | 🟡 |
| `mdls file.jpg` | Show file metadata | Camera info, creation dates | 🔵 |
| `qlmanage -p file` | Quick Look from Terminal | Preview without leaving shell | 🔵 |
| `screencapture -i shot.png` | Interactive screenshot from shell | Scripted screenshots | 🔵 |
| `screencapture -T 5 shot.png` | Screenshot after 5-second delay | Capture menus | 🔵 |
| `sips -Z 1200 *.jpg` | Resize all JPGs so longest side = 1200px | Shrink photos for uploads/websites | 🟡 |
| `sips -s format jpeg photo.heic --out photo.jpg` | Convert HEIC → JPG | iPhone photos that portals reject | 🟢 |
| `textutil -convert docx notes.txt` | Convert txt/rtf/html → docx | Quick document conversion | 🟡 |
| `textutil -convert txt report.docx` | docx → plain text | Word count / grep inside Word files | 🟡 |
| `osascript -e 'display notification "Done!" with title "Task"'` | Show a notification | Alert when scripts finish | 🔵 |
| `shortcuts run "My Shortcut"` | Run a Shortcuts automation | Combine GUI automations with scripts | 🔵 |
| `shortcuts list` | List your Shortcuts | | 🔵 |
| `networkQuality` | Built-in speed test (Monterey+) | Check if Wi-Fi is the problem | 🟢 |
| `softwareupdate -l` | List macOS updates | | 🟡 |
| `afplay sound.mp3` | Play audio from Terminal | Alarms, alerts | 🔵 |
| `xattr -d com.apple.quarantine app.app` | Remove "downloaded from internet" flag | Only for apps you **trust** | 🔵 |
| `chflags hidden file` / `nohidden` | Hide/unhide a file in Finder | | 🔵 |
 
---
 
## 7. Homebrew: Package Manager
 
**Why:** Homebrew is the "App Store for developers". One command installs, updates and removes almost any tool or app. It's the Mac equivalent of `winget`.
 
### 7.1 Install 🟢
 
```bash
# Official installer (check https://brew.sh for the current command)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
 
# On Apple Silicon, add brew to your PATH (the installer prints this too)
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```
 
### 7.2 Everyday Use 🟢
 
```bash
brew search python              # Find packages
brew info node                  # Details about a package
brew install wget               # Install a command-line tool (formula)
brew install --cask firefox     # Install a GUI app (cask)
brew list                       # What's installed
brew update                     # Update Homebrew's package list
brew upgrade                    # Upgrade everything
brew outdated                   # See what needs upgrading
brew uninstall wget             # Remove
brew cleanup                    # Delete old versions (frees GBs)
brew doctor                     # Diagnose problems
brew services list              # Background services (databases etc.)
brew services start postgresql@16
```
 
### 7.3 Recommended Installs
 
```bash
# Command-line essentials 🟢
brew install git gh wget tree htop tldr jq
 
# Modern replacements 🔵 (faster, prettier)
brew install bat         # cat with syntax highlighting
brew install ripgrep     # rg, super-fast grep
brew install fd          # simpler, faster find
brew install fzf         # fuzzy finder (try ⌃R after setup)
brew install eza         # better ls
brew install zoxide      # smarter cd that remembers folders
 
# Media & documents 🟡
brew install ffmpeg      # convert any audio/video
brew install yt-dlp      # download videos you have the right to save
brew install pandoc      # convert Markdown ↔ Word ↔ PDF ↔ HTML
brew install imagemagick # advanced image editing from CLI
 
# Apps (casks)
brew install --cask visual-studio-code iterm2 rectangle raycast \
  google-chrome firefox vlc the-unarchiver obsidian notion zoom
```
 
### 7.4 Backup / Restore All Your Apps (Brewfile) 🔵
 
```bash
brew bundle dump --file=~/Brewfile     # Save list of everything installed
brew bundle --file=~/Brewfile          # Reinstall everything on a new Mac
```
**Why:** New Mac or reinstall? One command restores your whole toolkit.
 
---
 
## 8. System Information & Maintenance
 
### 8.1 System Info 🟢
 
```bash
sw_vers                                  # macOS version
uname -m                                 # arm64 = Apple Silicon, x86_64 = Intel
system_profiler SPHardwareDataType       # Model, chip, RAM, serial number
sysctl -n machdep.cpu.brand_string       # CPU name
sysctl hw.memsize                        # RAM in bytes
pmset -g batt                            # Battery % and charging state
system_profiler SPPowerDataType | grep -E "Cycle Count|Condition"   # Battery health
uptime                                   # How long since restart
whoami                                   # Current user
hostname                                 # Computer network name
scutil --get ComputerName                # Friendly computer name
date                                     # Date & time
cal                                      # Calendar of this month
cal 2026                                 # Whole year
```
**Why:** Needed for support tickets, selling your Mac, checking software compatibility (Apple Silicon vs Intel), and battery health.
 
### 8.2 Updates 🟢
 
```bash
softwareupdate -l                 # List available updates
sudo softwareupdate -ia           # Install all updates
sudo softwareupdate -ia -R        # Install and restart if needed
mas outdated                      # App Store updates (brew install mas)
mas upgrade
```
 
### 8.3 Maintenance 🟡
 
```bash
sudo purge                                      # Free inactive memory (rarely needed)
du -sh ~/Library/Caches                         # How big are caches?
rm -rf ~/Library/Caches/<AppName>               # Clear one app's cache (quit it first)
sudo periodic daily weekly monthly              # Run maintenance scripts manually
mdutil -s /                                     # Spotlight indexing status
sudo mdutil -E /                                # Rebuild Spotlight index (search broken)
```
> 💡 macOS manages memory well. Restarting once a week is usually the best "cleanup".
 
---
 
## 9. Processes & Performance
 
### 9.1 GUI: Activity Monitor 🟢
`⌘ Space` → "Activity Monitor". Tabs: **CPU**, **Memory** (watch *Memory Pressure* graph: green is fine), **Energy** (what drains battery), **Disk**, **Network**.
 
### 9.2 Terminal 🟡
 
```bash
top -o cpu                        # Live list sorted by CPU (q to quit)
top -o mem                        # Sorted by memory
htop                              # Nicer interactive version (brew install htop)
ps aux                            # All processes
ps aux | grep -i chrome           # Find a process
pgrep -l zoom                     # Process IDs by name
kill 1234                         # Ask process 1234 to quit
kill -9 1234                      # Force kill
killall "Google Chrome"           # Kill by app name
killall Finder                    # Restart Finder (fixes glitches)
killall Dock                      # Restart Dock
lsof -i :3000                     # What's using port 3000?
kill -9 $(lsof -ti :3000)         # Free port 3000 (classic dev fix)
```
**Why:** "Port already in use" and frozen apps are daily developer problems; these fix them in seconds.
 
---
 
## 10. Network Commands
 
```bash
networkQuality                       # 🟢 Speed test (upload/download/responsiveness)
ping -c 4 google.com                 # 🟢 Is the internet working? (-c = count)
ipconfig getifaddr en0               # 🟢 Your local IP (en0 is usually Wi-Fi)
curl ifconfig.me                     # 🟡 Your public IP
networksetup -listallhardwareports   # 🟡 Show interfaces (Wi-Fi, Ethernet…)
traceroute google.com                # 🟡 Where the connection slows/breaks
nslookup example.com                 # 🟡 DNS lookup
dig example.com                      # 🔵 Detailed DNS lookup
netstat -an | grep LISTEN            # 🔵 Open listening ports
lsof -i -P | grep LISTEN             # 🔵 Which app listens on which port
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder   # 🟡 Flush DNS cache
security find-generic-password -wa "WiFiName"   # 🟡 Show a saved Wi-Fi password (asks for auth)
curl -O https://example.com/file.zip           # 🟢 Download a file
curl -I https://example.com                    # 🔵 Show only HTTP headers
ssh user@server.com                            # 🟢 Remote login
scp file.txt user@server:/path/                # 🟡 Copy file to server
```
> 💡 GUI alternative: hold `⌥` and click the Wi-Fi icon in the menu bar for detailed info.
 
---
 
## 11. Disk, Backup & Archives
 
### 11.1 Disk Space 🟢
 
```bash
df -h                              # Free space on all disks
du -sh *                           # Size of each item in the current folder
du -sh ~/* | sort -h               # What's eating your home folder (smallest → largest)
du -sh ~/Library/* 2>/dev/null | sort -h | tail -10   # Biggest Library folders
```
GUI: **System Settings → General → Storage** shows recommendations (e.g. empty Trash automatically).
 
### 11.2 Disk Utility in Terminal 🔵
 
```bash
diskutil list                      # All disks & partitions
diskutil info /                    # Details of startup disk
diskutil eject /Volumes/USB        # Safely eject
diskutil verifyVolume /            # Check disk for errors
diskutil eraseDisk ExFAT MYUSB disk4   # ⚠️ Format a USB as ExFAT (Mac + Windows). Double-check disk number!
hdiutil attach file.dmg            # Mount a disk image
hdiutil create -srcfolder myfolder -format UDZO archive.dmg   # Make a compressed DMG
```
> ⚠️ `eraseDisk` destroys data. Always confirm the disk number with `diskutil list` first.
 
### 11.3 Compression 🟢
 
```bash
zip -r project.zip project/        # Zip a folder
zip -er secret.zip folder/         # 🟡 Password-protected zip
unzip project.zip                  # Unzip
unzip -l project.zip               # List contents without extracting
tar -czf backup.tar.gz folder/     # Create .tar.gz
tar -xzf backup.tar.gz             # Extract .tar.gz
ditto -c -k --keepParent folder folder.zip   # 🔵 Zip exactly like Finder's "Compress"
```
> 💡 `zip` from Terminal adds no `__MACOSX` junk if you use `ditto` or `zip -r -X`.
 
### 11.4 Backup 🟢
 
```bash
tmutil startbackup                 # Start a Time Machine backup now
tmutil listbackups                 # List backups
tmutil status                      # Backup progress
rsync -av --progress ~/Documents/ /Volumes/USB/Documents/     # 🟡 Copy only changed files
rsync -av --delete src/ dest/      # 🔵 Mirror exactly (deletes extras in dest; careful!)
shasum -a 256 file.iso             # 🟡 Verify a download's checksum
md5 file.zip                       # 🟡 MD5 checksum
```
**Why:** The **3-2-1 rule**: 3 copies, 2 different media, 1 offsite (e.g. iCloud/OneDrive). Losing a dissertation or client project is avoidable.
 
---
 
## 12. Hidden Settings with `defaults`
 
`defaults write` changes settings that have no button. Most need the related app restarted (`killall Finder` / `killall Dock`).
 
| Command | What it does | Why |
|---|---|---|
| `defaults write com.apple.finder AppleShowAllFiles -bool true; killall Finder` | Always show hidden files | Dev work with dotfiles |
| `defaults write com.apple.finder ShowPathbar -bool true; killall Finder` | Path bar in Finder | Always know where you are |
| `defaults write com.apple.finder ShowStatusBar -bool true; killall Finder` | Status bar (free space, items) | |
| `defaults write NSGlobalDomain AppleShowAllExtensions -bool true; killall Finder` | Show all file extensions | Avoid `report.pdf.exe` tricks, know file types |
| `defaults write com.apple.finder _FXSortFoldersFirst -bool true; killall Finder` | Folders on top (like Windows) | |
| `defaults write com.apple.dock autohide-delay -float 0; killall Dock` | Dock appears instantly | Snappier feel |
| `defaults write com.apple.dock autohide-time-modifier -float 0.3; killall Dock` | Faster Dock animation | |
| `defaults write com.apple.dock show-recents -bool false; killall Dock` | Hide recent apps in Dock | Cleaner Dock |
| `mkdir -p ~/Pictures/Screenshots && defaults write com.apple.screencapture location ~/Pictures/Screenshots` | Screenshots to their own folder | No more messy Desktop |
| `defaults write com.apple.screencapture type jpg` | Screenshots as JPG (smaller) | |
| `defaults write com.apple.screencapture disable-shadow -bool true` | No window shadow in screenshots | Cleaner docs |
| `defaults write NSGlobalDomain KeyRepeat -int 2` | Faster key repeat (log out to apply) | Coding/editing speed |
| `defaults write NSGlobalDomain InitialKeyRepeat -int 15` | Shorter delay before repeat | |
| `defaults write NSGlobalDomain ApplePressAndHoldEnabled -bool false` | Hold key = repeat instead of accent menu | Vim users |
| `defaults write com.apple.desktopservices DSDontWriteNetworkStores -bool true` | No `.DS_Store` on network drives | Cleaner shared folders |
| `defaults write com.apple.desktopservices DSDontWriteUSBStores -bool true` | No `.DS_Store` on USB drives | |
 
**Undo any of them:** `defaults delete <domain> <key>` (e.g. `defaults delete com.apple.dock autohide-delay; killall Dock`).
 
---
 
## 13. For Students
 
### 13.1 Study Setup 🟢
 
| Task | How | Why |
|---|---|---|
| Block distractions | Control Centre → **Focus → Do Not Disturb**, or create a "Study" Focus that only allows chosen apps | Deep work, fewer interruptions |
| Separate study & leisure | Create a 2nd desktop (Mission Control → `+`), switch with `⌃ ←/→` | Mental context switching |
| Track screen time | System Settings → Screen Time | Honest view of where time goes |
| Read articles clean | Safari Reader `⌘ ⇧ R` | Fewer ads, larger text |
| Look up words | Force-click or `⌃ ⌘ D` | Faster than Googling |
| Dictate notes | Press `🌐` twice | Capture thoughts quickly |
| Scan handouts | Right-click in Notes → Import from iPhone → Scan Documents | Digital, searchable notes |
| Copy text from slides/photos | Live Text: select text in an image | No retyping lecture slides |
| Sync everything | iCloud Drive "Desktop & Documents" | Access work on any device |
| Never lose work | Time Machine + cloud storage | Assignments are irreplaceable |
 
### 13.2 PDFs & Documents (free with Preview) 🟢
 
- **Merge PDFs:** open PDF → View → Thumbnails → drag another PDF into the sidebar → File → Export as PDF.
- **Sign forms:** Markup toolbar → Sign → create signature with trackpad or camera.
- **Highlight & annotate:** `⌘ ⌃ H` highlight, Tools → Annotate.
- **Reduce PDF size:** File → Export → Quartz Filter → *Reduce File Size*.
- **Anything to PDF:** `⌘ P` → PDF → Save as PDF.
- **Combine images to PDF:** select images in Finder → right-click → Quick Actions → **Create PDF**.
### 13.3 Useful Commands for Students
 
```bash
# Convert iPhone photos for upload portals 🟢
for f in *.HEIC; do sips -s format jpeg "$f" --out "${f%.*}.jpg"; done
 
# Shrink photos for email/upload 🟢
sips -Z 1600 *.jpg
 
# Word count of a text or markdown file 🟡
wc -w essay.md
 
# Word count of a Word document 🟡
textutil -convert txt -stdout essay.docx | wc -w
 
# Listen to your essay to proofread 🟡
textutil -convert txt -stdout essay.docx | say
 
# Convert Markdown notes to Word or PDF (brew install pandoc) 🔵
pandoc notes.md -o notes.docx
pandoc notes.md -o notes.pdf          # needs a LaTeX engine (brew install --cask basictex)
 
# Quick calculator 🟡
echo "scale=2; (78+85+91)/3" | bc     # average of grades
 
# Organise downloads by type 🟡
mkdir -p ~/Downloads/{PDFs,Images,Docs}
mv ~/Downloads/*.pdf ~/Downloads/PDFs/ 2>/dev/null
mv ~/Downloads/*.{jpg,png,jpeg} ~/Downloads/Images/ 2>/dev/null
mv ~/Downloads/*.{docx,pptx,xlsx} ~/Downloads/Docs/ 2>/dev/null
 
# Keep the Mac awake during an online exam/lecture recording 🟢
caffeinate -d
```
 
### 13.4 Programming for Students 🟢
 
```bash
xcode-select --install                 # Install compilers, git, make (do this first!)
 
# Python
python3 --version
python3 -m venv .venv                  # Create virtual environment (per project)
source .venv/bin/activate              # Activate it
pip install numpy pandas matplotlib jupyter
pip freeze > requirements.txt
deactivate
jupyter notebook                       # Launch notebooks in browser
 
# C / C++ (clang ships with Xcode tools)
clang hello.c -o hello && ./hello
clang++ -std=c++17 main.cpp -o main && ./main
 
# Java
brew install openjdk
javac Main.java && java Main
 
# Web
brew install node
node -v && npm -v
npx serve .                            # Quick local web server
python3 -m http.server 8000            # Even quicker static server
```
> 💡 On macOS use `python3` and `pip3` (or `pip` inside a venv). Installing packages globally with Homebrew's Python is blocked on purpose, so use a venv (or `pipx` for CLI tools).
 
---
 
## 14. For Professionals & Developers
 
### 14.1 First-Day Dev Setup 🟢
 
```bash
xcode-select --install
# install Homebrew (section 7), then:
brew install git gh node python pyenv nvm
brew install --cask visual-studio-code iterm2 docker-desktop postman rectangle
 
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false
```
> If `docker-desktop` isn't found, run `brew search docker` (cask names occasionally change).
 
### 14.2 SSH Keys (GitHub, servers) 🟢
 
```bash
ssh-keygen -t ed25519 -C "you@example.com"     # Create key (press Enter for defaults, set a passphrase)
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519 # Store passphrase in macOS Keychain
pbcopy < ~/.ssh/id_ed25519.pub                 # Copy public key → paste into GitHub/GitLab
ssh -T git@github.com                          # Test connection
```
Add to `~/.ssh/config` so it loads automatically:
```
Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
```
**Why:** No more typing passwords for every push; much more secure.
 
### 14.3 Git 🟢
 
```bash
git init                         # New repo
git clone <url>                  # Copy a repo
git status                       # What changed
git add . / git add file         # Stage
git commit -m "message"          # Save snapshot
git push / git pull              # Sync with remote
git switch -c feature            # New branch (modern) / git checkout -b feature
git switch main                  # Change branch
git merge feature                # Merge
git log --oneline --graph --all  # Visual history
git diff / git diff --staged     # See changes
git stash / git stash pop        # Park & restore work
git restore file                 # Discard changes in a file
git reset HEAD~1                 # Undo last commit (keep changes)
git reset --hard HEAD~1          # ⚠️ Undo and discard changes
git commit --amend               # Fix last commit message
git tag v1.0.0                   # Release tag
git remote -v                    # Show remotes
gh repo create                   # Create GitHub repo (GitHub CLI)
gh pr create                     # Open a pull request
```
Add a global ignore for Mac junk:
```bash
echo ".DS_Store" >> ~/.gitignore_global
git config --global core.excludesfile ~/.gitignore_global
```
 
### 14.4 Language Version Managers 🔵
 
```bash
# Node with nvm
nvm install --lts && nvm use --lts
nvm ls
 
# Python with pyenv
pyenv install 3.12
pyenv global 3.12
pyenv versions
```
**Why:** Different projects need different versions; managers prevent "works on my machine" problems.
 
### 14.5 Databases 🟡
 
```bash
# SQLite (pre-installed)
sqlite3 app.db
#   .tables  .schema users  .headers on  .mode column  .quit
 
# PostgreSQL
brew install postgresql@16
brew services start postgresql@16
psql postgres
#   \l list DBs  \c db  \dt tables  \d table  \q quit
pg_dump mydb > backup.sql
psql mydb < backup.sql
 
# MySQL
brew install mysql
brew services start mysql
mysql -u root -p
mysqldump -u root -p mydb > backup.sql
 
# Redis
brew install redis && brew services start redis
redis-cli ping            # → PONG
```
 
### 14.6 Docker 🟡
 
```bash
docker --version
docker run -d -p 8080:80 nginx       # Run a container
docker ps -a                         # List containers
docker images                        # List images
docker build -t myapp .              # Build image
docker logs -f <container>           # Follow logs
docker exec -it <container> sh       # Shell inside container
docker compose up -d                 # Start multi-container app
docker compose down
docker system prune                  # Free disk space (removes unused data)
```
 
### 14.7 Remote Work & Servers 🟡
 
```bash
ssh user@host                        # Connect
ssh -L 5432:localhost:5432 user@host # Tunnel a remote DB port to your Mac
scp -r folder user@host:~/           # Copy folder up
rsync -avz ./site/ user@host:/var/www/site/   # Deploy changed files only
```
 
### 14.8 Professional Everyday Tips
 
| Task | How | Why |
|---|---|---|
| Share screenshot with team instantly | `⌃ ⌘ ⇧ 4` then `⌘ V` in Slack/Teams | No files to clean up |
| Record a bug/demo | `⌘ ⇧ 5` → Record Selected Portion | Clearer than text explanations |
| Presenting | Focus → Do Not Disturb + `caffeinate -d` | No embarrassing pop-ups or sleep |
| Email signature/snippets | Text Replacements | Consistency, speed |
| Network drive | Finder `⌘ K` → `smb://server/share` | Office file shares |
| Secure notes/files | Notes → Lock Note; or encrypted DMG (Disk Utility) | Client confidentiality |
| Calendar quick add | Calendar → `⌘ N` → type "Meeting with Sam Friday 3pm" | Natural-language events |
 
---
 
## 15. Security & Privacy
 
```bash
fdesetup status                  # 🟢 Is FileVault disk encryption on? (should be!)
spctl --status                   # 🟡 Gatekeeper status (should be "assessments enabled")
csrutil status                   # 🔵 System Integrity Protection status (leave enabled)
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate   # 🟡 Firewall status
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on   # Turn firewall on
openssl rand -base64 24          # 🟡 Generate a strong random password
shasum -a 256 download.dmg       # 🟡 Verify downloads against the publisher's checksum
```
 
**Security checklist 🟢**
- [ ] **FileVault ON**: System Settings → Privacy & Security → FileVault (protects data if stolen)
- [ ] **Firewall ON**: System Settings → Network → Firewall
- [ ] **Automatic updates ON**: System Settings → General → Software Update
- [ ] **Find My Mac ON**
- [ ] **Lock screen immediately**: System Settings → Lock Screen → "Require password immediately"
- [ ] Use the **Passwords app** + unique passwords + two-factor authentication
- [ ] Review **Privacy & Security** permissions (camera, mic, screen recording, full disk access)
- [ ] Only install apps from the App Store or identified developers
---
 
## 16. Automation & Scripts
 
### 16.1 Aliases & Functions (`~/.zshrc`) 🟡
 
Open the file: `open -e ~/.zshrc` (or `code ~/.zshrc`). Add, then run `source ~/.zshrc`.
 
```bash
# Navigation
alias ..="cd .."
alias ...="cd ../.."
alias dl="cd ~/Downloads"
alias dt="cd ~/Desktop"
alias proj="cd ~/projects"
 
# Listing
alias ll="ls -lah"
alias la="ls -A"
 
# Git
alias gs="git status"
alias ga="git add ."
alias gc="git commit -m"
alias gp="git push"
alias gl="git log --oneline --graph --decorate"
 
# Utilities
alias ip="ipconfig getifaddr en0"
alias pubip="curl -s ifconfig.me; echo"
alias speed="networkQuality"
alias flushdns="sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder"
alias showfiles="defaults write com.apple.finder AppleShowAllFiles -bool true; killall Finder"
alias hidefiles="defaults write com.apple.finder AppleShowAllFiles -bool false; killall Finder"
alias update="brew update && brew upgrade && brew cleanup && softwareupdate -l"
alias awake="caffeinate -d"
alias reload="source ~/.zshrc"
 
# Functions
mkcd() { mkdir -p "$1" && cd "$1"; }                     # make folder and enter it
killport() { kill -9 $(lsof -ti :"$1"); }                # killport 3000
notify() { osascript -e "display notification \"$1\" with title \"Terminal\""; }
extract() {                                              # extract any archive
  case "$1" in
    *.tar.gz|*.tgz) tar -xzf "$1" ;;
    *.tar)          tar -xf "$1" ;;
    *.zip)          unzip "$1" ;;
    *.gz)           gunzip "$1" ;;
    *) echo "Unknown format: $1" ;;
  esac
}
```
 
### 16.2 Shell Scripts
 
Save as `name.sh`, then `chmod +x name.sh` and run with `./name.sh`.
 
#### Daily Development Startup 🟡
```bash
#!/bin/zsh
# start-dev.sh: open everything for a coding session
cd ~/projects/myapp || exit 1
open -a "Visual Studio Code" .
open "http://localhost:3000"
osascript -e 'tell application "Terminal" to do script "cd ~/projects/myapp/backend && npm run dev"'
osascript -e 'tell application "Terminal" to do script "cd ~/projects/myapp/frontend && npm start"'
say "Development environment ready"
```
 
#### Git Quick Push 🟡
```bash
#!/bin/zsh
# gpush.sh: pull, commit everything, push
read "msg?Commit message: "
git pull && git add . && git commit -m "$msg" && git push && echo "✅ Pushed!"
```
 
#### Pomodoro Study Timer 🟢
```bash
#!/bin/zsh
# pomodoro.sh [work_minutes] [break_minutes] [rounds]
WORK=${1:-25}; BREAK=${2:-5}; ROUNDS=${3:-4}
for i in $(seq 1 $ROUNDS); do
  osascript -e "display notification \"Round $i: focus for $WORK min\" with title \"🍅 Pomodoro\""
  say "Focus time"
  caffeinate -d -t $((WORK*60))
  osascript -e "display notification \"Take a $BREAK min break\" with title \"☕ Break\""
  say "Break time"
  sleep $((BREAK*60))
done
say "Session complete. Well done!"
```
 
#### Weekly Cleanup 🟡
```bash
#!/bin/zsh
# cleanup.sh: safe tidy-up
echo "🧹 Cleaning..."
brew cleanup -s 2>/dev/null
rm -rf ~/Library/Caches/Homebrew/* 2>/dev/null
find ~/Downloads -type f -mtime +30 -print        # list files older than 30 days (review first!)
# find ~/Downloads -type f -mtime +30 -delete     # uncomment to actually delete
echo "Disk space now:"; df -h / | tail -1
osascript -e 'display notification "Cleanup finished" with title "Mac Maintenance"'
```
 
#### Backup Documents to USB 🟢
```bash
#!/bin/zsh
# backup.sh: incremental backup of Documents to a USB drive named BACKUP
DEST="/Volumes/BACKUP/Documents"
if [ ! -d "/Volumes/BACKUP" ]; then echo "❌ Plug in the BACKUP drive"; exit 1; fi
rsync -av --progress ~/Documents/ "$DEST/"
echo "✅ Backup complete: $(date)"
```
 
#### Batch Rename Files 🔵
```bash
# Rename all .jpeg to .jpg
for f in *.jpeg; do mv "$f" "${f%.jpeg}.jpg"; done
 
# Add a prefix to every PDF
for f in *.pdf; do mv "$f" "Lecture_$f"; done
 
# Replace spaces with underscores
for f in *\ *; do mv "$f" "${f// /_}"; done
```
> 💡 Prefer a GUI? Select files in Finder → right-click → **Rename…** for batch renaming.
 
### 16.3 Scheduling Tasks 🔵
 
```bash
crontab -e                       # Edit scheduled jobs
# Example: run backup every day at 18:00
0 18 * * * /Users/yourname/scripts/backup.sh >> /tmp/backup.log 2>&1
crontab -l                       # List jobs
launchctl list | grep -v apple   # See your launch agents (Apple's preferred scheduler)
```
> cron may need **Full Disk Access** (System Settings → Privacy & Security) to touch protected folders. The **Shortcuts app → Automation** is an easier GUI alternative.
 
---
 
## 17. Troubleshooting
 
| Problem | Fix | Level |
|---|---|---|
| App frozen | `⌘ ⌥ Esc` → Force Quit, or `killall AppName` | 🟢 |
| Mac slow | Activity Monitor → sort by CPU/Memory → quit the hog; restart | 🟢 |
| Finder/Dock glitchy | `killall Finder` / `killall Dock` | 🟢 |
| Websites not loading | Flush DNS (section 10); try `ping 8.8.8.8` to test raw internet | 🟡 |
| "Port already in use" | `lsof -i :PORT` → `kill -9 PID` | 🟡 |
| Spotlight can't find files | `sudo mdutil -E /` | 🟡 |
| "App is damaged / can't be opened" | Right-click → Open (once); only if you trust it: `xattr -d com.apple.quarantine /Applications/App.app` | 🔵 |
| Disk full | `du -sh ~/* \| sort -h`, Storage settings, `brew cleanup`, `docker system prune` | 🟡 |
| "Permission denied" | `chmod +x file` / `sudo` / check Privacy & Security permissions | 🟡 |
| `command not found: brew` | Add brew to PATH (section 7.1), open new Terminal | 🟢 |
| Startup problems | **Safe Mode**: Apple Silicon: shut down → hold power until options → select disk → hold `⇧` → Continue in Safe Mode. Intel: hold `⇧` at boot | 🔵 |
| Need to reinstall/repair | **Recovery**: Apple Silicon: hold power button at startup → Options. Intel: `⌘ R` at boot → Disk Utility → First Aid | 🔵 |
| Check system logs | Open **Console** app, or `log show --last 10m --predicate 'eventMessage contains "error"'` | 🔵 |
 
---
 
## 18. Recommended Apps
 
| App | Category | Why | Install |
|---|---|---|---|
| **Rectangle** | Window snapping | Windows-style snapping with shortcuts (free) | `brew install --cask rectangle` |
| **Raycast** / **Alfred** | Launcher | Spotlight on steroids: clipboard history, snippets, scripts | `brew install --cask raycast` |
| **Maccy** | Clipboard history | macOS has no built-in clipboard history (like Win+V) | `brew install --cask maccy` |
| **iTerm2** | Terminal | Split panes, better search | `brew install --cask iterm2` |
| **VS Code** | Code editor | Industry standard | `brew install --cask visual-studio-code` |
| **The Unarchiver** | Archives | Opens RAR, 7z etc. | `brew install --cask the-unarchiver` |
| **VLC / IINA** | Media | Plays any video format | `brew install --cask vlc` |
| **Obsidian / Notion** | Notes | Organised study/work notes | `brew install --cask obsidian` |
| **Zotero** | Citations | Free reference manager for essays & theses | `brew install --cask zotero` |
| **AppCleaner** | Uninstaller | Removes apps *and* their leftover files | `brew install --cask appcleaner` |
| **Stats** | Menu bar monitor | CPU/RAM/network at a glance | `brew install --cask stats` |
| **AltTab** | App switcher | Windows-style Alt+Tab with previews | `brew install --cask alt-tab` |
| **Keka** | Compression | Create 7z/zip with passwords | `brew install --cask keka` |
 
---
 
## 19. Daily Habits Cheat Sheet
 
```text
☀️ START OF DAY
  ⌘ Space          → open apps instantly
  Focus mode       → turn on Work/Study
  brew upgrade     → (weekly) keep tools updated
 
💻 WHILE WORKING
  ⌘ Tab / ⌘ `      → switch apps / windows
  🌐 ⌃ ← →         → tile windows side-by-side
  ⌃ ⌘ ⇧ 4          → screenshot to clipboard
  Space (Finder)   → Quick Look preview
  ⌘ ⌥ ⇧ V          → paste plain text
  ⌥ ← →            → jump words while editing
  ⌃ R (Terminal)   → search old commands
 
🚶 LEAVING DESK
  ⌃ ⌘ Q            → lock screen
 
🌙 END OF DAY / WEEK
  ⌘ Q              → quit apps you don't need
  tmutil startbackup → back up
  Restart weekly   → keeps macOS fresh
```
 
### Top 15 to Learn First
1. `⌘ Space`: Spotlight
2. `⌘ Tab`: switch apps
3. `⌘ Q` vs `⌘ W`: quit vs close
4. `⌘ ⇧ 4` / `⌘ ⇧ 5`: screenshots & recording
5. `Space` in Finder: Quick Look
6. `⌘ C` + `⌘ ⌥ V`: move files
7. `⌘ ⇧ .`: show hidden files
8. `⌃ ⌘ Q`: lock screen
9. `⌘ ⌥ Esc`: force quit
10. `⌥ ← →` / `⌘ ← →`: fast text navigation
11. `open .`: Finder from Terminal
12. `pbcopy` / `pbpaste`: clipboard from Terminal
13. `caffeinate`: stop sleep
14. `brew install`: get any tool
15. Time Machine: automatic backups
---
 
## 📚 Useful Resources
 
- [Apple: Mac keyboard shortcuts](https://support.apple.com/en-us/102650)
- [Apple: macOS User Guide](https://support.apple.com/guide/mac-help/welcome/mac)
- [Apple: Terminal User Guide](https://support.apple.com/guide/terminal/welcome/mac)
- [Homebrew](https://brew.sh)
- [SS64: macOS command reference](https://ss64.com/mac/)
- [macOS defaults list](https://macos-defaults.com)
- [tldr pages](https://tldr.sh)
---
 
**Made with ❤️ for productive students and professionals**
 
*Last updated: November 2026. Shortcuts marked "Sequoia+" need macOS 15 or newer. Check `sw_vers` for your version.*
 
### Quick Links
- [Back to Top](#-macos-productivity-guide--daily-life-student--professional)
- [Shortcuts](#2-keyboard-shortcuts)
- [Terminal Basics](#4-terminal-basics)
- [Students](#13-for-students)
- [Professionals](#14-for-professionals--developers)
- [Scripts](#16-automation--scripts)
 
