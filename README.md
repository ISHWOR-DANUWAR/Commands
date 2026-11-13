# 💻 Command Line & Productivity Guides: Windows · macOS · Linux

> **Stop clicking. Start commanding.**
> A practical, beginner-to-advanced reference for the three major operating systems, made for students, developers and professionals who want to work faster and smarter.

![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)

---

## 📚 The Guides

| Guide | What's inside | Best for |
|---|---|---|
| 🪟 **[Windows Productivity Guide](./Windows_Productivity_Guide.md)** | Windows 11 shortcuts, CMD, PowerShell, winget, WSL2, Windows Server, Active Directory, IIS | Most laptops, office & enterprise work, gaming, .NET |
| 🍎 **[macOS Productivity Guide](./Mac_Productivity_Guide.md)** | Mac shortcuts, Finder, Terminal (zsh), Homebrew, `defaults` tweaks, Mac-only commands | Students, designers, iOS/web developers |
| 🐧 **[Linux Productivity Guide](./Linux_Productivity_Guide.md)** | GNOME & KDE shortcuts, Bash, apt/dnf/pacman, systemd, networking, server admin | Servers, cloud, DevOps, cybersecurity, open source |

Every guide covers **daily life**, **student life** and **professional life**. Each command is marked:

- 🟢 **Essential**: learn on day one
- 🟡 **Useful**: saves real time once you know it
- 🔵 **Advanced**: power-user, developer or sysadmin territory

Each entry explains **what it does**, **how to use it**, and **why you need it**.

---

## 🤔 Why Learn Commands at All?

Graphical interfaces are great for discovering things. Commands are great for **getting things done**. Here's why every student and professional should learn them.

### ⚡ 1. Speed
A keyboard shortcut takes a fraction of a second; finding the same option in menus can take ten. One command can do what takes hundreds of clicks:

```bash
# Rename 500 photos, convert them, and shrink them: one line, a few seconds
for f in *.HEIC; do sips -s format jpeg "$f" --out "${f%.*}.jpg"; done
```

Over a year, the minutes saved every day add up to **days** of your life back.

### 🔁 2. Automation
Anything you do twice, you can script once. Daily backups, project setup, cleaning your Downloads folder, a Pomodoro study timer: write it once and let your computer do the boring work forever.

### 🧠 3. Understanding How Computers Really Work
Commands show you what's happening underneath: files, processes, permissions, networks. When something breaks, you'll know *why*, not just that it's broken.

### 🛠️ 4. Troubleshooting Power
Frozen app? Port already in use? No internet? Disk full? Most real fixes happen in the terminal:

```bash
lsof -i :3000          # What's using port 3000?
ping -c 4 google.com   # Is the internet actually working?
df -h                  # Is the disk full?
```

### 💼 5. Career Essential
- **Developers** use Git, package managers and build tools from the command line every day.
- **Cloud & DevOps** (AWS, Azure, Google Cloud, Docker, Kubernetes) are driven by the CLI.
- **Servers** almost never have a graphical interface. Most of the internet runs on Linux servers managed by commands.
- **Cybersecurity, data science and IT support** all depend on terminal skills.

It's one of the most common skills listed in tech job descriptions, and one of the most noticeable when you don't have it.

### 🎓 6. A Student Advantage
- Convert, merge and compress files for assignment uploads in seconds
- Run Python, C, Java and Jupyter for coursework
- Automate study timers, backups and file organisation
- Stand out in internships and group projects

### 🌍 7. Skills That Transfer Everywhere
macOS and Linux share the same Unix roots, so `ls`, `cd`, `grep`, `ssh` and `git` work almost identically on both. Windows has **PowerShell** and **WSL2**, which runs a real Linux environment. Learn the ideas once and use them on any machine, server or cloud.

### 🔒 8. Control & Privacy
Commands let you see exactly what runs on your computer, which ports are open, what's using your resources and what's installed. You can find settings that are hidden from the menus and remove things you don't want.

---

## 🧭 Why All Three Operating Systems?

| | 🪟 Windows | 🍎 macOS | 🐧 Linux |
|---|---|---|---|
| **Where you'll meet it** | Most PCs, offices, schools, gaming | Universities, creative & startup teams | Servers, cloud, Android, supercomputers, Raspberry Pi |
| **Shell** | CMD, PowerShell | zsh (Unix) | bash (Unix) |
| **Install software** | `winget` | `brew` (Homebrew) | `apt` / `dnf` / `pacman` |
| **Strength** | Software compatibility, enterprise tools | Polished, Unix power + great hardware | Free, open, runs almost everything online |
| **Learn it because** | It's on most desktops you'll use | You get a GUI and a full Unix terminal | It powers the internet and your future servers |

You'll probably use **all three** during your studies and career: Windows at work, a Mac at uni or a startup, Linux on every server you deploy to. Being comfortable on all of them makes you **adaptable**, and employers value that.

---

## 🚀 How to Use This Repository

1. **Pick your OS** from the table above.
2. **Start with the 🟢 Essential items**: the "Top 15 to Learn First" list at the end of each guide.
3. **Practise one new shortcut or command a day.** Don't try to memorise everything.
4. **Copy the scripts and aliases** into your own setup and adapt them.
5. **Come back when you need something.** Each guide is a reference, so use `Ctrl F` / `⌘ F` to search it.

> 💡 **Tip:** The single best habit is learning to search your command history (`Ctrl R` in Bash/zsh/PowerShell) and to read help (`man`, `--help`, `Get-Help`, `tldr`).

---

## ⚠️ A Word of Caution

Commands are powerful, and that includes the power to delete things permanently.

- Read a command **before** you run it, especially with `sudo`, `rm`, `del`, `format`, `dd` or `diskpart`.
- Never paste commands from untrusted sources.
- **Back up your work** (Time Machine, File History, Timeshift, or cloud storage).
- When unsure, paste the command into [explainshell.com](https://explainshell.com) or read its `man` page.

---

## 📁 Repository Structure

```text
.
├── README.md                        ← you are here
├── Windows_Productivity_Guide.md    ← Windows 11, Server, CMD, PowerShell
├── Mac_Productivity_Guide.md        ← macOS shortcuts, Terminal, Homebrew
└── Linux_Productivity_Guide.md      ← GNOME/KDE, Bash, apt/dnf/pacman, systemd
```

---

## 🤝 Contributing

Contributions are welcome! If you know a shortcut, command or script that saves you time:

1. Fork this repository
2. Create a branch: `git checkout -b add-new-tip`
3. Add your tip to the right guide, with **what it does, how to use it, why it matters**, and an importance tag 🟢🟡🔵
4. Commit: `git commit -m "Add tip: <short description>"`
5. Push and open a Pull Request

Found a mistake or an outdated command? Please open an **Issue**.

---

## ⭐ Support

If these guides helped you, **give the repository a star ⭐**. It helps other students and developers find it.

---

## 📄 License

These guides are provided as-is for personal and educational use. Feel free to share them with classmates and colleagues.

---

**Made with ❤️ for productive students, developers and professionals.**
*Learn the commands once, use them everywhere.*
