# Developer Handbook: macOS, Windows, Linux and Git/GitHub
 
Welcome! This repository is a one-stop reference for developers. The `main` branch holds guides for **macOS**, **Windows**, **Linux** and **Git/GitHub** in one place, covering everything from first steps to advanced, professional-level work.
 
Whether you are setting up your first development machine or looking for the exact command you need in a real project, you will find it here.
 
## Who this is for
 
| Level | What you will get |
| --- | --- |
| Beginner | Clear explanations of core concepts, installation and the everyday commands you need first |
| Intermediate | Productivity tips, shortcuts, scripting, package managers and fixing common problems |
| Advanced | System internals, automation, performance, security and power-user tools |
| Professional | Team workflows, best practices and the conventions used in real-world projects |
 
## What's inside
 
| Guide | Covers | File |
| --- | --- | --- |
| macOS | Terminal, Homebrew, shell (zsh) setup, shortcuts, file system, developer tools | [macos.md](macos.md) |
| Windows | PowerShell, CMD, WSL, winget and Chocolatey, environment variables, shortcuts | [windows.md](windows.md) |
| Linux | Shell commands, file permissions, package managers, processes, networking, scripting | [linux.md](linux.md) |
| Git and GitHub | Version control from first commit to rebase, pull requests, GitHub Actions and team workflows | [git-github-guide.md](git-github-guide.md) |
 
## How to use this repository
 
1. **Browse online:** open any guide above directly on GitHub.
2. **Keep a local copy:**
 
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
 
3. **Stay up to date:** run `git pull` from inside the folder to get the latest changes.
4. **Find a command fast:** use your browser's search (`Ctrl + F` on Windows and Linux, `Cmd + F` on macOS) inside any guide.
 
## Suggested learning path
 
1. Start with the guide for the operating system you use every day.
2. Move on to **Git and GitHub**, since every developer needs version control.
3. Learn the other operating systems as your projects require, such as Linux for servers and deployment.
4. Come back to the advanced and professional sections as your experience grows.
 
## Contributing
 
Contributions are welcome. To suggest a fix or add a new command:
 
1. Fork this repository.
2. Create a branch: `git switch -c docs/add-linux-networking-tips`
3. Commit your changes: `git commit -m "docs(linux): add networking tips"`
4. Push the branch and open a pull request against `main`.
 
Please keep explanations short and clear, and test every command before adding it.
 
## License
 
Add a license of your choice (for example, MIT) in a `LICENSE` file so others know how they can use this content.
 
---
 
If this handbook helps you, consider giving the repository a star so other developers can find it too.
 
