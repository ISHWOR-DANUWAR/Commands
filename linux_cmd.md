# 🐧 Linux Productivity Guide — Daily Life, Student & Professional

A complete reference for Linux desktop shortcuts, built-in features and terminal commands, from **simple to advanced**. Every entry says **what it does**, **how to use it**, and **why you need it**.

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Fedora](https://img.shields.io/badge/Fedora-51A2DA?style=for-the-badge&logo=fedora&logoColor=white)
![Arch](https://img.shields.io/badge/Arch-1793D1?style=for-the-badge&logo=arch-linux&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)

> **Importance legend**
> 🟢 **Essential**: learn on day one, you will use it constantly
> 🟡 **Useful**: saves real time once you know it
> 🔵 **Advanced**: power-user, developer or sysadmin territory

> **Key names:** `Super` = Windows/⌘ key (KDE calls it `Meta`) · `Ctrl` · `Alt` · `Shift` · `PrtSc` = Print Screen
> **Distro tags:** 🟠 Ubuntu/Debian/Mint (`apt`) · 🔵 Fedora/RHEL (`dnf`) · 🟦 Arch/Manjaro (`pacman`)

---

## 📋 Table of Contents

1. [Getting Started: The Linux Mindset](#1-getting-started-the-linux-mindset)
2. [Desktop Keyboard Shortcuts (GNOME & KDE)](#2-desktop-keyboard-shortcuts-gnome--kde)
3. [Built-in Productivity Features](#3-built-in-productivity-features)
4. [Terminal Basics](#4-terminal-basics)
5. [Navigation & File Management](#5-navigation--file-management)
6. [Package Management](#6-package-management)
7. [Users, Permissions & sudo](#7-users-permissions--sudo)
8. [System Information & Hardware](#8-system-information--hardware)
9. [Services & Logs (systemd)](#9-services--logs-systemd)
10. [Processes & Performance](#10-processes--performance)
11. [Network Commands](#11-network-commands)
12. [Disks, Mounting, Backup & Archives](#12-disks-mounting-backup--archives)
13. [Desktop Tricks from the Terminal](#13-desktop-tricks-from-the-terminal)
14. [For Students](#14-for-students)
15. [For Professionals & Developers](#15-for-professionals--developers)
16. [Server Administration](#16-server-administration)
17. [Security & Privacy](#17-security--privacy)
18. [Automation & Scripts](#18-automation--scripts)
19. [Troubleshooting](#19-troubleshooting)
20. [Recommended Apps](#20-recommended-apps)
21. [Daily Habits Cheat Sheet](#21-daily-habits-cheat-sheet)

---

## 1. Getting Started: The Linux Mindset

| Windows / Mac | Linux equivalent | Why it matters |
|---|---|---|
| Windows / macOS | **Distribution (distro)**: Ubuntu, Fedora, Mint, Arch, Debian… | Same Linux kernel, different defaults and package managers |
| The desktop | **Desktop environment**: GNOME (Ubuntu, Fedora), KDE Plasma, Cinnamon (Mint), XFCE | Shortcuts depend on this, not the distro |
| File Explorer / Finder | **Files (Nautilus)** in GNOME, **Dolphin** in KDE | Your file manager |
| Task Manager | **System Monitor**, or `htop` in terminal | See what's slowing you down |
| Control Panel | **Settings** app (+ GNOME Tweaks / KDE System Settings) | Configuration |
| CMD / PowerShell / Terminal | **Terminal** running **bash** (or zsh/fish) | Linux's real power lives here |
| winget / Homebrew / App Store | `apt` / `dnf` / `pacman`, **Flatpak**, **Snap**, Software Center | Install everything from trusted repositories |
| Administrator | **root**, used via `sudo` | Admin rights only when needed; safer by design |
| `C:\` drive letters | One tree starting at `/` | Drives are "mounted" into folders like `/media/you/USB` |
| `\` backslash paths | `/` forward slash paths | `/home/you/Documents` |
| Case-insensitive files | **Case-sensitive**: `File.txt` ≠ `file.txt` | Common beginner gotcha |
| File extensions decide type | Permissions decide what can run (`chmod +x`) | Scripts need the execute bit |

**Find out what you're running:**
```bash
cat /etc/os-release        # Distro name & version
echo $XDG_CURRENT_DESKTOP  # GNOME, KDE, X-Cinnamon…
echo $XDG_SESSION_TYPE     # wayland or x11 (affects screenshot/clipboard tools)
```

---

## 2. Desktop Keyboard Shortcuts (GNOME & KDE)

> Shortcuts can be viewed and changed in **Settings → Keyboard → Keyboard Shortcuts** (GNOME) or **System Settings → Shortcuts** (KDE).

### 2.1 Essential System Shortcuts 🟢

| Action | GNOME (Ubuntu, Fedora) | KDE Plasma | Why |
|---|---|---|---|
| App launcher / search | `Super` | `Super` (Meta) or `Alt Space` (KRunner) | Open anything by typing |
| Open terminal | `Ctrl Alt T` (Ubuntu) | `Ctrl Alt T` | You'll live here |
| Run a command | `Alt F2` | `Alt F2` / `Alt Space` | Quick launch |
| Switch apps | `Alt Tab` | `Alt Tab` | Multitasking |
| Switch windows of same app | ``Alt ` `` | ``Alt ` `` | Multiple browser windows |
| Close window | `Alt F4` (or `Ctrl Q` to quit app) | `Alt F4` | |
| Lock screen | `Super L` | `Super L` / `Ctrl Alt L` | **Always** when leaving your desk |
| Log out / power menu | `Ctrl Alt Del` | `Ctrl Alt Del` | |
| Overview of all windows | `Super` / `Super A` (app grid) | `Super W` | Find lost windows |
| Notifications / calendar | `Super V` | Click clock | |
| Clipboard history | via extension (e.g. *Clipboard Indicator*) | `Super V` (Klipper, built in) | Paste older copies |
| Settings | Search "Settings" | Search "System Settings" | |
| Emoji | `Ctrl .` or `Ctrl ;` (in GTK apps) | `Super .` | |
| Switch keyboard layout | `Super Space` | `Super Alt K` | Multilingual typing |
| File manager | `Super E` (Ubuntu) | `Super E` | |
| System monitor | search "System Monitor" | `Ctrl Esc` | Kill frozen apps |

### 2.2 Screenshots & Recording 🟢

| Action | GNOME 42+ | KDE (Spectacle) | Why |
|---|---|---|---|
| Screenshot tool (area/window/screen + recording) | `PrtSc` | `PrtSc` | Capture anything |
| Whole screen instantly | `Shift PrtSc` | `Shift PrtSc` | |
| Active window | `Alt PrtSc` | `Super PrtSc` | Clean app screenshots |
| Rectangular region | `PrtSc` → drag | `Super Shift S` | Most-used |
| Screen recording | `PrtSc` → toggle video icon (or `Ctrl Shift Alt R`) | Spectacle → Recording | Tutorials, bug reports |

Screenshots save to `~/Pictures/Screenshots` and are also copied to the clipboard.

### 2.3 Window Management 🟡

| Action | GNOME | KDE | Why |
|---|---|---|---|
| Maximise / restore | `Super ↑` / `Super ↓` | `Super PgUp` / `Super PgDn` | |
| Tile left / right | `Super ←` / `Super →` | `Super ←` / `Super →` | Side-by-side work |
| Minimise | `Super H` | `Super PgDn` | |
| Next / previous workspace | `Super PgDn` / `Super PgUp` or `Ctrl Alt ←/→` | `Ctrl F1–F4` / `Ctrl Super ←/→` | Separate study, work, fun |
| Move window to workspace | `Super Shift PgDn/PgUp` | `Ctrl Shift F1–F4` | |
| Move window to other monitor | `Super Shift ←/→` | `Super Shift ←/→` | |
| Move a window with mouse | Hold `Super` + drag anywhere in window | `Alt` + drag | Grab windows anywhere |
| Fullscreen | `F11` (most apps) | `F11` | |
| Open docked app N | `Super 1–9` | `Super 1–9` | Launch pinned apps instantly |

### 2.4 File Manager Shortcuts 🟢 (Nautilus / Dolphin)

| Shortcut | What it does | Why |
|---|---|---|
| `Ctrl H` | Show/hide hidden (dot) files | See `.bashrc`, `.gitignore`, `.env` |
| `Ctrl L` | Type a path | Jump to `/etc`, `~/.config` instantly |
| `F2` | Rename | |
| `Ctrl Shift N` | New folder | |
| `Delete` | Move to Trash | |
| `Shift Delete` | Delete permanently | Careful: no undo |
| `Alt ↑` | Parent folder | |
| `Alt ←` / `Alt →` | Back / forward | |
| `Alt Home` | Home folder | |
| `Ctrl 1` / `Ctrl 2` | List / grid view (Nautilus) | |
| `Space` | Quick preview (Nautilus needs `sushi` package; Dolphin: hover/F11 info) | Preview without opening |
| `Ctrl T` | New tab | Compare folders |
| `F4` (Dolphin) / right-click → "Open in Terminal" | Terminal in this folder | Jump from GUI to CLI |
| `Ctrl F` | Search in folder | |
| `Alt Enter` / `Ctrl I` | Properties | Size, permissions |
| Middle-click a folder | Open in new tab | |

### 2.5 Text Editing & Clipboard 🟡

| Shortcut | What it does | Why |
|---|---|---|
| `Ctrl ←` / `Ctrl →` | Jump word by word | Faster editing |
| `Home` / `End` | Start / end of line | |
| `Ctrl Home` / `Ctrl End` | Start / end of document | |
| `Ctrl Backspace` | Delete previous word | |
| `Ctrl Shift V` | Paste without formatting (most apps) / paste in **terminal** | Terminals use Ctrl+Shift+C/V |
| **Select text, then middle-click** | **Primary selection paste**: a second clipboard unique to Linux | Copy-paste with zero keystrokes |
| `Ctrl Shift U` + hex code + `Space` | Type any Unicode character (GTK apps), e.g. `2014` = — | Special symbols |
| Compose key (enable in Tweaks/Settings) | `Compose` `'` `e` → é | Accents for any language |

### 2.6 Browser Shortcuts 🟡 (Firefox / Chrome)

| Shortcut | What it does |
|---|---|
| `Ctrl L` | Focus address bar |
| `Ctrl T` / `Ctrl W` | New / close tab |
| `Ctrl Shift T` | Reopen closed tab |
| `Ctrl 1–8` / `Ctrl 9` | Jump to tab / last tab |
| `Ctrl Tab` / `Ctrl Shift Tab` | Next / previous tab |
| `Ctrl + / - / 0` | Zoom in / out / reset |
| `F9` (Firefox) | Reader view |
| `Ctrl Shift I` / `F12` | Developer tools |
| `Ctrl Shift P` (Firefox) / `Ctrl Shift N` (Chrome) | Private window |

### 2.7 Emergency Shortcuts 🔵

| Shortcut | What it does | Why |
|---|---|---|
| `Ctrl Alt F3`–`F6` | Switch to a text console (TTY) | Desktop frozen? Log in here and fix it |
| `Ctrl Alt F1` or `F2` (varies) | Back to the graphical desktop | |
| `Alt SysRq` + `R E I S U B` (slowly) | Safe emergency reboot | Last resort; many distros disable it, check `cat /proc/sys/kernel/sysrq` |

---

## 3. Built-in Productivity Features

| Feature | How to use | Why you need it | Level |
|---|---|---|---|
| **Activities search** | `Super` → type app, file, setting, `45*12` | Launcher + calculator | 🟢 |
| **Workspaces** | `Super PgUp/PgDn` | Separate contexts, fewer distractions | 🟢 |
| **Night Light** | Settings → Displays → Night Light | Easier on the eyes at night | 🟢 |
| **Do Not Disturb** | Click clock → toggle DND | Focus while studying/working | 🟢 |
| **Online Accounts** | Settings → Online Accounts (Google, Microsoft, Nextcloud) | Calendar, contacts, Drive in the desktop | 🟡 |
| **GNOME Extensions** | Install *Extension Manager* | Clipboard history, system stats, dock tweaks | 🟡 |
| **GNOME Tweaks** | `sudo apt install gnome-tweaks` | Minimise button, fonts, startup apps | 🟡 |
| **KDE Connect / GSConnect** | Install app on phone + desktop | Share files, clipboard, notifications with Android/iPhone | 🟡 |
| **KRunner** (KDE) | `Alt Space` → calculations, conversions, web search | Super-launcher | 🟡 |
| **Timeshift** | Install → schedule snapshots | **System restore points**: undo a bad update | 🟢 |
| **Déjà Dup (Backups)** | Settings / "Backups" app | Automatic personal file backups | 🟢 |
| **Disks** (gnome-disks) | Search "Disks" | Format USBs, check SMART health, create bootable images | 🟡 |
| **Document Viewer / Okular** | Open PDFs | Annotate, highlight, sign | 🟢 |
| **LibreOffice** | Usually preinstalled | Free Word/Excel/PowerPoint alternative | 🟢 |
| **Flatpak + Flathub** | Software app or `flatpak install` | Latest versions of apps on any distro | 🟢 |

---

## 4. Terminal Basics

**Open:** `Ctrl Alt T` (Ubuntu/most), or search "Terminal".
Default shell is usually **bash**; config file `~/.bashrc`. (If you use zsh: `~/.zshrc`.)

**Why learn the terminal?** On Linux it's not optional. It's the fastest way to install software, fix problems, handle bulk files and run servers. Almost every online guide uses it.

### 4.1 Terminal Shortcuts 🟢

| Shortcut | What it does |
|---|---|
| `Tab` | Auto-complete (press twice to list options) |
| `↑` / `↓` | Previous / next command |
| `Ctrl R` | **Search command history**, extremely useful |
| `Ctrl C` | Stop the running command |
| `Ctrl Z` | Pause command (`fg` resumes, `bg` sends to background) |
| `Ctrl D` | Exit shell / end input |
| `Ctrl L` | Clear screen |
| `Ctrl A` / `Ctrl E` | Start / end of line |
| `Ctrl U` / `Ctrl K` | Delete to start / end of line |
| `Ctrl W` | Delete previous word |
| `Alt .` | Insert last argument of previous command |
| `Ctrl Shift C` / `Ctrl Shift V` | Copy / paste in terminal |
| `Ctrl Shift T` | New tab |
| `!!` | Repeat last command (`sudo !!` = rerun as admin) |

### 4.2 Getting Help 🟢

```bash
man ls                  # Full manual (q to quit, / to search, n for next match)
ls --help               # Quick help for most commands
tldr tar                # Example-based cheat sheet (install: tldr)
apropos "copy file"     # Find commands by description
which python3           # Where is a command?
type ll                 # Alias, function or program?
history | grep ssh      # Find old commands
```

### 4.3 Directory Layout You Must Know 🟢

| Path | Meaning |
|---|---|
| `~` | Your home (`/home/yourname`) |
| `/` | Root of everything |
| `/etc` | System configuration files |
| `/var/log` | Log files |
| `/usr/bin`, `/usr/local/bin` | Programs |
| `/opt` | Optional/third-party software |
| `/tmp` | Temporary files (cleared on reboot) |
| `/media/you/` or `/run/media/you/` | USB drives & external disks |
| `/mnt` | Manual mount point |
| `~/.config` | Your app settings |
| `~/.local/share` | Your app data |
| `/dev` | Devices (disks are `/dev/sda`, `/dev/nvme0n1`) |
| `/proc`, `/sys` | Live kernel/hardware info |

> ⚠️ Spaces in names need quotes: `cd "My Files"` or `cd My\ Files`.

---

## 5. Navigation & File Management

### 5.1 Navigation 🟢

```bash
pwd                     # Where am I?
ls                      # List files
ls -la                  # All files incl. hidden, with details
ls -lh                  # Human-readable sizes
ls -lt                  # Newest first
cd Documents            # Enter folder
cd ..                   # Up one level
cd  (or cd ~)           # Go home
cd -                    # Toggle to previous folder
pushd /etc ; popd       # Save location, go somewhere, come back
tree -L 2               # Folder structure 2 levels deep (install: tree)
xdg-open .              # Open current folder in the file manager ← use this a lot!
```

### 5.2 Create, Copy, Move, Delete 🟢

```bash
mkdir notes                    # New folder
mkdir -p uni/year2/sem1        # Nested folders
touch todo.txt                 # Empty file
cp file.txt backup.txt         # Copy
cp -r folder/ folder_copy/     # Copy folder
cp -i a b                      # Ask before overwriting
mv old.txt new.txt             # Rename
mv file.txt ~/Documents/       # Move
rm file.txt                    # Delete permanently (no Trash!)
rm -i *.log                    # Ask before each delete
rm -r folder                   # Delete folder
gio trash file.txt             # Send to Trash instead (GNOME), safer
ln -s /very/long/path shortcut # Symbolic link (shortcut)
```
> ⚠️ **Never** run `rm -rf /` or `rm -rf ~` or paste `rm` commands you don't understand. There's no undo.

### 5.3 Viewing & Searching 🟢

```bash
cat file.txt                   # Print file
less big.log                   # Scroll (q quit, / search)
head -n 20 data.csv            # First 20 lines
tail -n 50 app.log             # Last 50 lines
tail -f app.log                # Follow live
wc -l data.csv                 # Count lines
grep "error" app.log           # Search text
grep -rni "todo" .             # Recursive, case-insensitive, line numbers
find . -name "*.pdf"           # Find by name
find ~ -size +1G               # Big files
find . -mtime -1               # Modified in last 24h
locate report.docx             # Instant search from index (install plocate; sudo updatedb)
diff old.txt new.txt           # Compare files
file mystery.bin               # Identify file type
```

### 5.4 Text Processing (Data Superpowers) 🔵

```bash
sort names.txt | uniq -c | sort -rn   # Count & rank duplicates
cut -d',' -f1,3 data.csv              # Columns 1 and 3
awk -F',' '{s+=$3} END {print s}' data.csv   # Sum column 3
sed 's/old/new/g' file.txt            # Replace (print)
sed -i 's/old/new/g' file.txt         # Replace in place
tr 'a-z' 'A-Z' < file.txt             # Uppercase
cat a.txt b.txt > all.txt             # Merge
echo "line" >> log.txt                # Append
cmd | tee out.txt                     # Show and save output
cmd > out.txt 2>&1                    # Save output + errors
xargs                                 # Feed output as arguments: find . -name "*.tmp" | xargs rm
```

---

## 6. Package Management

**Why:** Linux installs software from trusted, signed repositories. One command installs, updates or removes anything, with no hunting for `.exe` installers.

### 6.1 Distro Package Managers 🟢

| Task | 🟠 Ubuntu/Debian (`apt`) | 🔵 Fedora (`dnf`) | 🟦 Arch (`pacman`) |
|---|---|---|---|
| Refresh package list | `sudo apt update` | (automatic) `sudo dnf check-update` | `sudo pacman -Sy` |
| Upgrade everything | `sudo apt upgrade` | `sudo dnf upgrade` | `sudo pacman -Syu` |
| Install | `sudo apt install vlc` | `sudo dnf install vlc` | `sudo pacman -S vlc` |
| Remove | `sudo apt remove vlc` | `sudo dnf remove vlc` | `sudo pacman -R vlc` |
| Remove + config/deps | `sudo apt purge vlc && sudo apt autoremove` | `sudo dnf autoremove` | `sudo pacman -Rns vlc` |
| Search | `apt search vlc` | `dnf search vlc` | `pacman -Ss vlc` |
| Package info | `apt show vlc` | `dnf info vlc` | `pacman -Si vlc` |
| List installed | `apt list --installed` | `dnf list installed` | `pacman -Q` |
| Which package owns a file | `dpkg -S /usr/bin/ls` | `rpm -qf /usr/bin/ls` | `pacman -Qo /usr/bin/ls` |
| Install a local file | `sudo apt install ./app.deb` | `sudo dnf install ./app.rpm` | `sudo pacman -U app.pkg.tar.zst` |
| Clean cache | `sudo apt clean` | `sudo dnf clean all` | `sudo pacman -Sc` |
| Update history | `less /var/log/apt/history.log` | `dnf history` | `less /var/log/pacman.log` |

> ⚠️ **Arch:** never run `pacman -Sy <pkg>` alone (partial upgrade). Use `pacman -Syu <pkg>`.
> 🟦 Arch users also have the **AUR** via helpers like `yay` or `paru`; read PKGBUILDs before installing.

### 6.2 Universal Packages 🟡

```bash
# Flatpak (default on Fedora, Mint; add Flathub once)
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak search spotify
flatpak install flathub com.spotify.Client
flatpak update
flatpak list
flatpak uninstall --unused          # Free space

# Snap (default on Ubuntu)
snap find code
sudo snap install code --classic
sudo snap refresh
snap list

# AppImage (portable single-file apps)
chmod +x App.AppImage && ./App.AppImage
```

### 6.3 Recommended Installs (apt names; most are the same on dnf/pacman)

```bash
# Essentials 🟢
sudo apt install git curl wget htop tree tldr unzip p7zip-full build-essential

# Modern CLI upgrades 🔵
sudo apt install bat ripgrep fd-find fzf zoxide btop ncdu
#   Ubuntu names: bat → batcat, fd → fdfind (add aliases)

# Media & documents 🟡
sudo apt install ffmpeg imagemagick pandoc poppler-utils qpdf libheif-examples

# Desktop apps 🟢
sudo apt install vlc gimp libreoffice timeshift flameshot
sudo apt install ubuntu-restricted-extras     # 🟠 codecs, MS fonts
```

---

## 7. Users, Permissions & sudo

### 7.1 sudo & root 🟢

```bash
sudo command            # Run one command as admin (asks YOUR password)
sudo -i                 # Root shell (use sparingly; exit with `exit`)
sudo !!                 # Rerun previous command with sudo
sudo -l                 # What am I allowed to do?
```
**Why:** Linux keeps you as a normal user so mistakes and malware can't damage the system without your password.

### 7.2 Permissions 🟢

```text
-rwxr-xr--  1 you group  file.sh
 │└┬┘└┬┘└┬┘
 │ │  │  └── others: r-- (read)
 │ │  └───── group:  r-x (read, execute)
 │ └──────── owner:  rwx (read, write, execute)
 └────────── type: - file, d directory, l link
```
```bash
chmod +x script.sh           # Make executable
chmod 644 file.txt           # Owner rw, others read
chmod 755 folder             # Owner full, others read/enter
chmod 600 ~/.ssh/id_ed25519  # Private key: owner only (SSH requires it)
chmod -R u+rw folder         # Recursive
sudo chown you:you file      # Change owner
sudo chown -R $USER:$USER ~/projects   # Fix ownership of your stuff
```

### 7.3 Users & Groups 🟡

```bash
whoami; id                          # Who am I, which groups
sudo adduser alice                  # 🟠 Friendly user creation
sudo useradd -m -s /bin/bash alice  # 🔵🟦 Create user with home folder
sudo passwd alice                   # Set password
passwd                              # Change your own password
sudo usermod -aG sudo alice         # 🟠 Grant admin (group "wheel" on 🔵🟦)
sudo usermod -aG docker $USER       # Use Docker without sudo (log out/in)
sudo deluser alice / userdel -r alice   # Delete user
groups                              # Your groups
who / w / last                      # Who's logged in / login history
```

---

## 8. System Information & Hardware

```bash
cat /etc/os-release           # 🟢 Distro & version
uname -r                      # 🟢 Kernel version
uname -m                      # x86_64 or aarch64 (ARM)
hostnamectl                   # 🟢 OS, kernel, hostname, hardware summary
uptime                        # 🟢 Time since boot + load
free -h                       # 🟢 RAM usage
df -h                         # 🟢 Disk space
lscpu                         # 🟡 CPU details
lsblk                         # 🟢 Disks & partitions
lspci                         # 🟡 PCI devices (GPU, Wi-Fi card)
lspci -k | grep -A3 -i vga    # 🔵 GPU and its driver
lsusb                         # 🟡 USB devices
inxi -Fxz                     # 🟡 Full system report, great for forum help (install inxi)
sudo dmidecode -t system      # 🔵 Model, serial number
sensors                       # 🟡 Temperatures (install lm-sensors, run sudo sensors-detect)
upower -i $(upower -e | grep BAT)   # 🟡 Battery health & charge
nvidia-smi                    # 🔵 NVIDIA GPU usage (with NVIDIA driver)
timedatectl                   # 🟡 Time, timezone, NTP
sudo timedatectl set-timezone Europe/London
date; cal; cal 2026           # Date & calendar
```
**Why:** Forum help, driver issues, buying upgrades and checking battery/disk health all start with these.

---

## 9. Services & Logs (systemd)

Almost every modern distro uses **systemd** to run background services (web servers, databases, Bluetooth, SSH).

### 9.1 Services 🟡

```bash
systemctl status ssh              # Is it running? Recent logs
sudo systemctl start nginx        # Start now
sudo systemctl stop nginx         # Stop
sudo systemctl restart nginx      # Restart (after config changes)
sudo systemctl reload nginx       # Reload config without downtime
sudo systemctl enable nginx       # Start at boot
sudo systemctl enable --now nginx # Enable AND start
sudo systemctl disable nginx      # Don't start at boot
systemctl list-units --type=service --state=running   # Running services
systemctl --failed                # What's broken?
systemd-analyze blame             # 🔵 What slows down boot
```

### 9.2 Logs 🟡

```bash
journalctl -xe                    # Recent logs with explanations
journalctl -u nginx               # Logs for one service
journalctl -u nginx -f            # Follow live
journalctl -b                     # Since last boot
journalctl -b -1 -p err           # Errors from the PREVIOUS boot (after a crash)
journalctl --since "1 hour ago"
sudo journalctl --vacuum-size=500M   # Shrink logs, free space
dmesg -H                          # Kernel messages (hardware/driver problems)
sudo tail -f /var/log/syslog      # 🟠 Classic system log
```

### 9.3 Power 🟢

```bash
systemctl suspend                 # Sleep
systemctl hibernate               # Hibernate (if configured)
sudo reboot                       # Restart
sudo shutdown now                 # Power off
sudo shutdown -h +30              # Power off in 30 minutes
sudo shutdown -c                  # Cancel scheduled shutdown
```

---

## 10. Processes & Performance

```bash
htop                              # 🟢 Interactive process viewer (F9 kill, F6 sort, / search)
btop                              # 🟡 Prettier: CPU, RAM, disk, network
top                               # Always available fallback
ps aux                            # All processes
ps aux --sort=-%mem | head        # 🟡 Top memory users
pgrep -a firefox                  # Find process IDs
kill 1234                         # Politely stop PID 1234
kill -9 1234                      # Force kill
pkill firefox                     # Kill by name
killall -9 chrome                 # Kill all by name
xkill                             # 🟡 Click a frozen window to kill it (X11 only)
sudo lsof -i :3000                # 🟢 What's using port 3000?
sudo fuser -k 3000/tcp            # 🔵 Kill whatever is on port 3000
nice -n 10 ./heavy_job.sh         # 🔵 Run with lower priority
renice +10 -p 1234                # 🔵 Lower priority of a running process
command &                         # Run in background
jobs; fg %1; bg %1                # Manage background jobs
nohup ./long_task.sh &            # 🔵 Keep running after closing terminal
watch -n 2 free -h                # 🟡 Re-run a command every 2s
time ./script.sh                  # 🟡 How long does it take?
```

---

## 11. Network Commands

```bash
ip a                              # 🟢 IP addresses of all interfaces
ip r                              # 🟡 Routes / default gateway
hostname -I                       # 🟢 Just your local IP(s)
curl ifconfig.me; echo            # 🟢 Public IP
ping -c 4 google.com              # 🟢 Internet working?
nmcli device status               # 🟢 Network devices (NetworkManager)
nmcli device wifi list            # 🟢 Visible Wi-Fi networks
nmcli device wifi connect "SSID" password "pass"   # 🟡 Connect from terminal
nmcli device wifi show-password   # 🟡 Show current Wi-Fi password + QR code
nmcli connection show             # 🟡 Saved connections
ss -tulpn                         # 🟡 Listening ports & which program (sudo for all)
traceroute google.com             # 🟡 Where the connection breaks (install traceroute)
mtr google.com                    # 🔵 Live traceroute + ping
dig example.com                   # 🟡 DNS lookup (dnsutils / bind-utils)
resolvectl status                 # 🔵 DNS servers in use
sudo resolvectl flush-caches      # 🟡 Flush DNS (systemd-resolved)
speedtest-cli                     # 🟢 Speed test (install speedtest-cli)
curl -O https://site/file.zip     # 🟢 Download
wget -c https://site/big.iso      # 🟢 Download, resumable
curl -I https://example.com       # 🔵 HTTP headers only
sudo nmap -sn 192.168.1.0/24      # 🔵 Devices on your network (only networks you own/manage)
ssh user@host                     # 🟢 Remote login
scp file user@host:~/             # 🟡 Copy to server
```

---

## 12. Disks, Mounting, Backup & Archives

### 12.1 Disk Space 🟢

```bash
df -h                             # Free space per filesystem
du -sh *                          # Size of each item here
du -sh ~/* | sort -h              # Biggest things in home
ncdu ~                            # 🟡 Interactive disk usage explorer (best tool!)
sudo du -sh /var/log /var/cache   # Common space hogs
```

### 12.2 Disks & Mounting 🔵

```bash
lsblk -f                          # Disks, partitions, filesystems, mount points
sudo blkid                        # UUIDs (for /etc/fstab)
sudo mkdir -p /mnt/usb
sudo mount /dev/sdb1 /mnt/usb     # Mount a partition
sudo umount /mnt/usb              # Unmount before unplugging!
udisksctl mount -b /dev/sdb1      # Mount like the file manager does (no sudo)
udisksctl power-off -b /dev/sdb   # Safely eject a USB drive
sudo fdisk -l                     # Partition tables
sudo mkfs.exfat -n MYUSB /dev/sdb1   # ⚠️ Format USB as exFAT (Windows + Mac + Linux)
sudo smartctl -a /dev/sda         # Disk health (install smartmontools)
sudo fsck /dev/sdb1               # Check/repair (only on UNMOUNTED partitions)
sudo dd if=distro.iso of=/dev/sdX bs=4M status=progress oflag=sync   # ⚠️ Write bootable USB
```
> ⚠️ `mkfs` and `dd` **destroy data**. Triple-check the device name with `lsblk` first. `dd` is nicknamed "disk destroyer" for a reason. GUI alternatives: **Disks**, **Impression**, **balenaEtcher**.

**Auto-mount at boot** by adding a line to `/etc/fstab` (back it up first: a typo can stop boot):
```text
UUID=xxxx-xxxx  /mnt/data  ext4  defaults,nofail  0  2
```
Then test with `sudo mount -a` before rebooting.

### 12.3 Archives 🟢

```bash
tar -czf backup.tar.gz folder/    # Create .tar.gz
tar -xzf backup.tar.gz            # Extract .tar.gz
tar -xf anything.tar.xz           # tar auto-detects compression
tar -tf archive.tar.gz            # List contents
zip -r project.zip project/       # Zip
zip -er secret.zip folder/        # Password-protected zip
unzip file.zip -d outdir/         # Unzip to folder
7z x file.7z                      # Extract 7z/rar (p7zip)
7z a -p archive.7z folder/        # Encrypted 7z
```

### 12.4 Backup 🟢

```bash
rsync -av --progress ~/Documents/ /media/$USER/USB/Documents/   # Copy only changes
rsync -av --delete src/ dest/     # 🔵 Exact mirror (deletes extras in dest!)
sudo timeshift --create --comments "before upgrade"   # System snapshot
sudo timeshift --list
sha256sum ubuntu.iso              # Verify downloads
```
**Why:** Follow the **3-2-1 rule**: 3 copies, 2 media, 1 offsite. Use **Timeshift** for the system and **Déjà Dup / rsync** for your files.

---

## 13. Desktop Tricks from the Terminal

| Command | What it does | Why / example | Level |
|---|---|---|---|
| `xdg-open file.pdf` | Open with default app | Launch anything from terminal | 🟢 |
| `xdg-open .` | Open folder in file manager | Bridge CLI ↔ GUI | 🟢 |
| `xdg-open https://site.com` | Open in default browser | | 🟢 |
| `wl-copy < file` / `wl-paste` | Clipboard on **Wayland** (pkg `wl-clipboard`) | `wl-copy < ~/.ssh/id_ed25519.pub` | 🟢 |
| `xclip -sel clip < file` / `xclip -o -sel clip` | Clipboard on **X11** | Same as above for X11 | 🟢 |
| `notify-send "Done" "Build finished"` | Desktop notification | Alert when long tasks finish | 🟡 |
| `spd-say "Task finished"` / `espeak-ng "hi"` | Text-to-speech | Audio alerts, proofreading | 🟡 |
| `systemd-inhibit --what=idle:sleep ./long_job.sh` | Prevent sleep while a command runs | Downloads, training, backups | 🟢 |
| `systemd-inhibit --what=idle sleep 3h` | Keep screen awake 3 hours | Reading, presenting | 🟢 |
| `gsettings set org.gnome.desktop.interface show-battery-percentage true` | Show battery % (GNOME) | | 🟢 |
| `gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'` | Add minimise/maximise buttons (GNOME) | Windows-style buttons | 🟡 |
| `gsettings set org.gnome.mutter center-new-windows true` | Open new windows centred | | 🟡 |
| `gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'` | Dark mode | | 🟢 |
| `gsettings list-recursively \| grep -i key` | Explore every hidden GNOME setting | | 🔵 |
| `flameshot gui` | Annotated screenshots (arrows, blur, text) | Bug reports, tutorials | 🟡 |
| `convert photo.png photo.jpg` (or `magick` on IM7) | Convert images | | 🟡 |
| `mogrify -resize 1600x1600\> *.jpg` | Shrink all JPGs (only if larger) | Uploads, email | 🟡 |
| `heif-convert photo.heic photo.jpg` | iPhone HEIC → JPG (`libheif-examples`) | Upload portals reject HEIC | 🟢 |
| `libreoffice --headless --convert-to pdf report.docx` | Convert Office docs to PDF in bulk | Submissions | 🟢 |
| `pdfunite a.pdf b.pdf out.pdf` | Merge PDFs (`poppler-utils`) | Combine assignments | 🟢 |
| `pdftotext file.pdf - \| wc -w` | Word count of a PDF | | 🟡 |
| `qpdf in.pdf --pages . 1-3 -- out.pdf` | Extract pages 1–3 | | 🟡 |
| `ffmpeg -i in.mov -vcodec libx264 -crf 28 -preset veryfast out.mp4` | Compress/convert video | Shrink recordings for upload | 🟡 |
| `ffmpeg -i lecture.mp4 -vn lecture.mp3` | Extract audio | Listen to lectures | 🟡 |

---

## 14. For Students

### 14.1 Study Setup 🟢

| Task | How | Why |
|---|---|---|
| Block distractions | Do Not Disturb + a dedicated "Study" workspace | Deep focus |
| Separate contexts | Workspace 1: study, 2: research, 3: music/chat | Less mental switching |
| Eye comfort | Night Light (Settings → Displays) | Late-night sessions |
| Never lose work | Timeshift + Déjà Dup + cloud (Nextcloud, Google Drive via Online Accounts, `rclone`) | Assignments are irreplaceable |
| Phone ↔ PC | KDE Connect / GSConnect | Send files and photos of the whiteboard instantly |
| Notes | Obsidian, Joplin, Logseq, Xournal++ (handwriting/PDF annotation) | Organised, searchable notes |
| Citations | Zotero | Free reference manager with Word/LibreOffice plugin |
| Writing | LibreOffice Writer, LaTeX (`texlive`) + TeXstudio, or Overleaf | Essays, theses, maths |

### 14.2 Handy Commands for Students

```bash
# Convert iPhone photos for upload 🟢
for f in *.HEIC; do heif-convert "$f" "${f%.*}.jpg"; done

# Shrink images 🟢
mogrify -resize 1600x1600\> *.jpg

# Word → PDF for submission 🟢
libreoffice --headless --convert-to pdf essay.docx

# Merge lecture PDFs 🟢
pdfunite week1.pdf week2.pdf week3.pdf all_weeks.pdf

# Images → one PDF 🟡  (if blocked, edit ImageMagick's policy.xml or use img2pdf)
img2pdf *.jpg -o scans.pdf

# Word count 🟡
wc -w essay.md
pdftotext essay.pdf - | wc -w

# Markdown notes → Word/PDF 🔵
pandoc notes.md -o notes.docx
pandoc notes.md -o notes.pdf        # needs texlive

# Proofread by listening 🟡
pdftotext essay.pdf - | spd-say -e

# Calculator 🟡
echo "scale=2; (78+85+91)/3" | bc
python3 -c "print(2**64)"

# Tidy Downloads 🟡
cd ~/Downloads && mkdir -p PDFs Images Docs
mv *.pdf PDFs/ 2>/dev/null; mv *.{jpg,jpeg,png} Images/ 2>/dev/null; mv *.{docx,pptx,xlsx,odt} Docs/ 2>/dev/null

# Keep awake during an online exam or lecture recording 🟢
systemd-inhibit --what=idle:sleep sleep 3h
```

### 14.3 Programming for Students 🟢

```bash
# Compilers and build tools
sudo apt install build-essential gdb      # 🟠 gcc, g++, make
sudo dnf groupinstall "Development Tools" # 🔵 (newer dnf: sudo dnf group install development-tools)
sudo pacman -S base-devel gdb             # 🟦

# C / C++
gcc -Wall hello.c -o hello && ./hello
g++ -std=c++17 -Wall main.cpp -o main && ./main
gdb ./main                                 # Debug

# Python (always use a virtual environment)
sudo apt install python3-venv python3-pip  # 🟠
python3 -m venv .venv
source .venv/bin/activate
pip install numpy pandas matplotlib jupyter
pip freeze > requirements.txt
deactivate
jupyter notebook

# Java
sudo apt install default-jdk
javac Main.java && java Main

# Web
sudo apt install nodejs npm        # or use nvm for newer versions
python3 -m http.server 8000        # Quick static web server
```
> 💡 Newer Debian/Ubuntu/Fedora block `pip install` system-wide ("externally-managed-environment"). That's intentional, so use a **venv**, or `pipx` for CLI tools.

---

## 15. For Professionals & Developers

### 15.1 First-Day Dev Setup 🟢

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install git curl wget build-essential htop tree unzip jq
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main

# VS Code (Flatpak, Snap or Microsoft's repo)
sudo snap install code --classic           # 🟠
flatpak install flathub com.visualstudio.code   # any distro
```

### 15.2 SSH Keys 🟢

```bash
ssh-keygen -t ed25519 -C "you@example.com"   # Create key (set a passphrase)
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub | wl-copy          # Copy public key (xclip -sel clip on X11)
ssh -T git@github.com                        # Test GitHub
ssh-copy-id user@server                      # Install your key on a server (no more passwords)
```
`~/.ssh/config` shortcut:
```text
Host myserver
    HostName 203.0.113.10
    User deploy
    IdentityFile ~/.ssh/id_ed25519
```
Now just `ssh myserver`.

### 15.3 Git 🟢

```bash
git init / git clone <url>
git status
git add . && git commit -m "message"
git push / git pull
git switch -c feature        # New branch
git switch main
git merge feature
git log --oneline --graph --all
git diff / git diff --staged
git stash / git stash pop
git restore file             # Discard changes in a file
git reset HEAD~1             # Undo last commit, keep changes
git reset --hard HEAD~1      # ⚠️ Undo and discard
git commit --amend
git tag v1.0.0
gh pr create                 # GitHub CLI (install gh)
```

### 15.4 Version Managers 🔵

```bash
# Node via nvm (see github.com/nvm-sh/nvm for the current install line)
nvm install --lts && nvm use --lts

# Python via pyenv
curl https://pyenv.run | bash
pyenv install 3.12 && pyenv global 3.12

# Or one tool for everything: mise (mise.jdx.dev)
```

### 15.5 Databases 🟡

```bash
# PostgreSQL
sudo apt install postgresql
sudo systemctl enable --now postgresql
sudo -u postgres psql              # \l \c db \dt \d table \q
pg_dump mydb > backup.sql
psql mydb < backup.sql

# MySQL / MariaDB
sudo apt install mariadb-server
sudo mysql_secure_installation
sudo mysql -u root
mysqldump -u root -p mydb > backup.sql

# SQLite
sudo apt install sqlite3
sqlite3 app.db                     # .tables .schema .headers on .mode column .quit

# Redis
sudo apt install redis-server && redis-cli ping
```

### 15.6 Docker 🟡

```bash
# Install: follow docs.docker.com for your distro, or:
sudo apt install docker.io docker-compose-v2      # 🟠 distro version
sudo usermod -aG docker $USER                     # then log out/in

docker run -d -p 8080:80 nginx
docker ps -a
docker images
docker build -t myapp .
docker logs -f <container>
docker exec -it <container> bash
docker compose up -d / docker compose down
docker system prune -a           # Free space (removes unused images!)
```

### 15.7 Professional Everyday Tips

| Task | How | Why |
|---|---|---|
| Screenshot to clipboard → paste in Slack/Teams | `PrtSc` → select → `Ctrl V` | Instant sharing |
| Annotated bug screenshots | `flameshot gui` | Arrows, blur sensitive info |
| Persistent remote sessions | `tmux` (detach `Ctrl b d`, reattach `tmux a`) | Jobs survive SSH disconnects |
| Split terminal | `tmux` or Tilix / Terminator / Konsole split | Watch logs while coding |
| Presenting | DND on + `systemd-inhibit` | No pop-ups or sleeping screen |
| Office file shares | Files → Other Locations → `smb://server/share` | Windows network drives |
| VPN | Settings → Network → VPN (OpenVPN/WireGuard plugins) | Company access |
| Teams/Zoom/Slack | Flatpak or official `.deb`/`.rpm` | Same apps as colleagues |

---

## 16. Server Administration 🔵

```bash
# Hostname & time
sudo hostnamectl set-hostname web01
sudo timedatectl set-timezone Europe/London

# Firewall (🟠 ufw)
sudo ufw allow OpenSSH
sudo ufw allow 80,443/tcp
sudo ufw enable
sudo ufw status verbose

# Firewall (🔵 firewalld)
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all

# Web server
sudo apt install nginx
sudo nginx -t                         # Test config before reload!
sudo systemctl reload nginx
sudo tail -f /var/log/nginx/error.log

# HTTPS certificates (Let's Encrypt)
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d example.com

# Static IP: edit /etc/netplan/*.yaml (🟠 Ubuntu Server) then:
sudo netplan try                      # Auto-reverts if you lose connection
# or with NetworkManager:
nmcli con mod "Wired connection 1" ipv4.addresses 192.168.1.50/24 ipv4.gateway 192.168.1.1 ipv4.dns 1.1.1.1 ipv4.method manual

# Deploy changed files only
rsync -avz --delete ./site/ user@server:/var/www/site/

# SSH tunnel to a remote database
ssh -L 5432:localhost:5432 user@server
```

---

## 17. Security & Privacy

```bash
sudo ufw enable && sudo ufw status       # 🟢 Firewall on (Ubuntu)
sudo apt install unattended-upgrades     # 🟢 🟠 Automatic security updates
sudo dpkg-reconfigure unattended-upgrades
sudo dnf install dnf-automatic           # 🔵 equivalent
sudo apt install fail2ban                # 🔵 Block SSH brute-force attempts
sudo ss -tulpn                           # 🟡 What is listening on the network?
last -a | head                           # 🟡 Recent logins
sudo journalctl -u ssh --since today     # 🔵 SSH login attempts (unit "sshd" on 🔵🟦)
openssl rand -base64 24                  # 🟡 Strong random password
sha256sum download.iso                   # 🟡 Verify downloads
gpg -c secret.txt                        # 🟡 Encrypt a file with a password (decrypt: gpg secret.txt.gpg)
```

**Server SSH hardening 🔵** (`/etc/ssh/sshd_config`, then `sudo systemctl restart ssh`). Test a second session before logging out!
```text
PermitRootLogin no
PasswordAuthentication no
```

**Security checklist 🟢**
- [ ] **Disk encryption (LUKS)** enabled at install ("Encrypt the new installation"): protects data if stolen
- [ ] **Firewall** on (ufw / firewalld)
- [ ] **Automatic security updates** on
- [ ] **Lock screen** on idle + `Super L` habit
- [ ] Password manager: **KeePassXC** or Bitwarden + 2FA everywhere
- [ ] Install software only from official repos, Flathub, or vendor sites
- [ ] **Never** `curl … | sudo bash` from a site you don't trust
- [ ] Regular **Timeshift** snapshots before big upgrades

---

## 18. Automation & Scripts

### 18.1 Aliases & Functions (`~/.bashrc`) 🟡

Edit with `nano ~/.bashrc` (save `Ctrl O`, exit `Ctrl X`), then `source ~/.bashrc`.

```bash
# Navigation
alias ..="cd .."
alias ...="cd ../.."
alias dl="cd ~/Downloads"
alias proj="cd ~/projects"
alias open="xdg-open"

# Listing
alias ll="ls -lah"
alias la="ls -A"

# Packages (🟠 apt version; adapt for dnf/pacman)
alias update="sudo apt update && sudo apt upgrade -y && flatpak update -y"
alias install="sudo apt install"
alias cleanup="sudo apt autoremove -y && sudo apt clean && flatpak uninstall --unused -y"

# Git
alias gs="git status"
alias ga="git add ."
alias gc="git commit -m"
alias gp="git push"
alias gl="git log --oneline --graph --decorate"

# Utilities
alias myip="hostname -I; curl -s ifconfig.me; echo"
alias ports="sudo ss -tulpn"
alias mem="free -h"
alias disk="df -h /"
alias awake="systemd-inhibit --what=idle:sleep sleep infinity"
alias reload="source ~/.bashrc"
alias bat="batcat"; alias fd="fdfind"   # 🟠 Ubuntu package names

# Functions
mkcd() { mkdir -p "$1" && cd "$1"; }
killport() { sudo fuser -k "$1"/tcp; }          # killport 3000
notify() { notify-send "Terminal" "${1:-Done}"; }
extract() {
  case "$1" in
    *.tar.gz|*.tgz) tar -xzf "$1" ;;
    *.tar.xz)       tar -xJf "$1" ;;
    *.tar)          tar -xf "$1" ;;
    *.zip)          unzip "$1" ;;
    *.7z|*.rar)     7z x "$1" ;;
    *.gz)           gunzip "$1" ;;
    *) echo "Unknown format: $1" ;;
  esac
}
```

### 18.2 Shell Scripts

Save as `name.sh`, then `chmod +x name.sh`, and run with `./name.sh`. Put personal scripts in `~/.local/bin` to run them from anywhere.

#### Daily Development Startup 🟡
```bash
#!/usr/bin/env bash
# start-dev.sh: open everything for a coding session
cd ~/projects/myapp || exit 1
code . &
xdg-open "http://localhost:3000" &
gnome-terminal --tab --title="Backend"  -- bash -c "cd backend && npm run dev; exec bash"
gnome-terminal --tab --title="Frontend" -- bash -c "cd frontend && npm start; exec bash"
notify-send "Dev" "Environment ready 🚀"
```
(KDE: replace `gnome-terminal --tab --title=X --` with `konsole --new-tab -e`.)

#### Git Quick Push 🟡
```bash
#!/usr/bin/env bash
read -rp "Commit message: " msg
git pull && git add . && git commit -m "$msg" && git push && echo "✅ Pushed!"
```

#### System Update (any distro) 🟢
```bash
#!/usr/bin/env bash
# update.sh: detect package manager and update everything
set -e
if   command -v apt    >/dev/null; then sudo apt update && sudo apt full-upgrade -y && sudo apt autoremove -y
elif command -v dnf    >/dev/null; then sudo dnf upgrade -y
elif command -v pacman >/dev/null; then sudo pacman -Syu --noconfirm
fi
command -v flatpak >/dev/null && flatpak update -y
command -v snap    >/dev/null && sudo snap refresh
notify-send "System update" "Finished ✅"
```

#### Pomodoro Study Timer 🟢
```bash
#!/usr/bin/env bash
# pomodoro.sh [work_min] [break_min] [rounds]
WORK=${1:-25}; BREAK=${2:-5}; ROUNDS=${3:-4}
for i in $(seq 1 "$ROUNDS"); do
  notify-send "🍅 Pomodoro" "Round $i: focus for $WORK minutes"
  spd-say "Focus time" 2>/dev/null
  systemd-inhibit --what=idle sleep $((WORK*60))
  notify-send "☕ Break" "Take $BREAK minutes"
  spd-say "Break time" 2>/dev/null
  sleep $((BREAK*60))
done
notify-send "🎉 Done" "Session complete. Well done!"
```

#### Weekly Cleanup 🟡
```bash
#!/usr/bin/env bash
echo "🧹 Cleaning..."
sudo apt autoremove -y && sudo apt clean            # 🟠 adapt for your distro
flatpak uninstall --unused -y 2>/dev/null
sudo journalctl --vacuum-time=2weeks
rm -rf ~/.cache/thumbnails/*
echo "Files in Downloads older than 30 days (review before deleting):"
find ~/Downloads -type f -mtime +30 -print
# find ~/Downloads -type f -mtime +30 -delete      # uncomment to delete
df -h / | tail -1
notify-send "Maintenance" "Cleanup finished"
```

#### Backup to USB 🟢
```bash
#!/usr/bin/env bash
DEST="/media/$USER/BACKUP"
[ -d "$DEST" ] || { echo "❌ Plug in the drive labelled BACKUP"; exit 1; }
rsync -av --progress ~/Documents ~/Pictures ~/projects "$DEST/"
echo "✅ Backup complete: $(date)"
```

#### Batch Rename 🔵
```bash
for f in *.jpeg; do mv "$f" "${f%.jpeg}.jpg"; done        # .jpeg → .jpg
for f in *.pdf;  do mv "$f" "Lecture_$f"; done            # add prefix
for f in *\ *;   do mv "$f" "${f// /_}"; done             # spaces → underscores
rename 's/\.JPG$/.jpg/' *.JPG                             # Perl rename (🟠 package "rename")
```
> 💡 GUI: select multiple files in Nautilus → `F2` for batch rename; Dolphin → `F2` too; or **Thunar's** bulk renamer.

### 18.3 Scheduling 🔵

```bash
crontab -e                 # Edit your scheduled jobs
crontab -l                 # List them
# ┌ min ┌ hour ┌ day ┌ month ┌ weekday
#   0     18     *      *       *      /home/you/scripts/backup.sh >> /tmp/backup.log 2>&1
#  */15   *      *      *       *      ~/scripts/check.sh      # every 15 minutes
#   0     9      *      *       1      ~/scripts/weekly.sh     # Mondays 09:00
@reboot ~/scripts/on_boot.sh                                   # at startup
```
Use [crontab.guru](https://crontab.guru) to check schedules. systemd **timers** (`systemctl list-timers`) are the modern alternative and log to `journalctl`.

---

## 19. Troubleshooting

| Problem | Fix | Level |
|---|---|---|
| App frozen | `xkill` (X11) or System Monitor / `htop` → kill; `pkill appname` | 🟢 |
| Whole desktop frozen | `Ctrl Alt F3` → log in → `htop` / `sudo systemctl restart gdm` (GNOME) or `sddm` (KDE) | 🔵 |
| System slow | `htop` → sort by CPU/MEM; `free -h`; `df -h` (full disk slows everything) | 🟢 |
| Disk full | `ncdu /`, `sudo journalctl --vacuum-size=200M`, clean package cache, `docker system prune`, `flatpak uninstall --unused` | 🟡 |
| `Permission denied` | `chmod +x`, `sudo`, or `sudo chown -R $USER:$USER folder` | 🟢 |
| `command not found` | Install it (`apt search` / `dnf provides`), or check `$PATH` / `~/.local/bin` | 🟢 |
| Package manager locked (🟠 "Could not get lock") | Wait for auto-updates to finish; check `ps aux \| grep apt` | 🟡 |
| Broken packages (🟠) | `sudo apt --fix-broken install` then `sudo dpkg --configure -a` | 🟡 |
| Update broke something | **Timeshift** → restore snapshot; or boot an older kernel from GRUB (hold `Shift`/`Esc` at boot) | 🔵 |
| No Wi-Fi | `nmcli radio wifi on`, `rfkill list` / `rfkill unblock wifi`, `lspci -k` (driver?), `sudo systemctl restart NetworkManager` | 🟡 |
| No sound | `pavucontrol` (choose correct output), `systemctl --user restart pipewire wireplumber` | 🟡 |
| Websites won't resolve | `ping 8.8.8.8` (internet OK?) then `resolvectl status`, flush DNS | 🟡 |
| "Port already in use" | `sudo ss -tulpn \| grep :3000` → `kill PID` | 🟡 |
| NVIDIA issues (🟠) | `ubuntu-drivers devices` → `sudo ubuntu-drivers install` | 🔵 |
| Won't boot | GRUB → Advanced options → recovery mode; or live USB → `chroot` repair | 🔵 |
| Need help online | Share `inxi -Fxz` output + exact error message + `journalctl -b -p err` | 🟢 |

---

## 20. Recommended Apps

| App | Category | Why | Install (example) |
|---|---|---|---|
| **Timeshift** | System snapshots | Undo bad updates | `sudo apt install timeshift` |
| **Flameshot** | Screenshots | Annotate, blur, upload | `sudo apt install flameshot` |
| **KeePassXC** | Passwords | Offline, encrypted password manager | `sudo apt install keepassxc` |
| **VS Code / VSCodium** | Code editor | Industry standard | `flatpak install flathub com.visualstudio.code` |
| **Obsidian / Joplin** | Notes | Organised study/work notes | Flathub |
| **Zotero** | Citations | Essays & theses | Flathub |
| **Xournal++** | Handwriting / PDF annotation | Tablet notes, sign PDFs | `sudo apt install xournalpp` |
| **LibreOffice / OnlyOffice** | Office suite | Word/Excel/PowerPoint compatible | Preinstalled / Flathub |
| **VLC / mpv** | Media | Plays anything | `sudo apt install vlc` |
| **GIMP / Krita / Inkscape** | Graphics | Photo editing / drawing / vector | Repos or Flathub |
| **OBS Studio** | Recording/streaming | Lecture & tutorial recording | Flathub |
| **Kdenlive / Shotcut** | Video editing | Free full video editors | Flathub |
| **Extension Manager** (GNOME) | Desktop extensions | Clipboard history, dock tweaks | Flathub |
| **KDE Connect / GSConnect** | Phone integration | Files, clipboard, notifications | Repos / extension |
| **Syncthing** | File sync | Private sync between devices, no cloud | `sudo apt install syncthing` |
| **Tilix / Terminator** | Terminal | Split panes | Repos |
| **btop / ncdu** | Monitoring | System & disk at a glance | Repos |
| **Bottles / Wine** | Run Windows apps | Some Windows-only software | Flathub |

---

## 21. Daily Habits Cheat Sheet

```text
☀️ START OF DAY
  Super                → search & launch apps
  Super PgUp/PgDn      → pick your workspace
  update               → (weekly) your update alias/script

💻 WHILE WORKING
  Alt Tab / Alt `      → switch apps / windows
  Super ← →            → tile windows side-by-side
  PrtSc                → screenshot tool
  Select + middle-click→ instant paste
  Ctrl Shift C/V       → copy/paste in terminal
  Ctrl R               → search command history
  Ctrl H (Files)       → show hidden files

🚶 LEAVING DESK
  Super L              → lock screen

🌙 END OF DAY / WEEK
  Timeshift snapshot / backup script
  df -h                → keep an eye on disk space
```

### Top 15 to Learn First
1. `Super`: search & launch
2. `Ctrl Alt T`: open terminal
3. `Super L`: lock screen
4. `Super ← / →`: tile windows
5. `PrtSc`: screenshots & recording
6. `Ctrl Shift C / V`: terminal copy/paste
7. `Tab` and `Ctrl R`: autocomplete & history search
8. `sudo apt update && sudo apt upgrade` (or your distro's equivalent)
9. `ls -la`, `cd`, `cp`, `mv`, `rm`: file basics
10. `xdg-open .`: GUI from terminal
11. `htop`: see what's slow
12. `df -h` / `ncdu`: disk space
13. `chmod +x` / `sudo`: fix "permission denied"
14. `systemctl status <service>` / `journalctl -xe`: find out what broke
15. **Timeshift**: system restore points

---

## 📚 Useful Resources

- [The Linux Command Line (free book)](https://linuxcommand.org/tlcl.php)
- [Arch Wiki](https://wiki.archlinux.org): the best Linux documentation, useful on any distro
- [Ubuntu Documentation](https://help.ubuntu.com)
- [Fedora Docs](https://docs.fedoraproject.org)
- [explainshell.com](https://explainshell.com): paste a command, see what each part does
- [tldr pages](https://tldr.sh)
- [crontab.guru](https://crontab.guru)
- [Flathub](https://flathub.org)

---

**Made with ❤️ for productive students and professionals**

*Last updated: November 2026. Shortcuts vary by desktop environment and version. Check yours with `echo $XDG_CURRENT_DESKTOP`.*

### Quick Links
- [Back to Top](#-linux-productivity-guide--daily-life-student--professional)
- [Shortcuts](#2-desktop-keyboard-shortcuts-gnome--kde)
- [Package Management](#6-package-management)
- [Students](#14-for-students)
- [Professionals](#15-for-professionals--developers)
- [Scripts](#18-automation--scripts)
