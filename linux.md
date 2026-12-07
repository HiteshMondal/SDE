# Linux Commands & Shell Scripting — Complete Reference

A comprehensive guide to Linux commands and shell scripting: concepts, commands, and real-world examples.

## Table of Contents

- Core Concepts
- Shell & Terminal Basics
- File & Directory Commands
- Permissions & Ownership
- Users, Groups & Access
- SSH
- Searching & Text Processing
- Networking
- Samba (SMB/CIFS File Sharing)
- Kerberos Authentication
- OpenLDAP and Directory Services
- Archives & Compression
- Package Management
- Disks, Filesystems & Storage
- System Monitoring & Resources
- Kernel, Memory & Performance Troubleshooting
- Process Management
- Containers: Namespaces & cgroups
- Scheduling (cron & at)
- Logs, Auditing & Time
- Links (Soft vs Hard)
- Linux Security: SELinux, AppArmor & Hardening
- Encoding, Hashing & Cryptography
- Sending Email from the Linux Terminal
- Shell Scripting Basics
- Advanced Shell Scripting
- I/O Redirection & Pipelines
- Linux Directory Structure
- Linux Boot Process
- systemd Deep Dive
- Practical Shell Script Examples
- Quick Reference Cheatsheet
- Scenario-Based Troubleshooting

## Core Concepts

### What Is a Terminal?

- **Terminal (terminal emulator)**: the window you type into (e.g. GNOME Terminal, iTerm, Windows Terminal)
- **Shell**: the program that reads and runs your commands (bash, zsh, etc.)
- **CLI (Command Line Interface)**: interacting with the OS via typed text instead of clicking (GUI)
- The terminal displays it, the shell interprets and executes it

### Linux = Kernel vs. OS vs. Distro

- **Linux** = just the kernel (created by Linus Torvalds in 1991)
- A **distribution (distro)** = kernel + GNU tools + package manager + desktop, e.g., Ubuntu, Fedora, Debian
- "Linux OS" is really **GNU/Linux** — the GNU userland tools (bash, coreutils, etc.) run on top of the Linux kernel
| Gentoo | Gentoo, Funtoo, Calculate Linux, Pentoo, Redcore | source `ebuild` / `emerge` (Portage) | Source-based, tuned builds, advanced users |
| Arch | Arch, Manjaro, EndeavourOS | `.pkg.tar.zst` / `pacman`, AUR (`makepkg`) | Rolling release, build-from-recipe (AUR) |

### Open Source & Licensing

- Linux is released under the **GPL** (GNU General Public License)
- Source code is free to view, modify, and redistribute
- This is why so many distros exist — anyone can fork and customize it

### Monolithic Kernel vs. Microkernel

- Linux uses a **monolithic kernel** (all core services run in kernel space for performance)
- **Kernel space**: where the kernel runs, has direct hardware access
- **User space**: where normal applications/programs run, isolated for stability/security
- **System calls** are the bridge between the two

### Everything Is a File

One of Linux's core design philosophies: as much as possible is represented and accessed as a file, not just documents and folders.

- Hardware devices → `/dev/sda`, `/dev/null`, `/dev/tty`
- Running process info → `/proc/1234/`
- Kernel/hardware settings → `/sys/`
- Even network sockets and pipes behave like files (can be read/written)

This is why permissions (`chmod`, `chown`) apply almost everywhere, and why redirecting into `/dev/null` "just works" — it's a file like any other, it just happens to discard whatever is written to it.

### File Extensions Don't Matter in Linux

Unlike Windows, Linux doesn't rely on file extensions to determine file type or how to open a file — `.txt`, `.sh`, or no extension at all makes no functional difference to the OS. What makes a file "executable" is its permission bits (`x`), not its name. `file filename` tells you the actual type by inspecting its content, not its name.

### Multi-User, Multitasking Nature

- Linux was designed from the ground up to let multiple users run multiple processes simultaneously
- This is why permissions (owner/group/others) exist at all — a direct consequence of being multi-user

### Case Sensitivity

Unlike Windows, Linux treats uppercase and lowercase as completely different characters everywhere — filenames, commands, and variables.

```bash
touch File.txt file.txt    # creates TWO separate files
cd Documents               # fails if the real folder is "documents"
NAME="Hi"; name="Bye"      # two different variables
```

### POSIX Compliance

POSIX (Portable Operating System Interface) is a set of IEEE standards specifying how Unix-like operating systems should behave (commands, APIs, shell behavior, utilities). The goal is portability — a script written for one POSIX-compliant system should run on another with little or no modification.

### Shells Are Interchangeable

- `bash` (most common default), `sh`/`dash` (POSIX, lighter, faster), `zsh`, `fish`, `ksh`
- Your default shell is set in `/etc/passwd` and can be changed with `chsh`

### Init Systems Beyond systemd

- **SysVinit** (older, sequential scripts in `/etc/init.d`)
- **Upstart** (used briefly by older Ubuntu)
- **systemd** is now the modern standard on most distros, but not universal (some minimal distros still avoid it)

See the systemd Deep Dive section for details on the modern init system.

### Display Server, Desktop Environment and Window Manager (GUI)

A Linux graphical session is a stack of separate, replaceable layers. Each layer can be swapped without changing the others, which is why so many combinations exist.

```text
Applications (GTK / Qt apps, browsers, terminals)
        |
Desktop Environment (panel, file manager, settings, notifications, session manager)
        |
Window Manager (title bars, moving / resizing / stacking windows)
        |
Display Server (X11) or Compositor (Wayland)   <- draws pixels, routes keyboard/mouse
        |
Kernel: DRM/KMS (graphics), evdev (input)
        |
Hardware (GPU, monitor, keyboard, mouse)
```

#### Layer Definitions

| Layer | Role | Examples |
| --- | --- | --- |
| Display server | Owns the screen and input devices, lets apps draw into windows | Xorg (X11), XWayland (X11 apps on Wayland) |
| Compositor | Combines window images into the final frame (shadows, transparency, animations) | Mutter, KWin, Picom (for X11) |
| Window manager (WM) | Decides how windows look and behave: borders, placement, focus, workspaces | Openbox, i3, dwm, Xfwm4, Mutter, KWin |
| Desktop environment (DE) | A full bundle: WM + panel + file manager + settings + login integration + default apps | GNOME, KDE Plasma, Xfce, Cinnamon, MATE, LXQt |
| Display manager | Graphical login screen that starts the session | GDM, SDDM, LightDM |
| Toolkit | Library apps use to draw buttons and menus | GTK, Qt |

> **Desktop environment vs window manager:** a window manager only manages windows. A desktop environment includes a window manager plus everything else you expect from a "desktop" (taskbar, wallpaper, settings app, file manager, volume and network applets). You can run a WM alone (a minimal system) or a DE that contains its own WM.

#### Window Manager Types

| Type | Behavior | Examples |
| --- | --- | --- |
| Stacking (floating) | Windows overlap like papers on a desk | Openbox, Fluxbox, Xfwm4 |
| Tiling | Windows never overlap, the screen is split automatically; keyboard driven | i3, dwm, bspwm, Sway, Hyprland |
| Compositing | Draws windows through a compositor for effects | Mutter, KWin, Picom + any WM |
| Dynamic | Switches between tiling and floating | awesome, xmonad |

#### Common Desktop Environments

| DE | Window manager / compositor | Toolkit | Character |
| --- | --- | --- | --- |
| GNOME | Mutter | GTK | Modern, workflow-focused, Ubuntu default |
| KDE Plasma | KWin | Qt | Highly customizable, feature-rich |
| Xfce | Xfwm4 | GTK | Lightweight, traditional |
| Cinnamon | Muffin | GTK | Traditional layout, Linux Mint |
| MATE | Marco | GTK | GNOME 2 continuation |
| LXQt | Openbox or any | Qt | Very light, old hardware |

#### X11 vs Wayland

| Item | X11 (Xorg) | Wayland |
| --- | --- | --- |
| Age | 1984 protocol, X.Org server | Modern replacement protocol |
| Architecture | Separate X server + WM + compositor | The compositor is the display server (and usually the WM) |
| Security | Any app can read other windows and keystrokes | Apps are isolated from each other |
| Remote display | Built in (`ssh -X`, network transparency) | Not built in (use RDP, VNC, PipeWire-based tools) |
| Screen tearing / HiDPI | Needs workarounds | Better handled |
| Legacy apps | Native | Run through XWayland |

#### Identify What Your Session Uses

```bash
echo $XDG_SESSION_TYPE          # x11 or wayland
echo $XDG_CURRENT_DESKTOP       # GNOME, KDE, XFCE ...
echo $DESKTOP_SESSION
loginctl show-session $(loginctl | awk '/'$USER'/ {print $1; exit}') -p Type
ps -e | grep -E 'Xorg|Xwayland|gnome-shell|plasmashell|kwin|xfce4-session|i3|sway'
wmctrl -m                       # name of the running window manager (X11)
xrandr                          # screens and resolutions (X11)
systemctl status gdm            # display manager (gdm, sddm, lightdm)
systemctl get-default           # graphical.target or multi-user.target
```

#### Servers, Remote Access and Switching

- Servers normally run **headless** (no DE) with `multi-user.target`. A DE costs hundreds of MB of RAM and adds attack surface.
- Start a minimal X session manually with `startx`, which reads `~/.xinitrc`.
- Change the display manager (Debian/Ubuntu): `sudo dpkg-reconfigure gdm3`. Pick the session type from the gear icon on the login screen.
- Remote GUI options: `ssh -X user@host` (X11 forwarding), VNC, xrdp, X2Go (see the thin client section in the Windows guide for the comparison).
- Install a second DE: `sudo apt install kde-plasma-desktop` or `sudo dnf groupinstall "Xfce Desktop"`. Installing several is possible, but they share config files and can conflict.

### Linux Distribution Families

| Family | Examples | Packages | Typical use |
| --- | --- | --- | --- |
| Debian | Debian, Ubuntu, Mint | `.deb` / `apt`, `dpkg` | Servers, cloud images, dev machines |
| Red Hat | RHEL, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux | `.rpm` / `dnf`, `rpm` | Enterprise servers, SELinux by default |
| SUSE | SLES, openSUSE | `.rpm` / `zypper` | Enterprise, SAP |
| Alpine | Alpine | `.apk` / `apk` | Tiny container base images (\~5 MB) |

**Same task, different family — memorize this table, it saves hours on unfamiliar servers:**

| Task | Debian / Ubuntu | RHEL / Fedora / Amazon Linux | Alpine |
| --- | --- | --- | --- |
| Install a package | `apt install` | `dnf install` | `apk add --no-cache` |
| Default firewall front-end | `ufw` | `firewalld` (`firewall-cmd`) | `iptables` / `nftables` |
| Mandatory access control | AppArmor | SELinux | none by default |
| Network config | netplan / NetworkManager | NetworkManager (`nmcli`) | `/etc/network/interfaces` |
| SSH service name | `ssh` | `sshd` | `sshd` |
| Auth log | `/var/log/auth.log` | `/var/log/secure` | `/var/log/messages` |
| `/bin/sh` is | `dash` | `bash` | BusyBox `ash` |
| Default cloud login user | `ubuntu` | `ec2-user` / `azureuser` | `alpine` |

#### Alpine Gotchas (You Will Meet These in Docker)

- Uses **musl libc** instead of glibc, and **BusyBox** instead of GNU coreutils, so some flags differ (`date -d`, `sed -i`, `grep -P` may be missing).
- A glibc-compiled binary may fail with `not found` even though the file exists. The missing piece is the dynamic loader. Use a glibc image (`debian-slim`) or build against musl.
- Scripts need `#!/bin/sh` (or `apk add bash`). Bashisms break.

#### Release Models

> **LTS** (Ubuntu LTS every 2 years, 5 years of standard support) for servers; **rolling** (Arch) for desktops; **stream/point** releases (RHEL-family) for enterprise. Pick the distro your cloud provider's images and your team's runbooks already support.

#### Source-Based Distributions and the Portage Package Manager

A **source-based distribution** downloads source code and compiles it on your own machine. Compiler flags, CPU features, and optional features are chosen by you, and the package manager tracks and removes what it built. The main example is **Gentoo Linux**, whose package manager is **Portage** (the command is `emerge`).

| Distribution | Build-from-source mechanism |
| --- | --- |
| **Gentoo** | **Portage** with `ebuild` recipes and USE flags (the reference answer) |
| Funtoo, Calculate Linux, Pentoo, Redcore | Gentoo-derived, use Portage |
| Chromium OS / ChromeOS | Built with a Portage-based SDK |
| Sabayon | Gentoo-based, discontinued |
| Arch Linux | `makepkg` + `PKGBUILD` (ABS, AUR) builds packages from source, but the base system is binary |
| Slackware | `SlackBuilds` scripts, base system is binary |
| Linux From Scratch (LFS) | Manual build of everything, learning project |
| Source Mage | `sorcery` compiles all spells from source |
| CRUX | `ports` system, BSD-style |
| Void Linux | `xbps-src` for custom builds |
| NixOS | Nix builds from source with binary cache |

> Portage was modeled on the BSD **ports** tree. **Gentoo Prefix** runs Portage inside a directory on other operating systems (macOS, other Linux).

##### How Portage Works

| Concept | Meaning |
| --- | --- |
| Ebuild | Recipe file (`name-version.ebuild`) listing source URL, dependencies, and build phases (`src_prepare`, `src_configure`, `src_compile`, `src_install`) |
| Repository (ebuild tree) | Collection of ebuilds, default `/var/db/repos/gentoo`, synced from Gentoo mirrors |
| USE flags | Switches that enable or disable optional features at compile time (`gtk`, `ssl`, `-systemd`) |
| Keywords | Stability level per architecture: `amd64` = stable, `~amd64` = testing |
| Slots | Several versions of one package installed side by side |
| World file | `/var/lib/portage/world`, the packages you explicitly asked for |
| Profile | Preset of USE flags and defaults (`eselect profile list`) |
| Overlay | Third-party repository (`eselect repository enable <name>`) |
| Stage3 tarball | Minimal base system extracted during installation |

##### Portage Configuration Files

| File or directory | Purpose |
| --- | --- |
| `/etc/portage/make.conf` | Global settings: `COMMON_FLAGS`, `MAKEOPTS="-j8"`, `USE`, `VIDEO_CARDS`, `ACCEPT_LICENSE` |
| `/etc/portage/package.use/` | Per-package USE flags |
| `/etc/portage/package.accept_keywords/` | Allow testing (`~amd64`) versions of specific packages |
| `/etc/portage/package.mask/` and `package.unmask/` | Block or allow specific versions |
| `/etc/portage/package.license/` | Accept a license for one package |
| `/var/cache/distfiles/` | Downloaded source tarballs |
| `/var/db/pkg/` | Database of installed packages |

##### Everyday Portage Commands

```bash
sudo emerge --sync                              # update the ebuild tree (or: emerge-webrsync)
sudo emerge --ask --verbose app-editors/vim     # install (--ask shows plan first, -av short form)
sudo emerge -pv app-editors/vim                 # pretend: show what would be built and which USE flags
sudo emerge --ask --verbose --update --deep --newuse @world    # update the whole system (-avuDN @world)
sudo emerge --ask --depclean                    # remove packages no longer needed
sudo emerge --ask --unmerge app-editors/vim     # uninstall (-C)
sudo emerge --search firefox                    # search (or use eix)
sudo revdep-rebuild                             # rebuild packages broken by library updates
sudo dispatch-conf                              # merge updated config files safely (or etc-update)
equery uses app-editors/vim                     # show a package's USE flags (gentoolkit)
equery files vim                                # files installed by a package
eselect profile list                            # choose a system profile
```

| Task | Debian/Ubuntu | RHEL/Fedora | Gentoo (Portage) |
| --- | --- | --- | --- |
| Refresh package data | `apt update` | `dnf makecache` | `emerge --sync` |
| Install | `apt install x` | `dnf install x` | `emerge --ask x` |
| Update everything | `apt upgrade` | `dnf upgrade` | `emerge -avuDN @world` |
| Remove | `apt remove x` | `dnf remove x` | `emerge --ask --unmerge x` |
| Remove unused deps | `apt autoremove` | `dnf autoremove` | `emerge --ask --depclean` |
| Search | `apt search x` | `dnf search x` | `emerge -s x` / `eix x` |

##### Trade-Offs

- **Advantages:** features chosen per package (smaller attack surface, no unwanted dependencies), CPU-tuned builds, strong control, deep learning value.
- **Disadvantages:** long compile times for large packages (Firefox, LLVM, Chromium), more maintenance, build failures after updates.
- **Mitigations:** `-bin` packages (such as `firefox-bin`), Gentoo's official binary package host (`emerge --getbinpkg`), `ccache`, `distcc`, `MAKEOPTS` set to your core count.
- **Init system:** Gentoo uses OpenRC by default, with systemd available as an option.
- **Installation:** done by hand through the Gentoo Handbook (partitioning, stage3, chroot, kernel).

See also **Installing .tar.gz Archives → Source Code Tarball** under Package Management for the manual `./configure && make && make install` workflow that Portage automates and tracks.

## Shell & Terminal Basics

### Arguments vs Options/Flags

```text
command [options] [arguments]

cp -r myfolder backup/
     |  |         |
     |  |         +-- arguments: what the command acts on (source, destination)
     |  +------------ argument
     +--------------- option/flag: modifies HOW the command behaves
# single-dash flags can be combined like ls -la = ls -l -a
# Double-dash flags are always spelled out (--help, --verbose) and can't be combined
```

### Reading the Prompt

The shell prompt itself tells you who you are:

```text
hitesh@server:~$    # ends in $ -> normal user
root@server:~#      # ends in # -> root (superuser)
```

Always double-check for that `#` before running anything destructive — it means every command runs with full system privileges.

### Navigating the Filesystem

```bash
pwd              # print current directory
cd               # no argument -> takes you straight to home directory (same as cd ~)
cd /path/to/dir  # absolute path
cd ~             # go to home directory
cd -             # go to previous directory
cd ./-           # View dashed filename "-"
cd .             # Current Directory
cd ..            # Parent Directory or the directory immediately above the current one
whoami           # print current logged-in username
clear            # clear the terminal screen
exit             # close the current shell session
```

#### pwd vs dirs — Current Directory vs Directory Stack

|  | `pwd` | `dirs` |
| --- | --- | --- |
| Shows | The current directory only | The **directory stack** (a list built with `pushd`/`popd`) |
| Output | One absolute path | Several paths, home shown as `~`, leftmost = current directory |
| Availability | Everywhere (builtin and `/bin/pwd`) | Bash/zsh builtin only (not in `sh`/`dash`) |

```bash
pwd                  # /home/hitesh
pushd /var/log       # go there AND push it on the stack; prints: /var/log ~
pushd /etc           # prints: /etc /var/log ~
dirs                 # /etc /var/log ~      (leftmost is where you are now)
dirs -v              # numbered, one per line: 0 /etc  1 /var/log  2 ~
dirs -l              # long form, no ~ shortening
dirs -c              # clear the stack

pushd                # no argument: swap the top two entries
popd                 # drop the top entry and cd to the new top
popd +1              # remove entry number 1 without changing directory
```

> `cd -` remembers only **one** previous directory. The stack remembers as many as you push. Plain `cd` replaces the top entry of the stack instead of adding one.

`pwd` also has two modes for symlinks:

```bash
ln -s /var/log ~/logs
cd ~/logs
pwd          # /home/hitesh/logs   (-L, default: the path you typed, symlink kept)
pwd -P       # /var/log            (-P: physical path, symlinks resolved)
```

### Absolute vs Relative Paths

```bash
cd /home/hitesh/projects   # absolute - works from anywhere
cd projects                # relative - only works if you're already in /home/hitesh
```

- **Absolute path**: starts from root (`/`), always points to the same location, e.g. `/home/hitesh/projects/app.sh`
- **Relative path**: starts from your current directory (`pwd`), e.g. `./app.sh` or `../projects/app.sh`

### Chaining Commands

```bash
cmd1 ; cmd2         # Run cmd1, then cmd2 regardless of whether cmd1 succeeded
cmd1 && cmd2        # Run cmd2 ONLY IF cmd1 succeeded (exit status 0)
cmd1 || cmd2        # Run cmd2 ONLY IF cmd1 failed (non-zero exit status)

mkdir backup && cd backup          # cd only runs if mkdir succeeded
ping -c 1 google.com || echo "No internet"
apt update && apt upgrade && apt autoremove   # chain multiple steps, stop if any fails
```

**Why this works — conceptually:** every command returns an exit status (`$?`) of `0` (success) or non-zero (failure). `&&` and `||` are short-circuit operators that check that status:

| Left command | Operator | Right command runs? |
| --- | --- | --- |
| Succeeds (0) | `&&` | Yes |
| Fails (non-zero) | `&&` | No |
| Succeeds (0) | `\|\|` | No |
| Fails (non-zero) | `\|\|` | Yes |

### echo and printf — Printing Text

```bash
echo Hello                  # Hello
echo "Hello World"          # Hello World
echo 'Hello World'          # Hello World (same, no expansion happening here anyway)
echo $USER                  # prints current username
echo "User: $USER"          # User: hitesh

echo -n "No newline"        # suppresses trailing newline
echo -e "Line1\nLine2\tTabbed"   # -e enables \n, \t escape sequences
echo "Line1\nLine2"         # without -e, \n prints literally (not a real newline)
```

> `echo` is the most-used command in shell scripts — for printing messages, debugging variable values, and building strings.

`printf` gives more control than `echo`: it adds no automatic newline and supports formatted output like C's `printf`.

```bash
printf "Hello\n"                # no automatic newline, so add \n yourself
printf "%s is %d\n" "age" 25    # formatted output like C's printf
printf "%-10s|%5d\n" "name" 42  # column alignment
```

### Quoting Rules

- `'single quotes'` → literal, no variable expansion
- `"double quotes"` → allows `$variable` expansion
- `` `backticks` `` / `$(command)` → command substitution
- `echo $var` can break with spaces/globbing but `echo "$var"` doesn't

```bash
name=`whoami`     # Old style — harder to nest, avoid in new scripts
name=$(whoami)    # Preferred — nests cleanly, more readable
```

### Wildcards / Globbing

Globbing lets the shell (not the command) expand patterns into matching filenames before the command runs. `ls *.txt` doesn't ask `ls` to interpret `*` — bash expands `*.txt` into actual filenames first, and `ls` just receives a plain list.

| Pattern | Meaning | Example match |
| --- | --- | --- |
| `*` | Zero or more of any character | `*.log` → `app.log`, `error.log` |
| `?` | Exactly one character | `file?.txt` → `file1.txt`, not `file10.txt` |
| `[abc]` | One character from the set | `file[123].txt` → `file1.txt`, `file2.txt`, `file3.txt` |
| `[a-z]` | One character in a range | `[A-Z]*` → files starting with uppercase |
| `[!abc]` / `[^abc]` | One character NOT in the set | `file[!1].txt` → anything except `file1.txt` |
| `{a,b,c}` | Brace expansion (bash-specific) | `file.{txt,log}` → `file.txt file.log` |

```bash
ls *.sh                  # all shell scripts
cp report{,.bak}         # brace expansion: expands to  cp report report.bak
```

Pattern examples used with other commands: `rm backup_*.tar.gz` (see the rm section) and `mv file?.txt archive/` (see the mv section).

#### nullglob

If a wildcard (`*`, `*.txt`, etc.) doesn't match any file, Bash normally keeps the wildcard as it is.

```bash
echo *.txt               # Without nullglob output: *.txt
shopt -s nullglob
echo *.txt               # output: (nothing)
```

> **Gotcha:** if no file matches the pattern, bash (by default) passes the literal pattern string to the command instead of an empty list — e.g. `ls *.xyz` with no `.xyz` files prints `ls: cannot access '*.xyz'`.
>
> **Globbing is not regex.** `*` in globbing means "anything," but in regex `*` means "zero or more of the previous character." `grep` uses regex; `ls`/`rm`/`cp` use globbing.

### Getting Help

```bash
man ls              # full manual page: description, all options, examples
man -k copy         # search man page descriptions for "copy" (like apropos)
apropos copy        # same as `man -k copy` — search man page descriptions by keyword
ls --help           # short built-in usage summary (most GNU commands support this)
whatis ls           # one-line description only
bash --version       # Check installed version of a program (works for most: git --version, python3 --version, curl --version)
info ls             # some tools have more detailed "info" documentation (GNU-specific)
```

Navigating man pages: `Space`/`f` page down · `b` page up · `/searchterm` search inside the page, `n` next match · `q` quit

> Rule of thumb: `--help` for a quick reminder of flags you half-remember; `man` when you need real depth (exit codes, edge cases, "SEE ALSO" section).

### which / whereis / type

These all answer "where does this command actually come from?" — but answer slightly different questions.

```bash
which python3
# /usr/bin/python3
# -> Searches your $PATH and shows the exact executable that would run

whereis python3
# python3: /usr/bin/python3 /usr/lib/python3.10 /usr/share/man/man1/python3.1.gz
# -> Shows binary + source + man page locations (broader search, not just $PATH)

type cd
# cd is a shell builtin
# -> Tells you HOW the command resolves: builtin, alias, function, or file

type -a python    # shows ALL matches (alias, function, AND binary) if there are multiple

command -v python3    # POSIX-portable way to check if a command exists (scriptable, unlike `which`)
```

Why this matters:

- If you have two versions of a command installed, `which` tells you which one will actually execute
- `type` catches things `which` misses — e.g. if `ll` is an alias, `which ll` might say "not found" while `type ll` shows the alias definition
- Useful for debugging "command not found" or "wrong version is running" issues, especially with `$PATH` problems

### date and cal — Date, Time and Calendar

```bash
date                          # Sat Aug 15 10:30:00 IST 2026
date +%Y-%m-%d                # 2026-08-15
date +%H:%M:%S                # 10:30:00
date +"%A, %d %B %Y"          # Saturday, 15 August 2026
date -d "3 days ago"          # date 3 days in the past (GNU date)
date -d "next monday"         # upcoming Monday's date
```

| Format | Meaning |
| --- | --- |
| `%Y` | 4-digit year |
| `%m` | Month (01-12) |
| `%d` | Day (01-31) |
| `%H:%M:%S` | Hour:Minute:Second (24h) |
| `%A` | Full weekday name |

```bash
cal                # current month
cal 2026            # whole year
cal 8 2026          # August 2026
```

### alias — Shortcuts for Frequently Used Commands

An alias maps a short word to a longer command string, expanded by the shell before execution.

```bash
alias ll='ls -la'
alias gs='git status'
alias ..='cd ..'
alias ...='cd ../..'
alias rm='rm -i'          # safer rm - always confirms before deleting
```

Checking and removing aliases:

```bash
alias             # list all currently defined aliases
alias ll          # show what "ll" expands to
unalias ll        # remove it for this session
```

> Aliases defined on the command line only last for the current terminal session. To make them permanent, add them to `~/.bashrc` and reload with `source ~/.bashrc`.
>
> **Limitation:** aliases are simple text substitution — no positional logic or conditionals. For that, write a function instead:

```bash
mkcd() { mkdir -p "$1" && cd "$1"; }   # a function, not an alias
```

### Command History

Bash keeps a record of commands you've run, stored in `~/.bash_history` (written when the shell exits).

```bash
history              # list all commands with numbers
history 20           # last 20 commands only
history -c           # clear history for this session
history | grep cat           # entries containing "cat"
history | grep -i "cat"      # case-insensitive search
```

#### History Shortcuts

| Shortcut | Effect |
| --- | --- |
| `!!` | Repeat the last command |
| `!n` | Repeat command number `n` from `history` |
| `!string` | Repeat the last command starting with `string` |
| `!string:p` | Print the command without running it (preview) |
| `Ctrl+R` | Reverse search — type part of a past command, fuzzy-matches as you type |
| `↑` / `↓` | Step backward/forward through history one at a time |
| `!$` | Last argument of the previous command |
| `!*` | All arguments of the previous command |

Practical examples:

```bash
sudo !!                       # re-run last command, but with sudo (classic fix for "permission denied")
mkdir new_project && cd !$    # cd into "new_project" using !$ instead of retyping it
```

**Ctrl+R workflow:** press `Ctrl+R` → type a fragment (e.g. `docker`) → bash shows the most recent match → press `Ctrl+R` again to cycle older matches, `Enter` to run, or `→`/`Esc` to edit before running.

#### Bash History Configuration

Bash provides environment variables that control how command history is stored and handled.

```bash
HISTCONTROL=ignoredups:ignorespace
HISTFILE=/root/.bash_history
HISTFILESIZE=2000
HISTSIZE=1000
```

**`HISTCONTROL`** controls how Bash handles commands before adding them to history.

```bash
HISTCONTROL=ignoredups                  # prevents consecutive duplicate commands from being stored
HISTCONTROL=ignorespace                 # prevents commands that begin with a space from being saved
HISTCONTROL=ignoredups:ignorespace      # both together
```

Example:

```bash
echo hello
 echo secret-command
```

The second command begins with a space, so with `ignorespace` enabled, it is not saved to history.

> `ignorespace` is not a security mechanism. A command typed with a leading space may still appear through other logging or auditing mechanisms.

**`HISTFILE`** specifies the file used to save Bash command history.

```bash
echo "$HISTFILE"
HISTFILE=/root/.bash_history    # typical value for the root account
HISTFILE=~/.bash_history        # commonly, for a normal user
```

**`HISTSIZE`** controls how many commands Bash keeps in the current shell's in-memory history list (e.g. `HISTSIZE=1000`).

**`HISTFILESIZE`** controls how many history lines are retained in the history file when Bash writes history to disk (e.g. `HISTFILESIZE=2000`). This can be different from `HISTSIZE`.

```text
HISTSIZE      → commands remembered by the current shell
HISTFILESIZE  → lines retained in the history file
```

Check your current history settings and search the Bash configuration file for history-related settings:

```bash
echo "$HISTCONTROL"
echo "$HISTFILE"
echo "$HISTSIZE"
echo "$HISTFILESIZE"
grep -i "hist" ~/.bashrc
```

> These variables can be set for the current shell by assigning them directly. To make them persistent for future interactive Bash sessions, place the desired settings in the appropriate Bash startup configuration, commonly `~/.bashrc`. Use `~/.bashrc` rather than `.bashrc` when you want to explicitly refer to the Bash configuration file in your home directory.

### Terminal Control Shortcuts and Tab Completion

```text
Ctrl+C  -> interrupt/kill current running command
Ctrl+D  -> send EOF, exits shell or logs out if line is empty
Ctrl+L  -> clear the terminal screen (same as `clear`)
Ctrl+A  -> jump cursor to start of line
Ctrl+E  -> jump cursor to end of line
Ctrl+Shift+C  -> copy (in most Linux terminals)
Ctrl+Shift+V  -> paste
(Ctrl+C / Ctrl+V are NOT copy-paste in the terminal — Ctrl+C interrupts a running command)

cd Doc<Tab>          # completes to "cd Documents/" if it's the only match
cat my_lo<Tab>       # completes filenames as you type
ls -<Tab><Tab>       # press Tab twice to see ALL available options for a command
```

### Environment Variables and export

`export` creates an environment variable and makes it available to programs started by the current shell. By default, a variable is only available in the current shell; `export` makes it available to any child processes/subshells.

```bash
export NAME="Hitesh"
export PATH="$PATH:/opt/myapp/bin"
export TERM=linux
```

#### Shell Variable vs Environment Variable

| Type | Scope | Set With | Visible To |
| --- | --- | --- | --- |
| Shell variable | Current shell only | `var=value` | Only the shell it was defined in |
| Environment variable | Current shell + all child processes | `export var=value` | The shell AND any program/script it launches |

> Interview one-liner: *Every environment variable is a shell variable, but not every shell variable is an environment variable — `export` is what promotes one to the other.*

```bash
# Shell variable (local to this shell only)
name="Hitesh"
bash -c 'echo $name'    # prints nothing - child shell can't see it

# Environment variable (passed to child processes)
export name="Hitesh"
bash -c 'echo $name'    # prints "Hitesh"

# View all environment variables
env
printenv

# Export inline for a single command
MY_VAR=test command
```

#### The PATH Variable

`$PATH` is a colon-separated list of directories the shell searches for commands.

```bash
echo $PATH    # /usr/local/bin:/usr/bin:/bin

# Add a new directory to PATH (append):
export PATH=$PATH:/home/hitesh/scripts
# Now scripts in that folder can run without ./ or full path
```

**Interview Q&A — Two commands with the same name in different `$PATH` directories:** The shell searches `$PATH` directories **in order, left to right**, and runs the **first match** it finds. `which command` or `type command` tells you exactly which one will execute. This is also why prepending vs appending to `$PATH` matters:

```bash
export PATH="/custom/bin:$PATH"   # custom/bin checked FIRST (takes priority)
export PATH="$PATH:/custom/bin"   # custom/bin checked LAST (fallback only)
```

### Shell Startup Files: .bashrc vs .bash\_profile vs .profile

The main difference is *when* they are executed, depending on login shell vs. interactive non-login shell.

| Shell Type | When It Happens | Startup File Read | Examples | Typical Use Cases |
| --- | --- | --- | --- | --- |
| Login shell | Logging into a system for the first time | `.bash_profile` (or `.bash_login`, or `.profile` if neither exists) | SSH login, TTY login (`Ctrl+Alt+F3`), `su - user`, `sudo -i`, macOS Terminal (default) | Set environment variables (`PATH`, `JAVA_HOME`, `EDITOR`, `LANG`), then source `.bashrc` |
| Interactive non-login shell | Every new interactive Bash session after login | `.bashrc` | New Terminal window/tab, VS Code integrated terminal, GNOME Terminal, Konsole, running `bash` | Aliases, prompt (`PS1`), shell options (`shopt`), history settings, functions, tab completion |
| Non-interactive shell | Bash executes a script without user interaction | None (unless `BASH_ENV` is set) | `./script.sh`, `bash script.sh`, CI/CD pipelines, cron jobs | Scripts should define everything they need themselves |

| File | Executed When | Shell Specific | Common Contents | Should Contain |
| --- | --- | --- | --- | --- |
| `.bashrc` | Every interactive non-login Bash shell | Bash only | Aliases, functions, prompt, history settings, shell options, completion | Interactive customizations wanted in every terminal |
| `.bash_profile` | Login Bash shell only | Bash only | Environment variables, startup commands, login-specific init | `export` statements + sourcing `.bashrc` |
| `.profile` | Login shell if `.bash_profile`/`.bash_login` don't exist | POSIX-compliant shells (`sh`, `dash`, `bash`, `ksh`, etc.) | Generic environment variables, shell-independent settings | Portable login configuration |

```bash
# Typical flow when you SSH into a server:
# 1. Login shell starts -> reads ~/.bash_profile
# 2. ~/.bash_profile usually contains:
if [ -f ~/.bashrc ]; then
    source ~/.bashrc      # -> manually pulls in .bashrc too
fi
```

Common convention: put actual settings (aliases, `$PATH`, prompt, functions) in `.bashrc`; make `.bash_profile` just a redirect that sources `.bashrc`. `.profile` is the shell-agnostic fallback used by `sh`.

```bash
# Put permanent aliases, PATH changes, and prompt tweaks here:
nano ~/.bashrc

# Then reload without restarting the terminal:
source ~/.bashrc

# Quick way to check which one actually ran:
echo "bashrc loaded" >> ~/.bashrc
echo "bash_profile loaded" >> ~/.bash_profile
# open a new terminal and see which message(s) print
```

### stty — Control Terminal Settings

`stty` is used to display or modify terminal line settings and terminal characteristics.

```bash
stty size              # Show terminal rows and columns
stty rows 5            # Set terminal height to 5 rows
stty columns 80        # Set terminal width to 80 columns
stty -a                # Show all current terminal settings
```

### Getting Unstuck

When a command or program seems frozen or you're dropped into an unfamiliar screen:

| Situation | Fix |
| --- | --- |
| Stuck inside less, man, or git log | Press q to quit |
| Command running forever / frozen terminal | Ctrl+C to interrupt/kill it |
| Accidentally paused a program | Ctrl+Z to suspend, then fg to resume it |
| Typed cat with no file, terminal waiting | Ctrl+D to send EOF and exit |
| Stuck inside vi/vim | Press Esc then type :q! and Enter |
| Terminal looks garbled/broken | Type reset and press Enter |

Rule of thumb: `q` for pagers/viewers, `Ctrl+C` for running commands, `Ctrl+D` for input prompts.

### screen / tmux — Persistent Terminal Sessions

Unlike `nohup`, these let you fully detach and reattach to a *live interactive* session later — essential when SSH connections drop.

```bash
# tmux (modern, more common)
tmux new -s mysession       # start a named session
tmux ls                     # list sessions
tmux attach -t mysession    # reattach
tmux kill-session -t mysession

# Inside tmux: Ctrl+B then D  -> detach (session keeps running)

# screen (older, still on many servers)
screen -S mysession         # start named session
screen -ls                  # list sessions
screen -r mysession         # reattach

# Inside screen: Ctrl+A then D  -> detach
```

> Interview one-liner: `nohup cmd &` survives logout but you can't reattach to interact with it; `tmux`/`screen` give you a persistent *interactive* session you can detach and reattach to.

## File & Directory Commands

### ls — List Files and Directories

```bash
ls [OPTIONS] [FILE/DIRECTORY]
```

| Command | Description |
| --- | --- |
| `ls` | Lists files in current directory (names only) |
| `ls -l` | Long listing format — permissions, ownership, size, modified time |
| `ls -a` | Shows all files including hidden ones (files starting with `.`) |
| `ls -la` / `ls -lah` | Combines long format + hidden files (+ human-readable sizes) |
| `ls -lh` | Long format with human-readable file sizes (KB, MB, GB) |
| `ls -lt` | Long format sorted by modification time (newest first) |
| `ls -R` | Recursively lists all files in subdirectories too |

Example output of `ls -l`:

```bash
$ ls -l
-rwxr-xr-- 1 hitesh devops 4096 Jun 10 09:30 script.sh
drwxr-xr-x 2 hitesh devops 4096 Jun 09 14:00 projects
```

Reading the columns left to right:

1. `-rwxr-xr--` → File type + permissions
2. `1` → Number of hard links
3. `hitesh` → Owner name
4. `devops` → Group name
5. `4096` → File size in bytes
6. `Jun 10 09:30` → Last modification timestamp
7. `script.sh` → File name

```bash
$ ls -a
.  ..  .bashrc  .profile  script.sh  projects
```

`.bashrc` and `.profile` are hidden config files — they start with a dot (`.`).

**Interview Q&A**

- *Difference between `ls` and `ls -l`?* `ls` only shows names. `ls -l` shows detailed information.
- *What does `ls -a` show?* Hidden files starting with `.`.

> **Color cheat sheet (default terminal colors):** blue = directory · green = executable file · white/default = regular file · cyan = symbolic link · red = archive (.tar, .zip) · yellow/black-on-yellow = device file.

### tree — Visualize Directory Structure

```bash
tree                    # Show folder structure as a tree (may need: apt install tree)
tree -L 2               # Limit depth to 2 levels
tree -a                 # Include hidden files
tree -d                 # Directories only, no files
```

### Filenames with Spaces

Linux allows spaces in filenames, but the shell treats spaces as argument separators — so unquoted filenames with spaces get split incorrectly.

```bash
touch "my file.txt"      # creates one file: "my file.txt"

cd my file                # ERROR: shell thinks these are two arguments ("my" and "file")
cd "my file"               # correct
cd my\ file                 # also correct (escaped space)

rm my file.txt              # DANGEROUS: tries to remove two files "my" and "file.txt"
rm "my file.txt"             # correct
```

### cat — View / Access Files

```bash
cat -- "--spaces in this filename--"   # View file --spaces in this filename--
cat ./-file07                          # View file -file07 (without "./" it errors)
cat notes.txt                          # Display file
cat > file.txt                         # Create file: type content, then Ctrl+D
cat file1 file2 > combined.txt         # Merge files
cat -n file.txt                        # Number lines
```

> *cat vs less?* `cat` prints everything. `less` shows one page at a time.

### less and more — Page Through Files

```bash
less server.log
```

Navigation in `less`: `Up`/`Down` arrows, `Space`/`Page Down`, `Page Up`, `/` search, `q` quit.

> Why use `less`? Large log files — doesn't load the whole file into memory.

`more` is a pager that displays text one screen at a time.

```bash
more filename.txt
```

Useful keyboard commands in `more`:

| Key | Action |
| --- | --- |
| `Space` | Next page |
| `Enter` | Next line |
| `b` | Previous page (on supported versions) |
| `q` | Quit |
| `v` | Open the current file in an editor |

| Feature | `more` | `less` |
| --- | --- | --- |
| Page through files | Yes | Yes |
| Search | Limited | Yes |
| Move backward | Limited/version-dependent | Yes |
| Large log files | Yes | Yes |
| Common modern choice | Less common | `less` |

### Text Editors

#### nano

> New to the terminal? Start with `nano` — it's simpler and shows shortcuts on-screen. Learn `vi`/`vim` once you're comfortable, since it's the editor guaranteed to exist on every server.

| Shortcut | Action |
| --- | --- |
| `Ctrl+O` | Save (Write Out) — press Enter to confirm filename |
| `Ctrl+X` | Exit |
| `Ctrl+K` | Cut current line |
| `Ctrl+U` | Paste |
| `Ctrl+W` | Search |
| `Ctrl+G` | Help menu |

#### vi / vim

```bash
vi filename        # open file (or create if it doesn't exist)
```

Modes: **Normal** (default — navigate, delete, copy) · **Insert** (type text, press `i`) · **Command** (save/quit, press `:`)

```text
i          # enter insert mode
Esc        # back to normal mode
:w         # save
:q         # quit
:wq        # save and quit
:q!        # quit without saving
dd         # delete current line
yy         # copy (yank) current line
p          # paste
/text      # search for "text"
```

#### emacs

`emacs` is a powerful text editor that can be used in the terminal or with a graphical interface. It can create, edit, search, and save files.

```bash
emacs file.txt              # Open or create a file
emacs -nw file.txt           # Open Emacs inside the terminal
emacs -Q                    # Start without loading personal configuration
```

| Shortcut | Action |
| --- | --- |
| `Ctrl+X`, then `Ctrl+S` | Save file |
| `Ctrl+X`, then `Ctrl+C` | Exit Emacs |
| `Ctrl+X`, then `Ctrl+F` | Open a file |
| `Ctrl+K` | Cut text from cursor to end of line |
| `Ctrl+Y` | Paste (yank) text |
| `Ctrl+S` | Search forward |
| `Ctrl+G` | Cancel the current command |

Install Emacs on Ubuntu/Debian:

```bash
sudo apt update
sudo apt install emacs
```

> Unlike `nano`, Emacs uses key combinations and has a more extensive editing and customization environment. In terminal mode, `Ctrl+X` and `Ctrl+C` are pressed sequentially, not simultaneously.

### diff — Compare Files

`diff` compares two files and shows the differences between them. It is commonly used to compare configuration files, source code, backups, or old and new versions of a file.

```bash
diff file1.txt file2.txt
diff old.conf new.conf
```

By default, `diff` displays the differences in a compact format.

#### Useful Options

```bash
diff -u old.conf new.conf       # Unified format — easier for humans to read
diff -c old.conf new.conf       # Context format
diff -q old.conf new.conf       # Only report whether files differ
diff -i old.conf new.conf       # Ignore case differences
diff -w old.conf new.conf       # Ignore whitespace differences
diff -r dir1 dir2               # Compare directories recursively
```

#### Unified Diff Format

```bash
diff -u old.txt new.txt
```

Typical output:

```text
--- old.txt
+++ new.txt
@@
-Hello
+Hello Linux
```

Meaning:

```text
-   # Line exists in the first file but not the second
+   # Line exists in the second file but not the first
```

#### Compare Sorted Data and Check Whether Files Are Identical

`diff` can also compare command output, without creating temporary files:

```bash
diff <(sort file1.txt) <(sort file2.txt)
```

Check whether two files are identical:

```bash
diff -q file1.txt file2.txt
# Files file1.txt and file2.txt differ
```

> `diff` compares contents. It does not merge the files or modify either input file.

### cp — Copy Files and Directories

```bash
cp [OPTIONS] SOURCE DESTINATION

cp file.txt backup.txt      # Copy file
cp -r project backup/       # Copy directory (recursive; without -r: "omitting directory")
cp -p file.txt backup.txt   # Preserve ownership, timestamps, permissions
cp -i file.txt backup.txt   # Interactive: asks "overwrite?" before replacing an existing file
cp -v file.txt backup.txt   # Verbose: 'file.txt' -> 'backup.txt'
cp report{,.bak}            # expands to: cp report report.bak
cp -a project backup/       # Archive mode: recursive + preserves permissions/timestamps/links (shortcut for -dR --preserve=all)
```

> Why is `-r` required? Directories contain subdirectories/files — recursive mode copies everything.

### mv — Move or Rename

```bash
mv SOURCE DESTINATION

mv old.txt new.txt                          # Rename file
mv report.pdf /home/user/Documents/         # Move file
mv *.txt backup/                            # Move multiple files
mv project old_project                      # Rename directory
mv file?.txt archive/                       # only single-char-suffix files
mv -i old.txt new.txt       # Interactive: asks before overwriting an existing destination file
```

### rm / rmdir — Remove Files & Directories

```bash
rm [OPTIONS] FILE

rm notes.txt              # Delete file
rm -r folder/             # Delete directory
rm -f file.txt            # Force delete, no confirmation
rm -rf directory/         # Recursive + force — permanently deletes, no recycle bin
rm -ri folder             # Safe alternative: asks before deletion
rm backup_*.tar.gz        # delete all matching backups (glob)
rm -rf /tmp/project/*     # delete temporary files
```

| Option | Description |
| --- | --- |
| `-r` | Recursive |
| `-f` | Force delete |

```bash
rmdir empty_folder          # removes directory only if it's empty
rmdir -p a/b/c              # removes nested empty directories
# For non-empty directories, use rm -r instead
```

> Why is `rm -rf` dangerous? It permanently deletes files without confirmation.

### mkdir / mktemp — Create Directories

```bash
mkdir directory_name          # Create single directory
mkdir dir1 dir2 dir3          # Create multiple directories
mkdir -p project/src/java     # Create nested directories (creates parent dirs automatically)

mktemp -d                     # Create temporary directory
cd /tmp/tmp.r4mK9sL1Qa
```

> Without `-p`: `No such file or directory`.

### touch — Create Empty Files / Update Timestamps

```bash
touch filename
touch notes.txt              # Create empty file
touch a.txt b.txt c.txt      # Create multiple files
touch existing.txt           # Update modification time (doesn't overwrite content)
```

### file / find — Identify & Locate Files

```bash
file ./*                              # Shows types like data, ASCII text, Key
find [path] [options] [expression]

# Find by name
find / -name "file.txt"               # Find anywhere on system
find /home -name "*.sh"               # Find all shell scripts
find /var -name "*.log"               # Find all log files
find . -name "config*"                # Find files starting with config
find . -iname "readme*"               # Case-insensitive name search (matches README, ReadMe, readme...)

# Find by type
find /tmp -type f                     # Files only
find /home -type d                    # Directories only
find / -type l                        # Symbolic links only

# Find by size
find /var -size +10M                  # Files larger than 10MB
find /home -size -1k                  # Files smaller than 1KB
find / -size +100M -size -1G          # Between 100MB and 1GB

# Find by time
find /tmp -mtime -1                   # Modified in last 24 hours
find /logs -mtime +30                 # Not modified in 30+ days
find /home -newer reference.txt       # Newer than a specific file

# Find by permissions
find / -perm 777                      # Files with 777 permissions
find / -perm -u=s                     # SUID files (security audit)

# Find by owner
find /home -user hitesh               # Files owned by hitesh
find /var -group www-data             # Files owned by group www-data

# Execute action on found files
find /tmp -name "*.tmp" -delete            # Delete all .tmp files
find /logs -name "*.log" -exec cat {} \;   # Cat each found file
find /home -type f -exec chmod 644 {} \;   # Fix permissions

# Other examples
find . -type f -size 1033c ! -executable                  # human-readable, 1033 bytes, not executable
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

### stat — Detailed File Information

```bash
stat file.txt
# Shows size, permissions, owner, inode, and access/modify/change timestamps
# More detail than `ls -l` — useful for checking exactly when a file changed
```

### basename / dirname — Split a Path

```bash
basename /home/user/project/app.sh    # app.sh (just the filename)
basename /home/user/project/          # project (last folder name)
dirname /home/user/project/app.sh     # /home/user/project (path without filename)
```

Commonly used inside scripts to build filenames or figure out a script's own directory:

```bash
SCRIPT_DIR=$(dirname "$0")
```

### realpath — Resolve the Full Absolute Path

```bash
realpath ../notes.txt        # /home/user/notes.txt
realpath ./script.sh         # turns a relative path into an absolute one
```

### Soft Links and Hard Links

See the **Links (Soft vs Hard)** section for `ln`, inodes, and the differences between symbolic and hard links.

## Permissions & Ownership

### chmod — Change Mode

`chmod` modifies read, write, and execute permissions for files and directories.

| Symbol | Octal | Meaning |
| --- | --- | --- |
| `r` | 4 | Read |
| `w` | 2 | Write |
| `x` | 1 | Execute |
| `-` | 0 | No permission |

| Octal | Symbolic | Meaning |
| --- | --- | --- |
| `755` | `rwxr-xr-x` | Owner: full, Group+Others: read+execute |
| `644` | `rw-r--r--` | Owner: read+write, Group+Others: read only |
| `700` | `rwx------` | Owner: full, Group+Others: no access |
| `777` | `rwxrwxrwx` | Everyone: full access (avoid in production!) |

#### Numeric Method

```bash
chmod 755 script.sh       # Owner: rwx, Group: r-x, Others: r-x
chmod 644 config.txt      # Owner: rw-, Group: r--, Others: r--
chmod 700 private.sh      # Only owner can read, write, execute
```

#### Symbolic Method — Add Permissions (+)

```bash
chmod u+x script.sh           # Add execute permission for owner
chmod u+w notes.txt           # Add write permission for owner
chmod g+w project.txt         # Add write permission for group
chmod g+x deploy.sh           # Add execute permission for group
chmod o+r file.txt            # Add read permission for others
chmod o+x script.sh           # Add execute permission for others
chmod a+x script.sh           # Add execute permission for everyone
chmod a+r file.txt            # Add read permission for everyone
chmod ug+w shared.txt         # Add write permission to owner and group
chmod go+r document.txt       # Add read permission to group and others
```

#### Symbolic Method — Remove Permissions (-)

```bash
chmod u-w file.txt            # Remove write permission from owner
chmod u-x script.sh           # Remove execute permission from owner
chmod g-w project.txt         # Remove write permission from group
chmod g-x deploy.sh           # Remove execute permission from group
chmod o-r secret.txt          # Remove read permission from others
chmod o-w public.txt          # Remove write permission from others
chmod a-x script.sh           # Remove execute permission from everyone
chmod a-w readonly.txt        # Remove write permission from everyone
```

#### Symbolic Method — Set Exact Permissions (=)

```bash
chmod u=rwx file.sh           # Owner: read, write, execute
chmod u=rw file.txt           # Owner: read and write only
chmod g=rx script.sh          # Group: read and execute only
chmod g=r file.txt            # Group: read only
chmod o=r file.txt            # Others: read only
chmod o= file.txt             # Remove all permissions from others
chmod a=r file.txt            # Everyone: read only
chmod u=rwx,g=rx,o=r file.sh  # Set exact permissions for all
chmod a=rw file.txt           # Everyone: read and write
```

#### Multiple Operations

```bash
chmod u+x,g-w,o-r file.txt    # Add execute to owner, remove write from group, remove read from others
chmod ug+rwx,o= file.sh       # Owner & group: full access, others: no access
chmod u=rw,g=r,o= file.txt    # Equivalent to chmod 640
chmod u=rwx,g=rx,o=rx app.sh  # Equivalent to chmod 755
chmod u=rwx,g=rwx,o=rx app.sh # Equivalent to chmod 775
```

#### Recursive

```bash
chmod -R u+rwx project/       # Give owner full permissions recursively
chmod -R g+rw shared/         # Give group read and write recursively
chmod -R o-r private/         # Remove read permission for others recursively
chmod -R a+X scripts/         # Add execute only to directories and executable files
chmod -R 755 /var/www/html    # Apply to directory and all contents
```

> Interview tip: `755` is common for scripts/directories; `644` is standard for regular files.

### chown / chgrp — Change Ownership

Every file has an owner (user) and a group. `chmod` controls WHAT each can do (r/w/x). `chown`/`chgrp` control WHO the owner/group actually are.

```bash
chown hitesh file.txt         # change owner
chown hitesh:devops file.txt  # change owner AND group
chgrp devops file.txt         # change group only
chown -R hitesh:devops dir/   # recursive
```

### umask

`umask` sets the default permissions removed when new files/directories are created.

```bash
umask            # show current umask, e.g. 0022

# Default max permissions:
# Files: 666 (rw-rw-rw-)
# Directories: 777 (rwxrwxrwx)
# umask 022 subtracts: files become 644, dirs become 755

umask 027         # more restrictive default
umask 0022        # typical default
```

### Symbolic Permission Format

```text
-rwxr-xr--
File type: - (file), d (dir), l (link), c (char), b (block)
Owner (user):   rwx  = 7
Group:          r-x  = 5
Others (world): r--  = 4
```

| Character | Meaning |
| --- | --- |
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device |
| `b` | Block device |
| `p` | Named pipe |
| `s` | Socket |

### What r, w, x Actually Mean on a Directory

Permissions behave differently on directories than on files — a very common beginner confusion:

| Permission | On a File | On a Directory |
| --- | --- | --- |
| `r` | Read file contents | List filenames inside (`ls`) |
| `w` | Modify file contents | Create/delete/rename files inside |
| `x` | Execute the file as a program | "Enter" the directory (`cd`) and access items inside |

```bash
# You can "cd" into a folder you can't "ls" if you have x but not r
chmod 711 folder/    # owner: full, group/others: execute only (traverse but not list)

# You need x on EVERY parent directory in a path to access a file deep inside it
# e.g. to read /a/b/c.txt you need x on /a and /a/b, plus r on c.txt
```

### Special Permissions

```bash
# SUID (Set User ID) - runs as file owner, not current user
chmod u+s /usr/bin/passwd
# Shows as: -rwsr-xr-x

# SGID (Set Group ID) - files inherit group of directory
chmod g+s /shared/folder
# Shows as: drwxr-sr-x

# Sticky Bit - only owner can delete their own files
chmod +t /tmp
# Shows as: drwxrwxrwt

# Same permissions, numeric (4-digit) form — leading digit: 4=SUID, 2=SGID, 1=Sticky
chmod 4755 /usr/bin/passwd     # SUID + rwxr-xr-x
chmod 2775 /shared/folder      # SGID + rwxrwxr-x
chmod 1777 /tmp                # Sticky + rwxrwxrwx
```

### ACLs — Permissions Beyond owner/group/others

Use when one extra person or group needs access without changing ownership.

```bash
getfacl report.txt
setfacl -m u:alice:rw report.txt          # give alice read+write
setfacl -m g:devs:rx /srv/app             # give group devs read+execute
setfacl -R -m u:alice:rwx /srv/app        # recursive
setfacl -d -m g:devs:rwx /srv/shared      # DEFAULT ACL: new files inside inherit it
setfacl -x u:alice report.txt             # remove one entry ; setfacl -b file  removes all
ls -l report.txt                          # a trailing "+" in the mode (-rw-rw-r--+) means an ACL exists
```

> The ACL **mask** caps the effective permissions of named users/groups. If `getfacl` shows `#effective:r--`, `chmod g-w` (which edits the mask) is the culprit.

### File Attributes — Even root Can Be Blocked

```bash
sudo chattr +i /etc/resolv.conf     # immutable: cannot modify, delete, rename, or link (even by root)
sudo chattr +a /var/log/app.log     # append-only (log tamper resistance)
lsattr /etc/resolv.conf             # view attributes
sudo chattr -i /etc/resolv.conf     # remove
```

> "Permission denied as root" with correct modes usually means: immutable attribute (`lsattr`), read-only mount (`findmnt`), SELinux/AppArmor denial, or a full filesystem.

### Capabilities — Least Privilege Instead of SUID/root

Capabilities split root's power into pieces (`CAP_NET_BIND_SERVICE`, `CAP_SYS_TIME`, `CAP_NET_ADMIN`...).

```bash
sudo setcap 'cap_net_bind_service=+ep' /usr/local/bin/myapp   # bind ports <1024 without running as root
getcap /usr/local/bin/myapp
getcap -r / 2>/dev/null                                        # audit: what has capabilities?
grep Cap /proc/PID/status ; capsh --decode=<hex>               # what does a running process hold?
```

Docker/Kubernetes use the same model: `--cap-drop ALL --cap-add NET_BIND_SERVICE`, or `securityContext.capabilities`.

## Users, Groups & Access

### What Is Root?

Every Linux system has one special account called **root** (UID `0`). Root bypasses all permission checks — it can read, write, or delete any file, and run any command, regardless of ownership.

- Normal users can only affect files they own (or have been granted access to)
- Root can affect anything, which is powerful but dangerous — a typo as root can break the whole system
- `sudo` lets a permitted user run a single command as root without switching accounts; `su`/`sudo -i` switch to being root fully
- Rule of thumb: use `sudo` for a single command, avoid staying logged in as root longer than necessary

### User Management

```bash
# Add user
useradd hitesh                         # Create user
useradd -m -s /bin/bash hitesh         # With home dir and bash shell
passwd                                 # Change YOUR OWN password (no username needed — most common everyday use)
passwd hitesh                          # Set password

# Modify user
usermod -aG sudo hitesh                # Add to sudo group
usermod -s /bin/zsh hitesh             # Change shell
usermod -d /new/home hitesh            # Change home directory
usermod -l newhitesh hitesh            # Rename user

# Delete user
userdel hitesh                         # Delete user (keep home)
userdel -r hitesh                      # Delete user + home directory

# View user info
id hitesh                              # UID, GID, groups
cat /etc/passwd | grep hitesh          # User entry
groups hitesh                          # Group memberships
```

### Group Management

```bash
groupadd developers              # create a new group
groupdel developers              # delete a group
groupmod -n newname oldname      # rename a group
gpasswd -a hitesh developers     # add existing user to a group
```

### Account Files: /etc/passwd, /etc/shadow, /etc/group

```text
/etc/passwd - one line per user, colon-separated:
username:x:UID:GID:comment:home_dir:shell

/etc/shadow - stores hashed passwords (root-only readable):
username:hashed_password:last_changed:min:max:warn

/etc/group - one line per group:
groupname:x:GID:member1,member2
```

```bash
cat /etc/passwd | grep hitesh
cat /etc/group | grep sudo
sudo cat /etc/shadow

passwd hitesh          # set/change password for user hitesh
passwd -l hitesh       # lock account (disable login)
passwd -u hitesh       # unlock account
chage -l hitesh        # show password expiry info
chage -M 90 hitesh     # force password change every 90 days
```

#### /etc/shells — Valid Login Shells

`/etc/shells` contains a list of shells that are considered valid login shells on the system. Programs such as `chsh` can use this list when changing a user's login shell.

```bash
cat /etc/shells
```

Example:

```text
/bin/sh
/bin/bash
/bin/dash
/bin/zsh
```

Useful searches:

```bash
grep -i "bash" /etc/shells       # Check whether Bash is listed
grep -i "zsh" /etc/shells        # Check whether Zsh is listed
```

> `/etc/shells` is a list of allowed shell paths; it is not the file that stores which shell a particular user currently uses. A user's configured login shell is stored in the final field of `/etc/passwd`.

#### /etc/gshadow — Secure Group Information

`/etc/gshadow` stores protected group information. It is similar to `/etc/group`, but contains security-sensitive group password and administrator/member information.

```bash
sudo cat /etc/gshadow
```

A typical entry has the general format:

```text
group:group_password:group_admins:group_members
```

For example:

```text
developers:!:alice:bob,charlie
```

Fields:

```text
group             # Group name
group_password    # Group password field
group_admins      # Users who can administer the group
group_members     # Users who belong to the group
```

> `/etc/gshadow` contains security-sensitive information and is normally readable only by root. Do not post its contents publicly or include real system secrets in screenshots.

#### Compare the Four Common Account Files

| File | Purpose |
| --- | --- |
| `/etc/passwd` | Basic user account information |
| `/etc/shadow` | Password hashes and password-aging information |
| `/etc/group` | Group names, GIDs, and group members |
| `/etc/gshadow` | Protected group passwords and group administration information |

### /etc/services & /etc/nsswitch.conf

```text
/etc/services - maps service names to port numbers/protocols, used by networking tools:
http    80/tcp
https   443/tcp
ssh     22/tcp

/etc/nsswitch.conf - tells the system WHERE to look up things like hostnames, users, and passwords, and in what order:
hosts:    files dns        # check /etc/hosts first, then DNS
passwd:   files            # check /etc/passwd
```

```bash
cat /etc/services | grep ssh      # look up a service's default port
cat /etc/nsswitch.conf            # view name resolution order
```

### su vs sudo -i

```bash
su username        # switch user, needs THEIR password, keeps some of your env
su - username       # switch user with full login environment (like a fresh login)
sudo -i             # switch to root using YOUR password, full root login environment
sudo -s             # switch to root shell but keep current environment
```

**Interview Q&A — What's the core difference between `su` and `sudo`?** `su` switches you to another user's full session and requires **that user's password**. `sudo` runs a **single command as root** (or another user) using **your own password**, then returns you to your normal session — making it safer, more auditable (logged per-command), and more granular (admins can restrict exactly which commands a user may run via `/etc/sudoers`).

### who, w, last, lastlog

```bash
who              # who is currently logged in
w                # who is logged in + what they're doing
last             # history of past logins
lastlog          # last login time for each user
```

### sudo — Superuser Do

Allows a permitted user to run commands as root without fully switching to the root account.

- Safer — limits damage from mistakes
- Auditable — all `sudo` commands are logged in `/var/log/auth.log`
- Granular — control which commands each user can run

```bash
sudo apt update               # Update package list (requires root)
sudo systemctl restart nginx  # Restart service
sudo nano /etc/hosts          # Edit protected system file
sudo -i                       # Switch to root shell (interactive)
sudo -u postgres psql         # Run command as specific user (postgres)

# Grant sudo access
usermod -aG sudo hitesh       # Ubuntu/Debian: add user to sudo group
usermod -aG wheel hitesh      # RHEL/CentOS: add user to wheel group

# Check sudo privileges
sudo -l          # List what the current user can run with sudo
```

(To re-run the previous command with sudo, use `sudo !!` — see Command History.)

#### sudoers — Controlling Who Can Run What

**Always edit with `visudo`** — it syntax-checks. A broken `/etc/sudoers` can lock everyone out of sudo.

```bash
sudo visudo                         # edit main file
sudo visudo -f /etc/sudoers.d/devops   # preferred: one drop-in per purpose (file mode must be 0440)
sudo visudo -c                      # check syntax of all sudoers files
```

```text
# user   hosts=(run-as-user:group)  commands
hitesh   ALL=(ALL:ALL) ALL
%devops  ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
deploy   ALL=(root) NOPASSWD: /usr/local/bin/deploy.sh
Defaults use_pty
Defaults logfile="/var/log/sudo.log"
```

> `NOPASSWD: ALL` on a human account defeats the point of sudo. For automation, grant specific absolute-path commands. Never allow commands that give shells (`vi`, `less`, `find`, `python`) without `NOEXEC` — they escape to root.

### PAM — Pluggable Authentication Modules (What Sits Behind login, sudo, sshd)

**PAM** is a library (`libpam`) plus loadable modules that let programs delegate authentication to a **configurable stack** instead of hard-coding password checks. "PAM-aware" programs include `login`, `sshd`, `sudo`, `su`, `passwd`, `gdm`, `cron`, and `vsftpd`. You change login policy (lockouts, MFA, password rules, LDAP/AD) by editing config files, without recompiling anything.

#### Four Management Groups

| Type | Question it answers | Example |
| --- | --- | --- |
| `auth` | Who are you? Verify identity | Check password, TOTP code, Kerberos ticket |
| `account` | Are you allowed in right now? | Account expired, locked, time/host restrictions |
| `password` | How is the credential changed? | Enforce password strength on `passwd` |
| `session` | What happens at login and logout? | Set limits, create home directory, register the session |

#### Control Flags

| Flag | Behavior |
| --- | --- |
| `required` | Must succeed. On failure the stack continues but the final result is failure (hides which module failed) |
| `requisite` | Must succeed. On failure the stack **stops immediately** |
| `sufficient` | If it succeeds (and no earlier `required` failed), the stack **stops with success** |
| `optional` | Result only matters if it is the only module |
| `include` / `substack` | Pull in another file's rules |
| `[success=1 default=ignore]` | Advanced form: skip the next N rules on a given result |

#### Anatomy of a PAM File (illustrative)

```text
# /etc/pam.d/sshd      type     control     module            arguments
auth       required    pam_env.so
auth       sufficient  pam_unix.so   try_first_pass
auth       required    pam_deny.so
account    required    pam_unix.so
password   requisite   pam_pwquality.so  retry=3 minlen=12
session    required    pam_limits.so
session    optional    pam_systemd.so
```

Rules are evaluated **top to bottom within each type**. Order matters, and a final `pam_deny.so` makes the stack deny by default.

#### Common Modules

| Module | Purpose |
| --- | --- |
| `pam_unix` | Traditional passwords (`/etc/shadow`) |
| `pam_deny` / `pam_permit` | Always fail / always succeed |
| `pam_faillock` | Lock the account after repeated failures (replaces `pam_tally2`) |
| `pam_pwquality` | Password strength rules (`/etc/security/pwquality.conf`) |
| `pam_limits` | Applies `/etc/security/limits.conf` (ulimits) |
| `pam_env` | Sets environment variables |
| `pam_access` | Allow/deny by user, group, origin (`/etc/security/access.conf`) |
| `pam_time` | Time-of-day login rules |
| `pam_nologin` | Blocks non-root logins when `/etc/nologin` exists |
| `pam_wheel` | Restricts `su` to members of `wheel` |
| `pam_mkhomedir` / `pam_oddjob_mkhomedir` | Creates a home directory at first login |
| `pam_systemd` | Registers the session with systemd-logind |
| `pam_sss` | SSSD: LDAP, AD, Kerberos logins |
| `pam_krb5` | Kerberos authentication |
| `pam_winbind` | Samba/AD logins through winbind |
| `pam_google_authenticator` | TOTP-based MFA |
| `pam_succeed_if` / `pam_exec` | Conditional checks / run a script |

#### Files and Tools

| Path or tool | Purpose |
| --- | --- |
| `/etc/pam.d/<service>` | One file per service (`sshd`, `sudo`, `login`) |
| `common-auth`, `common-account`, `common-password`, `common-session` | Shared stacks on Debian/Ubuntu (managed with `pam-auth-update`) |
| `system-auth`, `password-auth` | Shared stacks on RHEL family (managed with `authselect`) |
| `/etc/security/` | `limits.conf`, `access.conf`, `time.conf`, `pwquality.conf`, `faillock.conf` |
| `/lib/security/`, `/usr/lib64/security/` | Where the module `.so` files live |
| `/var/log/auth.log` (Debian), `/var/log/secure` (RHEL) | PAM and login messages |

```bash
ldd $(which sudo) | grep pam            # is this program PAM-aware?
sudo pam-auth-update                    # Debian: enable/disable profiles
sudo authselect current                 # RHEL: current profile
sudo authselect select sssd with-mkhomedir --force
faillock --user bob                     # show failed attempts
faillock --user bob --reset             # unlock
```

#### Practical Examples

```text
# Restrict "su" to the wheel group           (/etc/pam.d/su)
auth  required  pam_wheel.so  use_uid

# Create home directories automatically      (/etc/pam.d/common-session)
session  required  pam_mkhomedir.so  skel=/etc/skel umask=0077

# TOTP for SSH (also needs sshd_config: UsePAM yes, KbdInteractiveAuthentication yes,
#               AuthenticationMethods publickey,keyboard-interactive)
auth  required  pam_google_authenticator.so
```

#### PAM versus NSS

| | NSS (`/etc/nsswitch.conf`) | PAM |
| --- | --- | --- |
| Answers | **Who exists?** Look up users, groups, hosts | **May this user log in, and how are they verified?** |
| Examples | `getent passwd`, `id` | Password prompt, MFA, lockout, session setup |

Both are needed for centralized logins (`passwd: files sss` in NSS, plus `pam_sss` in PAM).

#### Safety and Troubleshooting

- **Keep a root shell open** and test changes from a second terminal. A bad PAM edit can lock everyone out, including `sudo` and SSH.
- `Module is unknown` means a wrong module name or missing package.
- SSH only uses PAM when `UsePAM yes` is set.
- Check `journalctl _COMM=sshd` and `/var/log/auth.log` for the failing module.
- On a rescue boot, fix the file in `/etc/pam.d/` and reboot.
- Windows equivalent: see **Windows Authentication Architecture** in the Windows guide.

## SSH

### Keys and Basic Usage

```bash
ssh-keygen -t ed25519 -C "hitesh@laptop"        # modern default key (RSA: -t rsa -b 4096)
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host  # appends your public key to the server's authorized_keys
ssh -p 2222 -i ~/.ssh/prod_ed25519 user@host
ssh user@host 'df -h && uptime'                 # run a command, no interactive shell
```

**Permissions SSH insists on** (wrong modes → silent `Permission denied (publickey)`):

```bash
chmod 700 ~/.ssh ; chmod 600 ~/.ssh/authorized_keys ~/.ssh/id_ed25519 ; chmod 644 ~/.ssh/id_ed25519.pub
# Home directory must not be group/world-writable. On SELinux systems: restorecon -R ~/.ssh
```

### \~/.ssh/config — Stop Typing Long Commands

```text
Host bastion
  HostName 203.0.113.10
  User ec2-user
  IdentityFile ~/.ssh/prod_ed25519
  IdentitiesOnly yes

Host 10.20.*
  ProxyJump bastion            # reach private hosts through the bastion in one hop
  User ubuntu
  IdentityFile ~/.ssh/prod_ed25519

Host *
  ServerAliveInterval 60       # keepalives: stops idle NAT/firewalls dropping the session
  ServerAliveCountMax 3
```

Now `ssh 10.20.100.15` just works, as do `scp` and `rsync -e ssh`.

### Tunnels (Port Forwarding)

```bash
ssh -L 5433:db.internal:5432 bastion -N     # local: localhost:5433 -> db.internal:5432 via bastion
psql -h 127.0.0.1 -p 5433 -U app mydb
ssh -R 9000:localhost:3000 server           # remote: server:9000 -> your localhost:3000
ssh -D 1080 bastion -N                      # dynamic SOCKS proxy: browser/curl --socks5 localhost:1080
# -N = no remote command, -f = go to background
```

### Agent and Forwarding

```bash
eval "$(ssh-agent -s)" && ssh-add ~/.ssh/id_ed25519
ssh -J bastion target       # preferred: ProxyJump. Your key never lands on the bastion
ssh -A bastion              # agent forwarding: anyone with root on bastion can use your agent while connected. Avoid.
```

### Host Keys

`REMOTE HOST IDENTIFICATION HAS CHANGED` means the server was rebuilt or the IP was reused, **or** someone is intercepting. Verify, then `ssh-keygen -R host`. Don't set `StrictHostKeyChecking no` permanently.

### Server Hardening (/etc/ssh/sshd\_config)

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
AllowUsers deploy hitesh          # or AllowGroups ssh-users
ClientAliveInterval 300
ClientAliveCountMax 2
```

```bash
sudo sshd -t && sudo systemctl reload ssh   # validate BEFORE reload (service is `sshd` on RHEL). Keep your current session open and test a second one.
sudo sshd -T | grep -Ei 'passwordauth|permitroot'   # EFFECTIVE config
```

> `sshd` uses the **first** value it finds, and `Include /etc/ssh/sshd_config.d/*.conf` is at the top, so a drop-in (e.g. cloud-init's `50-cloud-init.conf` setting `PasswordAuthentication yes`) can silently override your edit. Always verify with `sshd -T`. Changing the port is obscurity, not security.

### Permission denied (publickey) Checklist

1. Client: `ssh -vvv ...` shows which keys are offered and why they fail.
2. Right username for the image (`ubuntu`, `ec2-user`, `azureuser`, `admin`)?
3. Server log: `sudo journalctl -u ssh -f` (RHEL: `/var/log/secure`).
4. Modes on `~/.ssh` and home directory; `authorized_keys` ends with a newline and has one key per line.
5. `AllowUsers`/`AllowGroups`, `sshd -T`, SELinux context, full disk (sshd cannot write).
6. Cloud: security group/NSG port 22 and a route to the instance; no access at all? Use SSM Session Manager / serial console.

## Searching & Text Processing

### head / tail — Beginning / End of a File

```bash
head filename.txt          # Shows first 10 lines (default)
head -n 20 filename.txt    # Shows first 20 lines (POSIX-portable form)
head -5 filename.txt       # Shows first 5 lines

tail filename.txt          # Shows last 10 lines (default)
tail -n 20 filename.txt    # Shows last 20 lines
tail -f /var/log/syslog    # Follow mode: real-time log monitoring
tail -F /var/log/app.log   # Follow mode + retry if file is recreated
```

Practical use:

```bash
# Watch nginx access log live
tail -f /var/log/nginx/access.log

# Watch last 50 lines + follow
tail -n 50 -f /var/log/syslog

# Combine head and tail to view middle of file (lines 20-30)
head -30 file.txt | tail -11
```

### grep — Global Regular Expression Print

```bash
grep "pattern" filename
grep "pattern" file1 file2     # Search in multiple files
grep "pattern" *.log           # Search in all .log files
```

| Flag | Description |
| --- | --- |
| `-i` | Case-insensitive search |
| `-r` | Recursive search in directories |
| `-n` | Show line numbers |
| `-v` | Invert match (show lines NOT matching) |
| `-c` | Count matching lines |
| `-l` | Show only filenames with matches |
| `-w` | Match whole words only |
| `-A n` | Show n lines After match |
| `-B n` | Show n lines Before match |
| `-E` | Extended regex (same as `egrep`) |

```bash
# Basic search
grep "error" app.log               # Search for "error"
grep -i "error" app.log            # Case-insensitive search

# Recursive search
grep -r "password" /etc            # Search recursively
grep -rn "TODO" .                  # Recursive search with line numbers

# Match options
grep -v "INFO" app.log             # Show lines NOT containing INFO
grep -w "cat" file.txt             # Match whole word only
grep -x "Completed" status.txt     # Match entire line only

# Line numbers and counting
grep -n "main" program.c           # Show line numbers
grep -c "error" app.log            # Count matching lines

# Multiple patterns
grep -E "error|warning" app.log    # Match either "error" or "warning"

# Show context around matches
grep -A 3 "Exception" app.log      # 3 lines after match
grep -B 3 "Exception" app.log      # 3 lines before match
grep -C 3 "Exception" app.log      # 3 lines before & after

# Show matching filenames
grep -l "TODO" *.py                # Files containing TODO

# Highlight matches
grep --color=auto "error" app.log
```

#### Using grep with Other Commands

```bash
ps -ef | grep nginx                # Find running process
history | grep docker              # Search command history
env | grep JAVA                    # Find environment variables
ss -tuln | grep 443                # Check if port 443 is open
ls -l | grep ".txt"                # Filter files by extension
cat /etc/passwd | grep root        # Find root user entry
```

#### Common Regex Examples

```bash
grep "^root" /etc/passwd           # Starts with "root"
grep "bash$" /etc/passwd           # Ends with "bash"
grep "^$" file.txt                 # Empty lines
grep "[0-9]" file.txt              # Contains a digit
grep "[A-Z]" file.txt              # Contains uppercase letters
grep -E "colou?r" file.txt         # Match "color" or "colour"
```

### grep vs find — Searching Inside vs Searching For

|  | `grep` | `find` |
| --- | --- | --- |
| Searches | The **contents** of files | The **files themselves**: name, type, size, time, owner, permissions |
| Matches with | Regex on each line | Tests like `-name` (glob, not regex), `-size`, `-mtime`, `-perm` |
| Output | Matching lines (or filenames with `-l`) | File paths |
| Recursion | Only with `-r` | Recursive by default |
| Question it answers | "Which line says X?" | "Which file is named/sized/changed like Y?" |

```bash
grep -rl "password" /etc 2>/dev/null     # files whose CONTENT contains "password"
find /etc -name "*password*"             # files whose NAME contains "password"
```

They work best together:

```bash
grep -rn "TODO" --include="*.py" .                    # grep alone, limited to .py files
grep -rn "TODO" --exclude-dir=.git .                  # skip a directory
find . -name "*.log" -mtime -1 -exec grep -l "ERROR" {} +     # logs changed today that contain ERROR
find . -name "*.sh" -exec grep -H "rm -rf" {} \;              # -H prints the filename with each match
find . -type f -name "*.conf" -print0 | xargs -0 grep -n "listen"   # safe with spaces in names
```

> Rule of thumb: you know part of the name, size, or date → `find`. You know part of the text → `grep -r`. Both → `find ... -exec grep`. For a fast name-only lookup from an index, use `locate` (refresh with `sudo updatedb`).

### Regular Expressions Reference

Three flavors exist; the tool decides which one you get.

| Tool | Flavor | Notes |
| --- | --- | --- |
| `grep`, `sed` | BRE (basic) | `+ ? \| ( ) { }` need a backslash (GNU) |
| `grep -E`, `sed -E`, `awk`, `egrep` | ERE (extended) | `+ ? \| ( ) { }` work unescaped |
| `grep -P`, Python, JS, Java | PCRE-like | Adds `\d`, lazy `*?`, lookaheads, `\K` |

| Syntax | Meaning |
| --- | --- |
| `.` | Any one character |
| `^` / `$` | Start / end of line |
| `*` `+` `?` | 0 or more / 1 or more / 0 or 1 of the previous item |
| `{n}` `{n,m}` | Exactly n / between n and m |
| `[abc]` `[^abc]` `[a-z]` | Character set / negated / range |
| `[[:digit:]]` `[[:alpha:]]` `[[:space:]]` `[[:upper:]]` | POSIX classes (portable everywhere) |
| `(a\|b)` | Group / alternation (ERE) |
| `\1` | Back-reference to the first group |
| `\b` `\<` `\>` | Word boundary |
| `\d` `\w` `\s` | Digit / word / space (**PCRE only**; GNU BRE has `\w \s` but not `\d`) |
| `.*?` | Lazy match (**PCRE only**) |

```bash
grep -E '^(ERROR|WARN)' app.log                        # lines starting with ERROR or WARN
grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log      # extract IPv4-looking strings (-o = matching part only)
grep -oP 'id=\K[0-9]+' app.log                         # \K drops what came before: prints only the number
grep -Ev '^\s*(#|$)' /etc/ssh/sshd_config              # strip comments and blank lines
grep -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}T' app.log         # ISO timestamps at line start
sed -E 's/([0-9]+)-([0-9]+)/\2-\1/' file               # swap two numbers using groups
```

> Escape these when you mean them literally: `. * [ ] ^ $ \ ( ) { } + ? |`. In scripts, put regexes in **single quotes** so the shell does not touch them. Globs (`*.txt`) and regexes are different languages.

### wc — Word Count

```bash
wc [OPTIONS] file

wc -l file.txt   # Count lines
wc -w file.txt   # Count words
wc -m file.txt   # Count characters
wc -c file.txt   # Count bytes
```

> *What does `wc -l` return?* Total number of lines.

### sort / uniq

```bash
sort file.txt        # Alphabetical sort
sort -r names.txt     # Reverse
sort -n numbers.txt   # Numeric
sort -u file.txt      # Remove duplicates
```

> *sort vs sort -n?* `sort` is alphabetical, `sort -n` is numeric.

```bash
uniq file.txt         # Removes adjacent duplicate lines
uniq -c file.txt       # Count duplicates
uniq -u file.txt       # Remove non-unique lines

# Usually used with sort, since uniq only removes ADJACENT duplicates:
sort file.txt | uniq
```

Example:

```text
Input:              Output (uniq):        Output (uniq -c):
apple                apple                 2 apple
apple                banana                2 banana
banana               orange                1 orange
banana
orange
```

### cut

```bash
cut [OPTIONS] file

cut -d: -f1 /etc/passwd    # Extract first field (delimiter ":")
cut -d, -f2 employee.csv   # CSV example: extract 2nd field
```

| Option | Meaning |
| --- | --- |
| `-d` | Delimiter |
| `-f` | Field |

### awk

Powerful text-processing language.

```bash
awk '{print $1}' file.txt          # Print first column
awk '{print $1,$2}'                # Print multiple columns
awk '{print $NF}'                  # Print last column (NF = Number of Fields)
awk '{sum+=$2} END {print sum}'    # Sum numbers
awk '$3>100'                       # Filter
```

> *Why is awk powerful?* It can filter, calculate, format, search, parse, and generate reports.

#### awk Structure and Built-in Variables

```text
awk 'BEGIN { before input }  pattern { per matching record }  END { after input }' file
```

| Variable | Meaning | Default |
| --- | --- | --- |
| `FS` | Input field separator (same as `-F`) | whitespace |
| `OFS` | Output field separator (used by `print a, b`) | space |
| `RS` | Input **record** separator | newline |
| `ORS` | Output record separator | newline |
| `NR` | Record number, across all files |  |
| `FNR` | Record number in the current file |  |
| `NF` | Number of fields in this record |  |
| `FILENAME` | Current input file |  |
| `OFMT` | Number-to-string format used by `print` | `%.6g` |
| `CONVFMT` | Number-to-string format for concatenation and array subscripts | `%.6g` |
| `SUBSEP` | Joins the indexes in `a[i,j]` | `\034` |
| `RSTART`, `RLENGTH` | Set by `match()` |  |
| `ENVIRON`, `ARGV`, `ARGC` | Environment variables, command-line arguments |  |

#### Controlling Number Conversion: OFMT, CONVFMT, printf

```bash
awk 'BEGIN { print 10/3 }'                          # 3.33333    default OFMT is %.6g
awk 'BEGIN { OFMT="%.2f"; print 10/3, 4/2 }'        # 3.33 2     whole numbers are never reformatted
awk 'BEGIN { OFMT="%.2f"; x=3.14159; print x; print x "" }'
# 3.14       print uses OFMT
# 3.14159    x "" is a string conversion, so it uses CONVFMT
awk 'BEGIN { CONVFMT="%.2f"; a=3.14159; b=a ""; print b }'   # 3.14
awk '{ printf "%.2f\n", $2 }' file                  # most reliable: format explicitly
```

Forcing number or string:

```bash
awk '{ n = $1 + 0 }'          # force number: "12abc"+0 is 12, "abc"+0 is 0
awk '{ s = $1 "" }'           # force string
echo "10 9" | awk '{ print ($1 > $2) }'       # 1   input fields that look numeric compare as numbers
awk 'BEGIN { print ("10" > "9") }'            # 0   string constants compare as text
```

- `printf "%.2f"` **rounds**. To truncate (as in the scores exercise): `awk '{s+=$2; n++} END {printf "%.2f\n", int(s/n*100)/100}'`
- Hex strings like `0x1A` read from input are treated differently by different awks. In gawk, `strtonum("0x1A")` gives 26.

#### RS — Record Separator

```bash
printf 'a,b,c' | awk 'BEGIN { RS="," } { print NR": "$0 }'     # 1: a   2: b   3: c
printf 'a,b,c\n' | awk 'BEGIN { RS="," } { print NR": "$0 }'   # last record is "c\n" -> extra blank line
awk 'BEGIN { RS=""; FS="\n" } { print "Record " NR ": " $1 }' file   # paragraph mode
```

- `RS=""` = paragraph mode: blank lines separate records, and newline also separates fields
- A multi-character `RS` as a regex is a gawk/mawk extension (POSIX uses only the first character); gawk stores the matched text in `RT`

#### OFS and Rebuilding a Line

```bash
awk 'BEGIN { FS=":"; OFS="," } { $1=$1; print }' /etc/passwd    # assigning a field rebuilds $0 with OFS
awk -F: -v OFS=, '{ print $1, $3 }' /etc/passwd                 # -v sets a variable before BEGIN
```

#### SUBSEP — Multi-Index Arrays

`a[i,j]` is stored as `a[i SUBSEP j]`. This is awk's version of a Python tuple key.

```bash
awk '{ sales[$1,$2] += $3 }
     END { for (k in sales) { split(k, p, SUBSEP); print p[1], p[2], sales[k] } }' sales.txt
# input: "north apple 5"  ->  output: north apple 5

awk 'BEGIN { a[1,2]="x"; if ((1,2) in a) print "found" }'       # membership test needs parentheses
awk 'BEGIN { SUBSEP=":"; a[1,2]=5; for (k in a) print k }'      # 1:2
```

#### RSTART and RLENGTH — match()

```bash
echo "order id: 4521 shipped" | awk '{
  if (match($0, /[0-9]+/)) print RSTART, RLENGTH, substr($0, RSTART, RLENGTH)
}'
# 11 4 4521
```

If there is no match, `RSTART` is `0` and `RLENGTH` is `-1`.

#### Other Useful awk Commands and Idioms

```bash
awk 'NR==1' f                          # first line
awk 'NR>1' f                           # skip the header
awk 'NF' f                             # drop blank lines
awk 'END { print NR }' f               # count lines
awk '!seen[$0]++' f                    # remove duplicates, keep original order
awk '/start/,/end/' f                  # range between two patterns
awk '$3 > 100 && $1 ~ /^web/' f        # ~ matches a regex, !~ does not match
awk -F'[:,]' '{ print $1 }' f          # regex as separator
awk '{ gsub(/foo/, "bar"); print }' f  # replace all (sub() = first only)
awk '{ print length($0), toupper($1), substr($2,1,3), index($0,"x") }' f
awk '{ n = split($0, parts, ",") }' f  # split a string into an array, returns the count
awk 'FNR==NR { a[$1]=$2; next } $1 in a { print $0, a[$1] }' f1 f2   # join two files on column 1
awk '{ print > ($1 ".txt") }' f        # write each row to a file named after column 1
awk -v name="Hitesh" 'BEGIN { print "Hi " name }'
awk 'BEGIN { "date" | getline d; print d }'      # run a command, read its output
```

### sed — Stream Editor

```bash
sed 's/old/new/' file.txt          # Replace first occurrence per line
sed 's/old/new/g' file.txt         # Replace all (g = Global)
sed -i 's/old/new/g' file.txt      # Edit file directly
sed '3d' file.txt                  # Delete line 3
sed -n '5p' file.txt               # Print only line 5
sed 's/[0-9]/X/g'                  # Replace using regex
```

*sed vs awk:*

| sed | awk |
| --- | --- |
| Stream editor | Programming language |
| Best for replacing text | Best for parsing structured data |
| Line-oriented editing | Field-oriented processing |
| Supports regex | Supports variables, conditions, loops, arithmetic |

#### sed Structure: Address + Command

```text
sed [options] 'address command' file
        address = which lines (optional, default = every line)
        command = what to do with them
```

| Option | Meaning |
| --- | --- |
| `-n` | Silent: print only what a command (`p`) prints explicitly |
| `-i` / `-i.bak` | Edit the file in place / in place with a backup copy |
| `-e` | Add a script piece; use several `-e` or separate with `;` |
| `-f script.sed` | Read commands from a file |
| `-E` (or `-r`) | Extended regex: `+ ? \| ( )` work without backslashes |
| `-s` | Treat each input file separately (so `$` and line numbers restart per file) |
| `-z` | GNU: records are separated by NUL, not newline (the whole file becomes one "line") |

#### Addresses (Choosing Lines)

```bash
sed -n '3p' f               # line 3
sed -n '2,4p' f             # lines 2 to 4
sed -n '$p' f               # last line
sed -n '1~2p' f             # GNU: every 2nd line starting at 1 (odd lines)
sed -n '0~3p' f             # GNU: every 3rd line
sed -n '/error/p' f         # lines matching a regex
sed -n '/start/,/end/p' f   # from a "start" line through the next "end" line
sed -n '/foo/,+2p' f        # GNU: matching line plus the 2 lines after it
sed -n '5,$p' f             # line 5 to the end
sed '2,4!d' f               # ! negates: delete everything EXCEPT lines 2-4
sed '/foo/!s/a/b/' f        # run the command only on lines NOT matching foo
sed '/foo/s/a/b/g' f        # run s/// only on lines matching foo
```

> A range with a regex end (`/start/,/end/`) runs to the end of the file if "end" never appears.

#### Common sed Commands

| Command | What it does | Example |
| --- | --- | --- |
| `p` | Print the line | `sed -n '/ERROR/p' f` |
| `d` | Delete the line | `sed '/^#/d' f` |
| `s` | Substitute | `sed 's/a/b/g' f` |
| `a text` | Append a line after | `sed '/^\[main\]/a debug=true' f` |
| `i text` | Insert a line before | `sed '1i #!/bin/bash' f` |
| `c text` | Change (replace the whole line) | `sed '/^PORT=/c PORT=8080' f` |
| `y/abc/xyz/` | Transliterate characters (like `tr`) | `sed 'y/abc/ABC/' f` |
| `=` | Print the line number | `sed -n '/foo/=' f` |
| `l` | Print showing hidden characters (`\t`, `$` at end of line) | `sed -n l f` |
| `q` / `Q` | Quit (`q` prints the current line first, `Q` does not) | `sed '5q' f` |
| `r file` | Read a file and insert its contents after the line | `sed '/marker/r extra.txt' f` |
| `w file` | Write matching lines to a file | `sed -n '/ERROR/w errors.txt' f` |
| `{ }` | Group several commands for one address | `sed -n '/foo/{=;p}' f` |

> `a`, `i`, `c` with text on the same line (`1i text`) are GNU shortcuts. POSIX/BSD sed wants `1i\` followed by a newline and then the text.

#### The s Command: Flags and Special Characters

```bash
sed 's/a/b/' f              # first match on each line
sed 's/a/b/g' f             # all matches
sed 's/a/b/2' f             # only the 2nd match on each line
sed 's/a/b/2g' f            # 2nd match and all after it
sed 's/abc/X/I' f           # I = case-insensitive (GNU)
sed -n 's/a/b/p' f          # p = print only lines where a replacement happened
sed 's/a/b/w changed.txt' f # w = also write changed lines to a file
sed 's|/usr/bin|/opt/bin|g' f     # any character can be the delimiter: no \/ escaping
```

```bash
echo "hello world" | sed 's/world/[&]/'                 # hello [world]   & = the whole match
echo "john@mail" | sed 's/\(.*\)@\(.*\)/\2 at \1/'      # mail at john    \1 \2 = capture groups
echo "john@mail" | sed -E 's/(.*)@(.*)/\2 at \1/'       # same with -E: no backslashes
echo "id=42;x" | sed -n 's/.*id=\([0-9]*\).*/\1/p'      # 42              extract part of a line
```

Case conversion (GNU):

```bash
echo "hello world" | sed 's/.*/\U&/'            # HELLO WORLD
echo "HELLO" | sed 's/.*/\L&/'                  # hello
echo "hello world" | sed 's/\b./\u&/g'          # Hello World   \u = next char uppercase
```

#### Everyday sed One-Liners

```bash
sed '1d' f                         # delete the first line (skip a header)
sed '$d' f                         # delete the last line
sed '/^$/d' f                      # delete blank lines
sed '/^\s*#/d;/^\s*$/d' f          # delete comments and blank lines (config cleanup)
sed 's/^[ \t]*//;s/[ \t]*$//' f    # trim leading and trailing whitespace
sed 's/\r$//' f                    # remove Windows CR (dos2unix)
sed -n '5{p;q}' f                  # print line 5 and stop reading (fast on big files)
sed 10q f                          # first 10 lines (like head)
sed -n '$=' f                      # count lines (like wc -l)
sed G f                            # double-space the file
sed 'n;d' f                        # delete every 2nd line
sed = f | sed 'N;s/\n/\t/'         # number the lines
sed '/foo/,/bar/d' f               # delete a block between two patterns
sed -z 's/\n/,/g' f                # GNU: join all lines with commas (whole file is one record)
sed ':a;N;$!ba;s/\n/,/g' f         # same join, portable loop version
sed '$!N;s/\n/ /' f                # join lines in pairs
sed -n '1!G;h;$p' f                # reverse line order (like tac)
```

Real-world sed examples:

```bash
sed 's/Linux/Ubuntu/g' input.txt > output.txt     # Replace text and save to a new file
sed -i 's/http:/https:/g' config.conf             # Replace "http" with "https" in a config file
```

### tr — Translate Characters

```bash
echo "abc" | tr 'abc' 'xyz'                        # xyz
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'          # Alphabet rotated by 13 positions
tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt
```

### strings

Extracts printable strings from binary files.

```bash
strings data.txt | grep "==="        # Shows human-readable strings preceded by several '=' characters
```

### xargs

Many commands (`rm`, `chmod`, `mkdir`) don't read from stdin — they only accept arguments directly on the command line. `xargs` bridges that gap: it takes lines from stdin and converts them into arguments for another command.

```bash
find . -name "*.tmp" | xargs rm              # delete every .tmp file found
echo "file1.txt file2.txt" | xargs touch     # create both files
cat urls.txt | xargs -n 1 curl -O            # download each URL, one at a time
```

> Why not just pipe directly? This does **NOT** work: `find . -name "*.tmp" | rm` — `rm` doesn't read stdin, it needs filenames as arguments, not piped text.

| Flag | Purpose |
| --- | --- |
| `-n N` | Pass only N arguments per command execution |
| `-I {}` | Placeholder for each item (needed when the item isn't the last argument) |
| `-P N` | Run N processes in parallel |
| `-0` | Use null-byte separation (pairs with `find -print0`, safest for filenames with spaces) |

```bash
# Unsafe - breaks on filenames with spaces
find . -name "*.log" | xargs rm

# Safe version
find . -name "*.log" -print0 | xargs -0 rm

# Using -I {} when the filename isn't the last argument
find . -name "*.jpg" | xargs -I {} cp {} /backup/
# {} is replaced by each filename in turn

# Real-world example - kill all processes matching a name
ps aux | grep node | awk '{print $2}' | xargs kill -9
```

### Common Command Combinations and Real-World Examples

```bash
# Find duplicate usernames
cut -d: -f1 /etc/passwd | sort | uniq

# Count unique entries
sort file.txt | uniq | wc -l

# Print first column then sort
awk '{print $1}' employees.txt | sort

# Count occurrences
sort file.txt | uniq -c

# Find top 10 IPs with failed SSH attempts
cat /var/log/auth.log | grep "Failed" | awk '{print $11}' | sort | uniq -c | sort -rn | head -10

# Find unique IP addresses in a log
awk '{print $1}' access.log | sort | uniq

# Backup a project / rename a log file
cp -r myproject/ backup/
mv app.log app.log.old

# View a large log file
less /var/log/syslog
```

### jq — JSON on the Command Line (Essential for Cloud and Kubernetes Work)

```bash
echo '{"name":"app","ports":[80,443],"env":{"tier":"prod"}}' > a.json
jq . a.json                              # pretty-print
jq -r '.name' a.json                     # -r = raw string (no quotes)
jq '.ports[]' a.json                     # iterate an array
jq '.ports | length' a.json
jq -c '.' a.json                         # compact one-line output (log pipelines)
jq --arg t prod '.env.tier == $t' a.json # pass a shell variable in
jq -e '.name == "app"' a.json            # -e: exit status 1 if false/null (scriptable)
jq -s 'map(.n) | add' *.json             # -s slurp many inputs into one array

# Real examples
aws ec2 describe-instances | jq -r '.Reservations[].Instances[] | [.InstanceId, .State.Name, .PrivateIpAddress] | @tsv'
kubectl get pods -o json | jq -r '.items[] | select(.status.phase!="Running") | .metadata.name'
curl -s https://api.github.com/repos/jqlang/jq | jq '{stars: .stargazers_count, lang: .language}'
```

Use `yq` for the same job on YAML (Kubernetes manifests, Pulumi config).

### More Text Utilities

```bash
sort -t, -k2,2nr data.csv       # sort CSV by column 2, numeric, descending
sort -h sizes.txt               # human-numeric: understands 1K < 2M < 3G (use with `du -h`)
sort -V versions.txt            # version sort: 1.9 < 1.10
sort -u file | uniq -d          # uniq -d prints only duplicated lines

comm -12 <(sort a) <(sort b)    # lines in BOTH (sorted inputs; -23 = only in a, -13 = only in b)
join -t, -1 1 -2 1 a.csv b.csv  # SQL-style join on column 1 (both files sorted on it)
paste -d, names.txt ages.txt    # merge files side by side with a comma
paste -sd, ids.txt              # join all lines of one file with commas: 1,2,3
column -t -s, data.csv          # pretty-print as an aligned table
split -l 10000 big.log part_    # split by lines (-b 100M by size)
tac file ; nl file ; rev file   # reverse lines / number lines / reverse characters
fold -w 80 file                 # wrap long lines
tr -d '\r' < win.txt            # strip Windows CRs (or dos2unix)
envsubst < tmpl.conf > out.conf # replace ${VAR} placeholders from the environment (config templating)

xxd file | head                 # hex dump (xxd -r reverses). Also: od -c, hexdump -C
seq 1 5 ; seq -s, 1 5           # number sequences
shuf -n 3 file                  # random lines
timeout 10s ./slow-cmd          # kill after 10 s (exit 124 on timeout)
/usr/bin/time -v ./cmd          # runtime + peak memory (Maximum resident set size) + page faults
```

## Networking

### Essential Networking Commands

#### Connectivity Test

```bash
ping google.com             # Send ICMP packets continuously
ping -c 4 google.com        # Send only 4 packets
ping -i 2 google.com        # Interval 2 seconds between pings
```

#### IP Configuration

```bash
ip addr show                # Show all network interfaces and IPs
ip addr show eth0           # Show specific interface
ip link show                # Show network interfaces and status
hostname -I                 # Display all assigned IP addresses
hostname -i                 # Display host IP address
ifconfig                    # Older alternative (may need net-tools) — deprecated, ip addr preferred
ip -br addr                 # Brief IP address summary
```

#### Routing

```bash
ip route show               # Show routing table
route -n                    # Show routing table (numeric)
netstat -rn                 # Show routing table
traceroute google.com       # Show packet path to destination
tracepath google.com        # Similar to traceroute
```

#### Port and Connection Monitoring

```bash
ss -tulnp                   # Show listening ports (modern)
ss -s                       # Summary statistics
ss -tp                      # TCP connections with process names
ss -tun                     # Show all TCP/UDP connections
netstat -tulnp              # Show listening ports (older)
netstat -i                  # Show network interface statistics
```

#### DNS Lookup

```bash
nslookup google.com         # DNS query
dig google.com              # Detailed DNS query
dig google.com +short       # Show only the IP address
host google.com             # Simple DNS lookup
cat /etc/resolv.conf        # View configured DNS servers
```

#### Test Specific Ports

```bash
nc -zv google.com 443                          # Check if TCP port 443 is open

# Send data to a port
echo "password" | nc -l 12345    # Listen on a port
./suconnect 12345    # On another Terminal

telnet google.com 80                           # Test TCP connection (if installed)
nmap localhost -p 31000-32000                  # Find open ports within a range
cat /etc/bandit_pass/bandit14 | nc localhost 30000   # Submit password to port 30000 on localhost
cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -quiet   # Submit password over SSL/TLS
```

| Part | Meaning |
| --- | --- |
| `openssl` | OpenSSL command-line tool |
| `s_client` | SSL/TLS client |
| `-connect` | Connect to a server |
| `localhost` | This machine |
| `30001` | Server port |
| `-quiet` | reduce/suppress extra TLS connection information |

#### ARP and Interface Statistics

```bash
arp -a                      # Show ARP cache
ip neigh                    # Modern replacement for arp

ip -s link show eth0        # Packet statistics
ethtool eth0                # Display NIC speed, duplex, driver info
```

#### Sockets and Processes Using the Network

```bash
lsof -i                     # List processes using network
lsof -i :80                 # Processes using port 80
fuser 8080/tcp               # Process using TCP port 8080
```

#### Network Services, Hostname and Live Monitoring

```bash
systemctl status NetworkManager    # Check NetworkManager
systemctl status networking        # Check networking service (Debian/Ubuntu)

cat /etc/hosts                     # Local hostname mappings
hostname                           # Display hostname
hostnamectl                        # Show hostname and system information
hostnamectl set-hostname newname   # Change system hostname permanently

watch -n 1 ss -tuln         # Refresh listening ports every second
watch -n 2 ip addr          # Watch IP address changes
```

### curl — Transfer Data from URLs

`curl` is a command-line tool for transferring data to or from URLs. It is commonly used for HTTP/HTTPS requests, APIs, downloading content, and testing web services.

```bash
curl https://example.com             # Fetch a webpage
curl -I https://example.com          # Show HTTP response headers only
curl -o page.html https://example.com # Save output to a specific filename
curl -O https://example.com/file.txt  # Save using the remote filename
```

#### Common Options

| Option | Purpose |
| --- | --- |
| `-I` | Request headers only |
| `-L` | Follow HTTP redirects |
| `-o output.html` | Write the response body to the specified filename |
| `-O` | Save the file using its remote filename |
| `-s` | Run silently and suppress the progress meter |
| `-v` | Display detailed request and connection information, useful for troubleshooting |
| `-H` | Add an HTTP request header |

```bash
curl -L https://example.com
curl -s https://example.com
curl -v https://example.com
curl -H "Content-Type: application/json" https://api.example.com/users     # API example
```

> `curl` is especially useful when you need to inspect HTTP requests, response headers, APIs, or troubleshoot connectivity.

#### Debugging with curl

```bash
curl -sS -o /dev/null -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total} code=%{http_code}\n' https://example.com
curl --resolve example.com:443:203.0.113.10 https://example.com   # test a new server before changing DNS
curl -H 'Host: devops-app.local' http://10.0.0.5/                 # hit an ingress/vhost by IP
curl -X POST -H 'Content-Type: application/json' -d @body.json https://api.example.com/items
curl -H "Authorization: Bearer $TOKEN" https://api.example.com/me
curl --connect-timeout 3 --max-time 10 --retry 3 -fsSL https://example.com/install.sh
curl -k https://self-signed.local    # skip TLS verification: diagnosis only, never in scripts
```

### wget — Download Files

`wget` is primarily used to download files from HTTP, HTTPS, and other supported protocols.

```bash
wget https://example.com/file.tar.gz        # downloads the file to the current directory
wget https://example.com                    # download a file/page
```

#### Common Options

```bash
wget -O output.tar.gz https://example.com/file.tar.gz   # -O saves the download using the specified filename
wget -c https://example.com/large.iso                   # -c resumes a partially completed download
wget -q https://example.com/file.txt                    # -q runs quietly
wget -P /tmp https://example.com/file.txt               # -P specifies the directory in which to save the file
```

### curl vs wget

| Feature | `curl` | `wget` |
| --- | --- | --- |
| HTTP requests/APIs | Excellent | More download-focused |
| Download files | Yes | Yes |
| Resume downloads | Yes | Yes |
| Inspect headers | Very convenient | More limited |
| Recursive downloading | No | Yes |

> Use `curl` when working with HTTP requests and APIs; use `wget` when the main task is downloading files or recursively retrieving web content.

### dig — DNS Lookup

`dig` (Domain Information Groper) is a command-line DNS troubleshooting and lookup tool. It queries DNS servers and displays detailed information about DNS records.

```bash
dig example.com                 # perform a DNS lookup and display the DNS response

dig example.com +short          # Show only the concise answer, such as an IP address
dig example.com A               # Query the IPv4 A record
dig example.com AAAA            # Query the IPv6 AAAA record
dig example.com MX              # Query mail-server (MX) records
dig example.com NS              # Query authoritative name-server (NS) records
dig example.com TXT             # Query TXT records

dig @8.8.8.8 example.com        # Query a specific DNS server
dig -x 8.8.8.8                  # Reverse DNS lookup: find the hostname associated with an IP address

dig +trace example.com          # Trace DNS resolution from the root
dig +stats example.com          # Show query statistics
```

> `dig` is primarily a DNS diagnostic tool. For a quick basic lookup, `host` or `nslookup` may produce simpler output.

### Firewall (ufw / iptables / firewalld)

```bash
# UFW (Ubuntu)
ufw status
ufw allow 80/tcp
ufw allow ssh
ufw deny 3306
ufw enable

# iptables
iptables -L                    # List iptables firewall rules
iptables -L -n                 # List rules (numeric)
iptables -A INPUT -p tcp --dport 80 -j ACCEPT   # Allow port 80
iptables -A INPUT -j DROP      # Drop all other input

# firewalld (RHEL/CentOS)
firewall-cmd --list-all        # Show firewalld configuration
```

### ifconfig vs ip addr

```bash
ifconfig  -> legacy command (net-tools package), still works on many systems but deprecated
ip addr   -> modern replacement (iproute2 package), preferred on current distros

ifconfig eth0            # old way to view interface info
ip addr show eth0        # modern equivalent
```

### Network Configuration That Survives a Reboot

```bash
# Temporary (lost on reboot): good for testing
ip addr add 192.168.1.50/24 dev eth0
ip route add 10.0.0.0/8 via 192.168.1.254
ip route get 8.8.8.8            # which route/interface/source IP would be used? (best routing debug command)
ip link set eth0 up
```

```yaml
# Ubuntu: /etc/netplan/01-static.yaml  (chmod 600)
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
      addresses: [192.168.1.50/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
```

```bash
sudo netplan try      # applies, auto-rolls back in 120 s if you lose connectivity (use this over SSH!)
sudo netplan apply
# RHEL family (NetworkManager)
nmcli con show
nmcli con mod eth0 ipv4.method manual ipv4.addresses 192.168.1.50/24 ipv4.gateway 192.168.1.1 ipv4.dns 1.1.1.1
nmcli con up eth0
```

### ipadmin: IP Address Administration Tools

There is no standard command named `ipadmin`. The tools people usually mean are listed below.

| Task | Linux (`ip`, iproute2) | Solaris / illumos (`ipadm`) | Windows |
| --- | --- | --- | --- |
| Show addresses | `ip addr show` | `ipadm show-addr` | `ipconfig /all`, `Get-NetIPAddress` |
| Show interfaces | `ip link show` | `ipadm show-if` | `Get-NetAdapter` |
| Add a static address | `ip addr add 192.168.1.50/24 dev eth0` | `ipadm create-addr -T static -a 192.168.1.50/24 net0/v4` | `New-NetIPAddress` |
| Remove an address | `ip addr del 192.168.1.50/24 dev eth0` | `ipadm delete-addr net0/v4` | `Remove-NetIPAddress` |
| Bring an interface up/down | `ip link set eth0 up` / `down` | `ipadm enable-if` / `disable-if` | `Enable-NetAdapter` |
| Tune a property | `sysctl net.ipv4.ip_forward=1` | `ipadm set-prop -p forwarding=on ipv4` | registry / `netsh` |

- **FreeIPA** has an `ipa` CLI for central identity administration (`ipa user-add`, `ipa group-add`, `ipa-client-install`). It is covered in the OpenLDAP and Directory Services section.
- **IP address management (IPAM)** of whole networks (tracking subnets, DHCP, DNS) uses tools such as Windows Server IPAM, phpIPAM, or NetBox.

### DHCP on Linux (Client and Server)

**DHCP** (Dynamic Host Configuration Protocol) hands out IP address, subnet mask, gateway, DNS servers and lease time. It uses UDP 67 (server) and UDP 68 (client). The exchange is **DORA**: Discover, Offer, Request, Acknowledge.

#### Lease Lifecycle

| Timer | When | Action |
| --- | --- | --- |
| T1 | 50% of lease | Client unicasts a renew request to its server |
| T2 | 87.5% of lease | Client broadcasts a rebind request to any server |
| Expiry | 100% | Client must stop using the address and restart DORA |

#### Linux as a DHCP Client

| Component | Notes |
| --- | --- |
| NetworkManager | Built-in client, default on desktops and RHEL (`nmcli`) |
| systemd-networkd | Built-in client (`networkctl`), used with netplan |
| `dhcpcd` | Standalone client |
| `dhclient` (ISC) | Legacy client, end of life but still shipped by some distros |
| `udhcpc` | BusyBox client used on Alpine and containers |

```bash
# netplan: dhcp4: true
sudo dhclient -r eth0 && sudo dhclient eth0     # release then renew (dhclient)
sudo nmcli device reapply eth0                  # renew with NetworkManager
sudo networkctl renew eth0                      # renew with systemd-networkd
ip -br addr show eth0                           # confirm the address
journalctl -u systemd-networkd | grep -i dhcp
sudo tcpdump -i eth0 -nn port 67 or port 68     # watch DORA on the wire
```

Lease files: `/var/lib/dhcp/dhclient.leases`, `/var/lib/NetworkManager/*.lease`, `/run/systemd/netif/leases/`.

> A `169.254.x.x` address (APIPA/link-local) means no DHCP server answered. Check the cable, VLAN, DHCP server, and relay.

#### Linux as a DHCP Server

| Server | Notes |
| --- | --- |
| `dnsmasq` | Lightweight DHCP + DNS, common in labs, libvirt, Pi-hole |
| ISC Kea | Modern ISC server, replaces the ISC DHCP server |
| ISC DHCP (`dhcpd`) | Long-standing server, end of life since 2022 |

```text
# /etc/dhcp/dhcpd.conf  (ISC DHCP)
default-lease-time 600;
max-lease-time 7200;
authoritative;
subnet 192.168.1.0 netmask 255.255.255.0 {
  range 192.168.1.100 192.168.1.199;
  option routers 192.168.1.1;
  option domain-name-servers 1.1.1.1, 8.8.8.8;
  option domain-name "lab.local";
}
host printer {
  hardware ethernet aa:bb:cc:dd:ee:ff;
  fixed-address 192.168.1.30;        # reservation
}
```

```text
# /etc/dnsmasq.d/lan.conf  (dnsmasq)
interface=eth1
dhcp-range=192.168.1.100,192.168.1.199,255.255.255.0,12h
dhcp-option=option:router,192.168.1.1
dhcp-option=option:dns-server,192.168.1.1
dhcp-host=aa:bb:cc:dd:ee:ff,printer,192.168.1.30
```

Leases are in `/var/lib/dhcp/dhcpd.leases` or `/var/lib/misc/dnsmasq.leases`. Open UDP 67 on the server firewall.

#### Common DHCP Options

| Option | Meaning |
| --- | --- |
| 1 | Subnet mask |
| 3 | Router (default gateway) |
| 6 | DNS servers |
| 15 | Domain name |
| 42 | NTP servers |
| 51 | Lease time |
| 66 / 67 | TFTP server name / boot file name (PXE network boot, see TFTP in the networking guide) |
| 119 | DNS search list |
| 121 | Classless static routes |

#### Relay, Security and Troubleshooting

- **DHCP relay** (`dhcrelay`, or `ip helper-address` on routers) forwards broadcasts to a server on another subnet.
- **Rogue DHCP server** is a classic cause of "some PCs get a wrong gateway". Defend with **DHCP snooping** on switches. Detect with `sudo nmap --script broadcast-dhcp-discover`.
- Only one authoritative server should serve a subnet, unless a failover pair is configured.

### DNS: What Your Apps See vs What dig Sees

```bash
getent hosts example.com     # uses nsswitch.conf order (files -> dns): what applications actually get
dig example.com              # talks to DNS directly, ignores /etc/hosts and nsswitch
resolvectl status            # per-interface DNS servers (systemd-resolved)
resolvectl query example.com
ls -l /etc/resolv.conf       # often a symlink to the 127.0.0.53 stub resolver
```

> If `dig` works but the app fails (or the reverse), the difference is `/etc/hosts`, `nsswitch.conf`, search domains, or a local resolver. In Kubernetes, `ndots:5` in `resolv.conf` makes short names trigger several lookups before the real one.

### Packet Capture, Path, and Socket Triage

```bash
sudo tcpdump -i any -nn -c 50 'tcp port 443 and host 10.0.0.5'   # -nn: no DNS/port name lookups
sudo tcpdump -i any -nn port 53                                  # is DNS leaving the box?
sudo tcpdump -i eth0 -w cap.pcap                                 # save for Wireshark
mtr -rwc 20 example.com                                          # traceroute + ping stats per hop
ss -ltnp 'sport = :8080'                                         # who listens on 8080
ss -tn state established '( dport = :5432 )'                     # live connections to Postgres
ss -tan | awk 'NR>1{print $1}' | sort | uniq -c                  # count of sockets by TCP state
```

### Layer-by-Layer Troubleshooting Ladder

| Step | Question | Command |
| --- | --- | --- |
| 1 | Is the link up? | `ip -br link` |
| 2 | Do I have an IP? | `ip -br addr` |
| 3 | Where does traffic go? | `ip route get <dst>` |
| 4 | Is the host reachable? | `ping`, `mtr` |
| 5 | Does the name resolve (as apps see it)? | `getent hosts <name>` |
| 6 | Is the port reachable? | `nc -zv host port` |
| 7 | Does the app answer? | `curl -v` |
| Server side | Listening on the right interface? | `ss -ltnp` — `127.0.0.1:8080` is **not** reachable from outside, `0.0.0.0:8080` is |

### Forwarding, NAT, and Port Exhaustion

```bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -s 10.0.1.0/24 -o eth0 -j MASQUERADE   # what a NAT instance / cloud NAT gateway does
nft list ruleset                       # nftables is the modern backend; `iptables` is often a shim over it
sysctl net.ipv4.ip_local_port_range   # ephemeral ports (default 32768-60999)
```

> `Cannot assign requested address` on outbound connections = ephemeral-port exhaustion (many short connections to one destination, often behind NAT). Check `ss -s` for TIME\_WAIT counts, reuse connections (keep-alive/pooling) before touching kernel tunables.

### File Transfer (scp / rsync)

#### scp — Secure Copy

`scp` copies files between machines over SSH. It is useful for straightforward file transfers when an SSH connection is available.

```bash
scp file.txt user@server:/path/               # copy a local file to a server
scp user@server:/path/file.txt .              # copy a remote file to the local machine
scp -r folder/ user@server:/path/             # copy a directory recursively
scp -P 2222 file.txt user@server:/path/       # use a custom SSH port
scp -i ~/.ssh/id_ed25519 file.txt user@server:/path/   # use a specific SSH private key
```

| Option | Purpose |
| --- | --- |
| `-r` | Copy directories recursively |
| `-P` | Specify SSH port |
| `-i` | Use a specific private key |
| `-p` | Preserve file modification times and modes |
| `-q` | Suppress progress information |

#### rsync — Synchronize Files

`rsync` synchronizes files and directories between locations. It is especially useful for backups and repeated transfers because it can transfer only the changes that are needed.

```bash
rsync -av source/ user@server:/destination/

rsync -a source/ destination/              # -a archive mode: preserves important file attributes and recursively copies directories
rsync -v source/ destination/              # -v shows what is being transferred
rsync -z source/ user@server:/destination/ # -z compresses data during transfer
rsync -n -av source/ destination/          # -n dry run: shows what would happen without changing the destination
rsync -av --delete source/ destination/    # --delete removes destination files that no longer exist in the source
```

> `--delete` is powerful and potentially destructive. Use a dry run first:
>
> ```bash
> rsync -avn --delete source/ destination/
> ```

#### scp vs rsync

| Feature | `scp` | `rsync` |
| --- | --- | --- |
| Simple file copy | Yes | Yes |
| Directory transfer | Yes | Yes |
| Incremental synchronization | No | Yes |
| Dry run | No | Yes |
| Efficient repeated backups | Basic | Excellent |
| SSH support | Yes | Yes |

> Use `scp` for a simple one-time copy. Use `rsync` when repeatedly synchronizing directories or creating backups.

### Apache HTTP Server — httpd and httpd.conf

Apache HTTP Server is web-server software that serves web pages over HTTP and HTTPS.

- `httpd` — the Apache server executable name commonly used on RHEL, CentOS, and Fedora.
- `apache2` — the usual service and executable naming on Ubuntu/Debian.
- `httpd.conf` — a main Apache configuration filename commonly used on RHEL-based distributions. Ubuntu/Debian typically uses `/etc/apache2/apache2.conf` and additional files under `/etc/apache2/`.

**1. Install Apache**

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install apache2

# RHEL/Fedora-family systems
sudo dnf install httpd
```

**2. Start and enable the service**

```bash
# Ubuntu/Debian
sudo systemctl enable --now apache2
sudo systemctl status apache2

# RHEL-based systems
sudo systemctl enable --now httpd
sudo systemctl status httpd
```

**3. Locate and inspect the configuration**

```bash
# Ubuntu/Debian
sudo nano /etc/apache2/apache2.conf

# RHEL-based systems
sudo nano /etc/httpd/conf/httpd.conf
```

Always check which distribution and configuration layout you are using before editing files.

**4. Create a simple web page**

```bash
# Ubuntu/Debian
echo '<h1>Hello from Apache</h1>' | \
sudo tee /var/www/html/index.html
```

On a default Ubuntu/Debian installation, `/var/www/html/` is the standard document root.

**5. Test the server**

```bash
curl -I http://localhost
sudo apache2ctl configtest    # Ubuntu/Debian
sudo httpd -t                 # RHEL-based systems
```

Open `http://localhost` in a browser on the server, or use the server's reachable IP address from another machine. Remote access may require firewall rules and network configuration.

**6. Apply configuration changes**

```bash
# Ubuntu/Debian
sudo apache2ctl configtest && sudo systemctl reload apache2

# RHEL-based systems
sudo httpd -t && sudo systemctl reload httpd
```

> `httpd.conf` is a configuration file, not a command. Make a backup before editing, test the configuration, and only reload the service after the test succeeds. HTTPS additionally requires TLS configuration and a certificate.

## Samba (SMB/CIFS File Sharing)

**Samba** is the open-source implementation of the **SMB/CIFS** protocol on Linux and Unix. It lets Linux share files and printers with Windows (`\\server\share`), act as a Windows file server, join an Active Directory domain as a member, or even act as an AD domain controller. Windows uses the same protocol natively (see **LAN and Workgroup Networking** in the Windows guide).

### Samba Components

| Component | Role | Ports | Service name (Debian / RHEL) |
| --- | --- | --- | --- |
| `smbd` | File and print sharing, authentication, authorization | TCP 445 (and 139) | `smbd` / `smb` |
| `nmbd` | NetBIOS name service and browsing | UDP 137, 138 | `nmbd` / `nmb` |
| `winbindd` | Maps AD users and groups to Unix UIDs/GIDs | uses AD ports | `winbind` / `winbind` |
| `samba` (AD DC mode) | Single daemon that replaces the three above for a domain controller | AD ports | `samba-ad-dc` / `samba` |

Client and admin tools: `smbclient`, `smbstatus`, `smbpasswd`, `pdbedit`, `testparm`, `net`, `wbinfo`, `nmblookup`, `smbtree`, `mount.cifs` (package `cifs-utils`).

### smbd Daemon

`smbd` is the main Samba daemon. It listens on TCP 445 (SMB directly over TCP) and TCP 139 (SMB over NetBIOS), handles authentication and checks share permissions. It **forks one process per client connection**, so `ps aux | grep smbd` shows several processes.

```bash
sudo systemctl enable --now smbd nmbd          # Debian / Ubuntu
sudo systemctl enable --now smb nmb            # RHEL family
sudo smbstatus                                 # connected users, locked files, shares in use
sudo smbcontrol all reload-config              # reload smb.conf without disconnecting users
sudo journalctl -u smbd -f ; sudo tail -f /var/log/samba/log.smbd
```

### Installation and Basic Share

```bash
sudo apt install samba smbclient cifs-utils            # Debian / Ubuntu
sudo dnf install samba samba-client cifs-utils         # RHEL family
```

```ini
# /etc/samba/smb.conf
[global]
   workgroup = WORKGROUP
   server string = File Server
   security = user
   server role = standalone server
   server min protocol = SMB2
   map to guest = never
   log file = /var/log/samba/log.%m
   max log size = 1000

[projects]
   path = /srv/samba/projects
   browseable = yes
   read only = no
   valid users = @devs
   force group = devs
   create mask = 0660
   directory mask = 2770
```

```bash
sudo mkdir -p /srv/samba/projects
sudo groupadd devs && sudo chgrp devs /srv/samba/projects && sudo chmod 2770 /srv/samba/projects
sudo useradd -M -s /usr/sbin/nologin alice && sudo usermod -aG devs alice   # Linux account must exist
sudo smbpasswd -a alice                  # create the SAMBA password (separate database)
sudo pdbedit -L                          # list Samba users
testparm                                 # validate smb.conf (always run before reload)
sudo smbcontrol all reload-config
```

- Samba keeps its **own password database** (tdbsam by default). A Linux password is not automatically a Samba password.
- Effective access is the **intersection** of share-level settings (`valid users`, `read only`) and Linux file permissions. This mirrors Windows share permissions combined with NTFS.
- Server roles: **standalone server**, **domain member** (`security = ads`, see Winbind below), **AD domain controller** (`samba-tool domain provision`).

### Firewall and SELinux

```bash
sudo ufw allow samba                                      # Ubuntu
sudo firewall-cmd --permanent --add-service=samba && sudo firewall-cmd --reload   # RHEL
sudo semanage fcontext -a -t samba_share_t "/srv/samba(/.*)?" && sudo restorecon -Rv /srv/samba
sudo setsebool -P samba_enable_home_dirs on               # allow [homes] shares
```

### Accessing Shares

```bash
smbclient -L //server -U alice               # list shares
smbclient //server/projects -U alice         # FTP-like prompt: ls, get, put, cd
sudo mount -t cifs //server/projects /mnt/projects -o credentials=/root/.smbcred,uid=1000,gid=1000,vers=3.0
# /etc/fstab
//server/projects  /mnt/projects  cifs  credentials=/root/.smbcred,uid=1000,gid=1000,_netdev,nofail  0  0
# /root/.smbcred (chmod 600):  username=alice  /  password=...  /  domain=WORKGROUP
```

From Windows: `\\server\projects` or `net use Z: \\server\projects /user:alice`.

### SMB Protocol Versions

| Version | Notes |
| --- | --- |
| SMB1 / CIFS | Insecure (EternalBlue/WannaCry), disabled by default in current Samba and Windows. Keep it off |
| SMB 2.x | Faster, fewer round trips |
| SMB 3.x | Encryption (`smb encrypt = required`), signing, multichannel, transparent failover |

### NetBIOS

**NetBIOS** (Network Basic Input/Output System) is an old API and set of services for naming and session handling on LANs. Over TCP/IP it is called **NetBT** (RFC 1001/1002).

| Service | Port | Purpose |
| --- | --- | --- |
| Name service | UDP 137 | Register and resolve NetBIOS names (broadcast or WINS) |
| Datagram service | UDP 138 | Connectionless messages, browsing announcements |
| Session service | TCP 139 | Connection-oriented transport for SMB |

- NetBIOS names are **16 characters**: 15 for the name plus a suffix byte for the service (`<00>` workstation, `<20>` file server, `<1B>` domain master browser).
- Resolution order on Windows for short names: DNS cache and `hosts`, then DNS, then LLMNR / NetBIOS (broadcast or WINS).
- Modern SMB uses TCP 445 directly and **does not need NetBIOS**. In AD domains, DNS replaces NetBIOS and `nmbd` is not required.
- **Security:** NetBIOS leaks host and domain names, and NBT-NS and LLMNR poisoning (for example the Responder tool) steals credentials. Disable NetBIOS over TCP/IP and LLMNR where not needed.

```bash
nmblookup -A 192.168.1.20        # NetBIOS name table of a host
nmblookup SERVER                 # resolve a NetBIOS name
sudo apt install nbtscan && nbtscan 192.168.1.0/24    # sweep a subnet
```

```ini
# smb.conf: stop advertising / listening for NetBIOS
disable netbios = yes
smb ports = 445
```

### Winbind

**Winbind** (`winbindd`) lets a Linux machine use **Active Directory** accounts. It maps Windows SIDs to Unix UIDs/GIDs and plugs into **NSS** (`getent`, `id`) and **PAM** (login, ssh). It is required when Samba is a **domain member file server**.

```ini
# smb.conf: domain member
[global]
   workgroup = CORP
   realm = CORP.EXAMPLE.COM
   security = ads
   idmap config * : backend = tdb
   idmap config * : range = 3000-7999
   idmap config CORP : backend = rid
   idmap config CORP : range = 10000-999999
   winbind use default domain = yes
   winbind enum users = no
   winbind enum groups = no
   template shell = /bin/bash
   template homedir = /home/%U
```

```text
# /etc/nsswitch.conf
passwd:  files winbind
group:   files winbind
```

```bash
sudo apt install winbind libnss-winbind libpam-winbind krb5-user     # Debian / Ubuntu
sudo dnf install samba-winbind samba-winbind-clients krb5-workstation   # RHEL
sudo net ads join -U Administrator          # join the domain
sudo net ads testjoin                       # verify the machine account
sudo systemctl restart smbd winbind
wbinfo -t                                   # trust secret OK?
wbinfo -u ; wbinfo -g                       # list domain users / groups
wbinfo -a 'jsmith%Password'                 # test authentication
getent passwd jsmith ; id jsmith            # NSS resolution
```

| idmap backend | Behavior |
| --- | --- |
| `tdb` | Allocates IDs locally. Different on every server (default `*` domain) |
| `rid` | Calculates IDs from the SID, **identical on every server** with the same range |
| `ad` | Reads `uidNumber` / `gidNumber` from AD (RFC 2307 attributes) |
| `autorid` | Auto-assigns ranges per domain |

> Joining needs working **DNS** pointing at a domain controller, a clock within 5 minutes of the DC (Kerberos), and a valid `/etc/krb5.conf`. On RHEL/Fedora family servers that are *not* file servers, **SSSD + realmd** (`realm join`) is usually simpler.

### Samba Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| `NT_STATUS_LOGON_FAILURE` | Wrong password or user not added with `smbpasswd -a` |
| `NT_STATUS_ACCESS_DENIED` | `valid users`, Linux file permissions, or SELinux label (`ls -Z`, `ausearch -m avc`) |
| `NT_STATUS_BAD_NETWORK_NAME` | Share name does not exist (`testparm -s`) |
| `NT_STATUS_CONNECTION_REFUSED` / timeout | `smbd` not running or firewall blocking TCP 445 |
| `protocol negotiation failed` | Version mismatch. Set `client min protocol` / `server min protocol` (do not re-enable SMB1 casually) |
| Share not visible in Windows Network | Browsing needs `nmbd`/NetBIOS or WSDD. Connect directly with `\\server\share` |
| Changes ignored | Run `testparm`, then `smbcontrol all reload-config` |

## Kerberos Authentication

**Kerberos** is a network authentication protocol that uses **tickets** issued by a trusted third party, so passwords are never sent across the network and a user signs in **once** (single sign-on). It was developed at MIT. **Active Directory** uses Kerberos v5, and on Linux the common implementations are **MIT Kerberos** and **Heimdal**.

### Key Terms

| Term | Meaning |
| --- | --- |
| Realm | Administrative domain, written UPPERCASE (`EXAMPLE.COM`). In AD it matches the DNS domain |
| Principal | Identity in the realm: `alice@EXAMPLE.COM` (user), `host/web1.example.com@EXAMPLE.COM` (service) |
| KDC | Key Distribution Center: runs the **AS** and **TGS** on a server |
| AS | Authentication Service: checks the user, issues a TGT |
| TGS | Ticket Granting Service: issues service tickets |
| TGT | Ticket Granting Ticket: proof you authenticated, valid for hours (encrypted with the `krbtgt` key) |
| Service ticket | Ticket for one specific service |
| Keytab | File holding a service's keys (acts like a password for services). Protect it |
| Credential cache | Where tickets are stored for the logged-in user (file, KEYRING, or KCM) |
| SPN | Service Principal Name, the identity of a service (`HTTP/web1.example.com`) |

### Authentication Flow

```text
Client                         KDC (AS + TGS)                    Service
  |--- AS-REQ (user) ----------------->|                            |
  |<-- AS-REP (TGT + session key) -----|     password-derived key   |
  |--- TGS-REQ (TGT + service name) -->|                            |
  |<-- TGS-REP (service ticket) -------|                            |
  |--- AP-REQ (service ticket + authenticator) -------------------->|
  |<-- AP-REP (optional, mutual authentication) -------------------|
```

- The TGT is **encrypted so the user cannot read it**, and the session key is protected with a key derived from the user's password.
- The **authenticator** (timestamp) prevents replay. That is why **clocks must be within 5 minutes**.
- Ports: **88** TCP/UDP (KDC), **464** (password change, `kpasswd`), **749** (`kadmin`). Clients find KDCs through DNS SRV records (`_kerberos._udp`).

### Client Configuration

```ini
# /etc/krb5.conf
[libdefaults]
    default_realm = EXAMPLE.COM
    dns_lookup_kdc = true
    dns_lookup_realm = false
    rdns = false
    forwardable = true
    ticket_lifetime = 24h
    renew_lifetime = 7d

[realms]
    EXAMPLE.COM = {
        kdc = kdc1.example.com
        admin_server = kdc1.example.com
    }

[domain_realm]
    .example.com = EXAMPLE.COM
    example.com  = EXAMPLE.COM
```

### User Commands

```bash
kinit alice                        # get a TGT (prompts for the password)
klist                              # list tickets in the credential cache
klist -e                           # show encryption types
kinit -R                           # renew a renewable ticket
kdestroy                           # delete tickets (log out of Kerberos)
kpasswd                            # change password
kvno host/web1.example.com         # request a service ticket and show its key version
klist -k /etc/krb5.keytab          # list the principals in a keytab
kinit -kt /etc/krb5.keytab host/web1.example.com@EXAMPLE.COM    # service login with keytab
KRB5_TRACE=/dev/stderr kinit alice # verbose trace for troubleshooting
```

### Running an MIT KDC (Overview)

```bash
sudo apt install krb5-kdc krb5-admin-server krb5-user       # Debian / Ubuntu
sudo dnf install krb5-server krb5-workstation               # RHEL family
sudo krb5_newrealm                                          # Debian: create the realm database
sudo kdb5_util create -s -r EXAMPLE.COM                     # RHEL family
sudo kadmin.local -q "addprinc admin/admin"
sudo kadmin.local -q "addprinc -randkey host/web1.example.com"
sudo kadmin.local -q "ktadd -k /etc/krb5.keytab host/web1.example.com"
sudo kadmin.local -q "listprincs"
sudo systemctl enable --now krb5-kdc krb5-admin-server      # krb5kdc / kadmin on RHEL
```

The `kadm5.acl` file controls who may administer principals. The realm database is the most sensitive file on the system, so back it up and restrict access.

### Kerberos-Enabled Services

| Service | How |
| --- | --- |
| SSH | `GSSAPIAuthentication yes` in `sshd_config`, `ssh -K user@host` forwards the ticket |
| NFSv4 | Mount option `sec=krb5` (auth), `krb5i` (integrity), `krb5p` (privacy/encryption) |
| Apache / Nginx | `mod_auth_gssapi` (SPNEGO) |
| PostgreSQL | `gss` method in `pg_hba.conf` |
| Samba | AD member server uses Kerberos for client authentication |
| Hadoop, Kafka | Strong Kerberos support for service identity |

### Joining Linux to Active Directory

```bash
sudo apt install realmd sssd sssd-tools adcli krb5-user packagekit      # Debian / Ubuntu
sudo dnf install realmd sssd oddjob oddjob-mkhomedir adcli krb5-workstation
realm discover corp.example.com
sudo realm join -U Administrator corp.example.com
id jsmith@corp.example.com
sudo realm permit jsmith@corp.example.com        # allow only chosen users to log in
```

### Kerberos Troubleshooting

| Error | Cause and fix |
| --- | --- |
| `Clock skew too great` | Clocks differ by more than 5 minutes. Fix NTP |
| `Cannot find KDC for realm` | DNS or `krb5.conf` wrong. Check SRV records and firewall port 88 |
| `Preauthentication failed` | Wrong password |
| `Client not found in Kerberos database` | Principal does not exist (typo or wrong realm) |
| `Server not found in Kerberos database` | Missing SPN/principal, or wrong hostname (check `rdns = false`, DNS forward and reverse records) |
| `Decrypt integrity check failed` | Keytab out of date (key version `kvno` mismatch) after a password change |
| `KDC has no support for encryption type` | Enctype mismatch (for example RC4 disabled). Align enctypes |
| Ticket expired | Run `kinit` again, or renew with `kinit -R` |

### Security Notes

- Treat keytabs like passwords: `chmod 600`, owned by the service user.
- Attacks to know: **Kerberoasting** (offline cracking of service ticket hashes for weak service-account passwords), **AS-REP roasting**, **Pass-the-Ticket**, **Golden Ticket** (forged TGT using the `krbtgt` key).
- Defenses: long random service passwords (or gMSA), AES encryption types only, resetting `krbtgt` twice after compromise, monitoring ticket requests.

| Protocol | Characteristics |
| --- | --- |
| Kerberos | Ticket-based, mutual authentication, needs time sync and DNS |
| NTLM | Challenge-response fallback, weaker, no mutual authentication |
| LDAP simple bind | Sends the password to the directory (needs TLS) |

## OpenLDAP and Directory Services

**LDAP** (Lightweight Directory Access Protocol, RFC 4511) is a protocol for reading and updating a **directory**: a read-optimized, hierarchical database of users, groups, hosts and other objects. **OpenLDAP** is the open-source LDAP implementation. Its server daemon is **`slapd`**.

| Item | Value |
| --- | --- |
| Ports | 389 (LDAP, with StartTLS), 636 (LDAPS), 3268 / 3269 (AD Global Catalog) |
| Server | `slapd` |
| Client tools | `ldapsearch`, `ldapadd`, `ldapmodify`, `ldapdelete`, `ldappasswd`, `ldapwhoami` (package `ldap-utils` / `openldap-clients`) |
| Data format | **LDIF** (LDAP Data Interchange Format, plain text) |

> Red Hat Enterprise Linux 8 and later no longer ship the OpenLDAP *server*. Use **389 Directory Server** or **FreeIPA** there. The client libraries and tools remain available.

### Data Model

```text
dc=example,dc=com                        <- base DN / suffix
├── ou=People
│   ├── uid=alice,ou=People,dc=example,dc=com
│   └── uid=bob,ou=People,dc=example,dc=com
└── ou=Groups
    └── cn=devs,ou=Groups,dc=example,dc=com
```

| Term | Meaning |
| --- | --- |
| Entry | One object in the tree (a user, a group) |
| DN | Distinguished Name: full path of an entry (`uid=alice,ou=People,dc=example,dc=com`) |
| RDN | Relative DN: the leftmost part (`uid=alice`) |
| Attribute | Named value (can be multi-valued): `mail`, `uidNumber` |
| objectClass | Defines which attributes an entry must or may have (structural, auxiliary, abstract) |
| Schema | Collection of objectClasses and attributes (`core`, `cosine`, `inetorgperson`, `nis`) |

| Common attribute | Meaning |
| --- | --- |
| `dc` / `ou` / `cn` | Domain component / organizational unit / common name |
| `uid` / `sn` / `mail` | Login name / surname / email |
| `userPassword` | Password hash (`{SSHA}`, `{CRYPT}`, `{ARGON2}`) |
| `uidNumber` / `gidNumber` / `homeDirectory` / `loginShell` | POSIX account attributes (`posixAccount`) |
| `memberUid` / `member` | Group membership |

### LDIF Example

```text
dn: ou=People,dc=example,dc=com
objectClass: organizationalUnit
ou: People

dn: uid=alice,ou=People,dc=example,dc=com
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
cn: Alice Smith
sn: Smith
uid: alice
uidNumber: 10001
gidNumber: 10001
homeDirectory: /home/alice
loginShell: /bin/bash
mail: alice@example.com
userPassword: {SSHA}generated-with-slappasswd
```

### Installation and Configuration

```bash
sudo apt install slapd ldap-utils                 # Debian / Ubuntu
sudo dpkg-reconfigure slapd                       # set the domain, base DN, admin password
sudo slappasswd -s 'S3cret!'                      # generate a password hash for LDIF
sudo ldapsearch -Y EXTERNAL -H ldapi:/// -b cn=config dn      # admin access over the local socket
slapcat -n 1 > backup.ldif                        # export the database (backup)
sudo systemctl enable --now slapd
```

- Modern OpenLDAP is configured **online** through `cn=config` (OLC, stored under `/etc/ldap/slapd.d/`). The old `slapd.conf` is deprecated.
- The default database backend is **MDB** (`olcDatabase={1}mdb`).
- `slapadd` and `slapcat` work on the files directly, so stop `slapd` first for `slapadd`.

### Client Tools and Search Filters

```bash
ldapsearch -x -H ldap://ldap.example.com -b "dc=example,dc=com" \
  -D "cn=admin,dc=example,dc=com" -W "(uid=alice)" cn mail
ldapsearch -x -LLL -b "dc=example,dc=com" "(&(objectClass=posixAccount)(uid=a*))" uid uidNumber
ldapadd -x -D "cn=admin,dc=example,dc=com" -W -f users.ldif
ldapmodify -x -D "cn=admin,dc=example,dc=com" -W -f change.ldif
ldappasswd -x -D "cn=admin,dc=example,dc=com" -W -S "uid=alice,ou=People,dc=example,dc=com"
ldapdelete -x -D "cn=admin,dc=example,dc=com" -W "uid=alice,ou=People,dc=example,dc=com"
ldapwhoami -x -ZZ -H ldap://ldap.example.com -D "uid=alice,ou=People,dc=example,dc=com" -W
```

| Filter | Meaning |
| --- | --- |
| `(uid=alice)` | Equality |
| `(uid=a*)` | Wildcard |
| `(&(a=1)(b=2))` / `(\|(a=1)(b=2))` / `(!(a=1))` | AND / OR / NOT |
| `(uidNumber>=10000)` | Comparison |

### Using LDAP for Linux Logins (SSSD)

```ini
# /etc/sssd/sssd.conf   (chmod 600, owned by root)
[sssd]
services = nss, pam
domains = LDAP

[domain/LDAP]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldaps://ldap.example.com
ldap_search_base = dc=example,dc=com
ldap_tls_reqcert = demand
cache_credentials = true
```

```text
# /etc/nsswitch.conf
passwd:  files sss
group:   files sss
```

Other uses: login for Jenkins, GitLab, Grafana, Nextcloud, VPNs and mail servers, central SSH public keys (`sshPublicKey` with `AuthorizedKeysCommand`), address books.

### Security and Operations

- Use **TLS** (StartTLS on 389 or LDAPS on 636). A simple bind over plain LDAP sends the password in clear text.
- Disable anonymous binds. Restrict who can read `userPassword` with ACLs (`olcAccess`).
- Index frequently searched attributes (`olcDbIndex: uid eq`).
- Replication: **syncrepl** (provider/consumer, or multi-provider).
- Back up with `slapcat`.

| Error | Cause |
| --- | --- |
| `ldap_bind: Invalid credentials (49)` | Wrong DN or password |
| `No such object (32)` | Wrong base DN or missing entry |
| `Can't contact LDAP server (-1)` | Firewall, wrong URI, or TLS/certificate problem |
| `Insufficient access (50)` | ACL denies the operation |
| `Strong(er) authentication required (8)` | Server demands TLS |

### OpenLDAP versus Active Directory

| Item | OpenLDAP | Active Directory |
| --- | --- | --- |
| Nature | Pure LDAP directory server | LDAP + Kerberos + DNS + Group Policy + replication |
| Authentication | LDAP bind (add Kerberos separately) | Kerberos and NTLM built in |
| Windows client management | None | Group Policy, domain join |
| Flexibility / cost | Highly flexible, free | Integrated, licensed with Windows Server |

### FreeIPA

**FreeIPA** (Red Hat IdM) bundles **389 Directory Server (LDAP) + MIT Kerberos + a certificate authority + DNS + SSSD client integration** into one Linux identity-management platform.

```bash
sudo ipa-server-install                       # set up the server
sudo ipa-client-install                       # join a Linux client
kinit admin
ipa user-add alice --first=Alice --last=Smith
ipa group-add devs ; ipa group-add-member devs --users=alice
ipa hbacrule-add allow_ssh                    # host-based access control
```

## Archives & Compression

### tar — Tape Archive

Bundles multiple files into a single archive (and optionally compresses it).

| Flag | Meaning |
| --- | --- |
| `-c` | Create archive |
| `-x` | Extract archive |
| `-v` | Verbose (show progress) |
| `-f` | Specify filename |
| `-z` | Compress with gzip (.gz) |
| `-j` | Compress with bzip2 (.bz2) |
| `-J` | Compress with xz (.xz) |
| `-t` | List contents without extracting |
| `-C` | Extract to specific directory |

```bash
# Create archives
tar -cvf backup.tar /home/user           # Plain archive
tar -czvf backup.tar.gz /home/user       # Gzip compressed
tar -cjvf backup.tar.bz2 /home/user      # Bzip2 (smaller, slower)

# Extract archives
tar -xvf backup.tar                      # Extract in current dir
tar -xzvf backup.tar.gz                  # Extract gzip archive
tar -xvf backup.tar -C /tmp/restore/     # Extract to specific dir

# View contents without extracting
tar -tvf backup.tar.gz

# Append to existing archive
tar -rvf backup.tar newfile.txt

# Extract specific file from archive
tar -xvf backup.tar home/user/file.txt
```

### zip / unzip

```bash
zip archive.zip file1.txt file2.txt      # create zip
zip -r archive.zip folder/               # zip a directory recursively
unzip archive.zip                        # extract
unzip -l archive.zip                     # list contents without extracting
unzip archive.zip -d /target/dir/        # extract to specific directory
```

### gunzip / bunzip2

- **gunzip**: decompresses Gzip (`.gz`) files, compressed with `gzip`
- **bunzip2**: decompresses Bzip2 (`.bz2`) files, compressed with `bzip2`

```bash
mv data data.gz
gunzip data.gz

mv data data.bz2
bunzip2 data.bz2
```

Check the file type first to know which to use:

```bash
file data
# data: gzip compressed data     -> use gunzip data.gz
# data: bzip2 compressed data    -> use bunzip2 data.bz2
```

| Command | File Extension | Used For |
| --- | --- | --- |
| `gunzip` | `.gz` | Gzip-compressed files |
| `bunzip2` | `.bz2` | Bzip2-compressed files |

## Package Management

### apt vs apt-get — What Do They Mean?

Both `apt` and `apt-get` manage software packages on Debian-based Linux distributions such as Ubuntu. They download package information, install software, and handle dependencies.

**1. `sudo apt-get update` vs `sudo apt update`**

```bash
sudo apt-get update
sudo apt update
```

- `sudo` — runs the command with administrative privileges.
- `apt` / `apt-get` — package management commands.
- `update` — refreshes the local package index from configured repositories. It does not upgrade installed packages.

Both commands serve essentially the same purpose. `apt` is generally preferred for interactive use, while `apt-get` is often used in scripts because its interface is more stable.

**2. `sudo apt install something` vs `sudo apt-get install something`**

```bash
sudo apt install tree
sudo apt-get install tree
```

Both install the requested package (`tree` in this example), along with required dependencies.

- `install` — the operation to perform.
- `tree` — the package name; replace it with the software you need.

**3. What does `&&` mean?**

```bash
sudo apt-get update && sudo apt update
```

The second command runs only if the first succeeds. In this example, both commands refresh package indexes, so running them consecutively is usually redundant.

A more practical example is:

```bash
sudo apt update && sudo apt install tree
```

This refreshes the package index and installs `tree` only if the update succeeds.

**Remember:**

| Command | Purpose |
| --- | --- |
| `apt update` | Refresh package indexes |
| `apt upgrade` | Upgrade installed packages |
| `apt install package` | Install a package |
| `apt remove package` | Remove a package |
| `apt-get update` | Refresh package indexes using the traditional interface |
| `apt-get install package` | Install a package using the traditional interface |

> `apt update` does not mean updating the entire operating system. Use `apt upgrade` to upgrade installed packages.

### apt vs yum / dnf

`apt` and `yum`/`dnf` install, update, and remove software on Linux.

| Feature | `apt` | `yum` / `dnf` |
| --- | --- | --- |
| Distribution | Debian, Ubuntu | RHEL, CentOS, Fedora |
| Package format | `.deb` | `.rpm` |
| Package repos | APT repositories | YUM/DNF repositories |
| Config location | `/etc/apt/` | `/etc/yum.repos.d/` |
| Cache location | `/var/cache/apt/` | `/var/cache/yum/` |

```bash
# apt (Ubuntu/Debian)
apt update                    # Refresh package list
apt upgrade                   # Upgrade all installed packages
apt install nginx             # Install package
apt remove nginx              # Remove package (keep config)
apt purge nginx               # Remove package + config files
apt search "web server"       # Search for packages
apt show nginx                # Show package details
apt list --installed          # List installed packages
apt autoremove                # Remove unused dependencies

# yum/dnf (RHEL/CentOS/Fedora)
yum update                    # Update all packages
yum install nginx             # Install package
yum remove nginx              # Remove package
yum search nginx              # Search packages
yum info nginx                # Package details
dnf install nginx             # dnf is modern replacement for yum
```

### Software Installation Methods

Software on Linux can come from a repository (managed by the package manager) or from a file you download yourself. Which one you use decides who tracks dependencies, updates, and removal.

| Method | Format | Tool | Dependencies Resolved | Typical Use |
| --- | --- | --- | --- | --- |
| Repository install | none (by name) | `apt`, `dnf` | Yes | Default, preferred |
| Debian package | `.deb` | `dpkg`, `apt` | Only with `apt install ./file.deb` | Vendor downloads (Chrome, VS Code, Zoom) |
| RPM package | `.rpm` | `rpm`, `dnf`, `yum` | Only with `dnf install ./file.rpm` | Vendor downloads on RHEL/Fedora |
| Tarball (prebuilt) | `.tar.gz`, `.tar.xz` | `tar` | No | Portable apps (Node.js, Go, JDK) |
| Tarball (source) | `.tar.gz` | `./configure`, `make` | No (install build tools manually) | Custom builds, latest versions |
| Universal packages | Snap, Flatpak, AppImage | `snap`, `flatpak` | Bundled | Distro-independent apps |

> Order of preference: repository → vendor `.deb`/`.rpm` → prebuilt tarball → build from source. The further down the list, the more you must track yourself.

### Downloading Packages

```bash
wget https://example.com/app_1.0_amd64.deb         # Download to current directory
curl -LO https://example.com/app_1.0_amd64.deb     # -L follow redirects, -O keep remote filename
wget -c https://example.com/large.rpm              # Resume an interrupted download
```

#### Verifying Downloads

Always check integrity before installing, especially for software from outside the official repositories.

```bash
sha256sum app_1.0_amd64.deb                  # Compare output with the checksum on the vendor's site
sha256sum -c app.sha256                      # Verify against a checksum file
gpg --verify app.tar.gz.sig app.tar.gz       # Verify a signature (needs the vendor's public key imported)
```

> A matching checksum proves the file was not corrupted or altered in transit, provided the checksum itself came from a trusted source.

#### Checking System Architecture

Download the package built for your CPU architecture.

```bash
uname -m                      # x86_64, aarch64, armv7l
dpkg --print-architecture     # amd64, arm64 (Debian/Ubuntu)
```

| `uname -m` | Package Name Usually Says |
| --- | --- |
| `x86_64` | `amd64`, `x86_64` |
| `aarch64` | `arm64`, `aarch64` |

### Installing .deb Packages

`.deb` is the package format for Debian, Ubuntu, Linux Mint, and related distributions.

#### Inspect Before Installing

```bash
dpkg-deb -I app_1.0_amd64.deb      # Package info: name, version, dependencies
dpkg-deb -c app_1.0_amd64.deb      # List files the package will install
```

#### Install

```bash
sudo apt install ./app_1.0_amd64.deb    # Recommended: resolves dependencies automatically
sudo dpkg -i app_1.0_amd64.deb          # Low-level install: does NOT fetch dependencies
sudo apt -f install                     # Fix broken dependencies left by dpkg -i
```

> The `./` in `apt install ./app.deb` is required. Without it, `apt` searches repositories for a package literally named `app.deb`.

#### Query and Manage

```bash
dpkg -l                        # List all installed packages
dpkg -l | grep app             # Check if a package is installed
dpkg -s app                    # Status and details of an installed package
dpkg -L app                    # List files installed by the package
dpkg -S /usr/bin/app           # Which package owns this file
sudo apt remove app            # Remove package, keep configuration
sudo apt purge app             # Remove package and configuration
sudo dpkg -r app               # Low-level remove
sudo dpkg -P app               # Low-level purge
```

### Installing .rpm Packages

`.rpm` is the package format for RHEL, CentOS, Rocky, AlmaLinux, Fedora, and openSUSE.

#### Inspect Before Installing

```bash
rpm -qpi app-1.0.x86_64.rpm      # Package info (q = query, p = package file, i = info)
rpm -qpl app-1.0.x86_64.rpm      # List files in the package
rpm -K app-1.0.x86_64.rpm        # Check signature and integrity
```

#### Install

```bash
sudo dnf install ./app-1.0.x86_64.rpm     # Recommended: resolves dependencies
sudo yum install ./app-1.0.x86_64.rpm     # Older systems
sudo rpm -ivh app-1.0.x86_64.rpm          # Low-level: i = install, v = verbose, h = hash progress bar
sudo rpm -Uvh app-1.0.x86_64.rpm          # Upgrade (installs if not present)
```

#### Query and Manage

```bash
rpm -qa                        # List all installed packages
rpm -qa | grep app             # Check if a package is installed
rpm -qi app                    # Details of an installed package
rpm -ql app                    # Files installed by the package
rpm -qf /usr/bin/app           # Which package owns this file
sudo dnf remove app            # Remove package
sudo rpm -e app                # Low-level remove
```

### dpkg vs rpm Comparison

| Task | Debian/Ubuntu | RHEL/Fedora |
| --- | --- | --- |
| Install local file | `apt install ./f.deb` | `dnf install ./f.rpm` |
| Low-level install | `dpkg -i` | `rpm -ivh` |
| List installed | `dpkg -l` | `rpm -qa` |
| Files of a package | `dpkg -L pkg` | `rpm -ql pkg` |
| Owner of a file | `dpkg -S file` | `rpm -qf file` |
| Package info | `dpkg -s pkg` | `rpm -qi pkg` |
| Remove | `apt remove pkg` | `dnf remove pkg` |

### Installing .tar.gz Archives

A tarball is just an archive. It carries no dependency information, no install script by default, and no uninstall record, so first check which kind it is.

```bash
tar -tzf app.tar.gz | head       # Peek at the contents without extracting
tar -xzf app.tar.gz              # Extract
cd app-1.0/
ls                               # Look for README, INSTALL, configure, Makefile, bin/
```

| What You See After Extracting | Type | Next Step |
| --- | --- | --- |
| `bin/`, `lib/`, ready-made executable | Prebuilt binary | Move to a permanent location and add to PATH |
| `configure`, `Makefile`, `src/` | Source code | Compile and install |
| `install.sh` | Installer script | Read it first, then run it |

#### Prebuilt Binary Tarball

```bash
tar -xzf node-v20.x-linux-x64.tar.gz
sudo mv node-v20.x-linux-x64 /opt/node                    # Third-party software convention: /opt
sudo ln -s /opt/node/bin/node /usr/local/bin/node         # Make it available in PATH via symlink
node --version
```

Alternative: add the program's `bin/` directory to PATH instead of linking.

```bash
echo 'export PATH="$PATH:/opt/node/bin"' >> ~/.bashrc
source ~/.bashrc
```

#### Source Code Tarball

```bash
sudo apt install build-essential                 # Compiler and make (Debian/Ubuntu)
sudo dnf groupinstall "Development Tools"        # Equivalent on RHEL/Fedora

tar -xzf app-1.0.tar.gz
cd app-1.0/
./configure --prefix=/usr/local                  # Check system, generate Makefile
make -j"$(nproc)"                                # Compile using all CPU cores
sudo make install                                # Copy built files into place
```

| Step | Purpose |
| --- | --- |
| `./configure` | Detects libraries and tools, generates a `Makefile`; fails when dependencies are missing |
| `make` | Compiles the source into binaries |
| `make install` | Copies binaries, libraries, and docs into the `--prefix` directory |
| `make uninstall` | Removes the installed files, only if the project provides this target |

```bash
sudo apt install checkinstall
sudo checkinstall            # Replaces "make install": builds a .deb so the package manager can track and remove it
```

> Software built from source and installed with `make install` is invisible to `apt`/`dnf`. Use `/usr/local` (the default prefix) or `/opt` so it stays separate from packages the system manages.

#### Where Installed Files Typically Go

| Location | Used For |
| --- | --- |
| `/usr/bin`, `/bin` | Files installed by the distribution's package manager |
| `/usr/local/bin` | Programs you install manually (in PATH by default) |
| `/opt/appname` | Self-contained third-party applications |
| `~/.local/bin` | Per-user programs (no root needed) |
| `/etc/appname` | Configuration files |
| `/var/log/appname` | Log files |

### Other Installer Types

```bash
# Self-extracting installers (.run, .sh)
chmod +x installer.run          # Downloaded files are not executable by default
less installer.run              # Read what it does before running
sudo ./installer.run

# AppImage: single portable executable, no install needed
chmod +x App.AppImage
./App.AppImage

# Snap
sudo snap install code --classic
snap list
sudo snap remove code

# Flatpak
flatpak install flathub org.videolan.VLC
flatpak list
flatpak uninstall org.videolan.VLC
```

### Adding Third-Party Repositories

Vendors often provide a repository so that `apt`/`dnf` can install and update their software automatically. This is better than a one-off `.deb` or `.rpm`.

```bash
# Debian/Ubuntu: trust the vendor's signing key, then add the repository
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://example.com/key.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/example.gpg
echo "deb [signed-by=/etc/apt/keyrings/example.gpg] https://example.com/apt stable main" | \
sudo tee /etc/apt/sources.list.d/example.list
sudo apt update
sudo apt install example-app
```

```bash
# RHEL/Fedora: create a repo file
sudo tee /etc/yum.repos.d/example.repo <<'EOF'
[example]
name=Example Repository
baseurl=https://example.com/rpm
enabled=1
gpgcheck=1
gpgkey=https://example.com/key.gpg
EOF
sudo dnf install example-app
```

> Repository files and key locations are the same ones listed in the `apt` vs `yum`/`dnf` table above (`/etc/apt/`, `/etc/yum.repos.d/`).

### Installation Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `dependency problems - leaving unconfigured` | Missing dependencies after `dpkg -i` | `sudo apt -f install` |
| `Unable to locate package` | Package index outdated or repo missing | `sudo apt update`, check repository |
| `Could not get lock /var/lib/dpkg/lock` | Another `apt`/`dpkg` process is running | Wait, or check with `ps aux \| grep apt` |
| `NO_PUBKEY` / GPG error | Repository signing key not imported | Import the vendor's key |
| `Permission denied` | File not executable or missing privileges | `chmod +x file`, or use `sudo` |
| `command not found` after install | Not in `$PATH` or shell cache stale | Add to PATH, run `hash -r` or open a new terminal |
| `Exec format error` | Wrong CPU architecture | Check `uname -m`, download the correct build |
| `configure: error: C compiler cannot create executables` | Build tools missing | Install `build-essential` |
| `configure: error: library X not found` | Development headers missing | Install the matching `-dev` (`-devel` on RHEL) package |
| `error while loading shared libraries: libX.so` | Runtime library missing | Install the package providing it, or run `ldd binary` to inspect |

```bash
ldd /opt/app/bin/app             # List shared libraries a binary needs; "not found" marks the missing ones
file /opt/app/bin/app            # Shows architecture, e.g. "ELF 64-bit LSB executable, x86-64"
```

### Uninstalling and Cleanup

```bash
sudo apt remove app && sudo apt autoremove         # Remove package and unused dependencies
sudo apt purge app                                  # Also remove configuration
sudo dnf remove app                                 # RHEL/Fedora

# Tarball install: no package record exists, so undo it manually
sudo make uninstall                                 # Only if supported (run in the original build directory)
sudo rm -rf /opt/node
sudo rm /usr/local/bin/node
```

> Keep the original source directory after `make install`. It is often the only way to run `make uninstall` later.

### Safe Installation Checklist

```text
1. Prefer the distribution's repository.
2. Download only from the official vendor site (HTTPS).
3. Verify the checksum or signature.
4. Confirm architecture matches (uname -m).
5. Inspect the package or script before running it (dpkg-deb -c, rpm -qpl, less install.sh).
6. Use apt/dnf to install local files so dependencies are resolved.
7. Avoid piping downloads straight into a root shell (curl ... | sudo bash) unless the source is fully trusted.
8. Note what you installed and where, so you can remove it later.
```

**Remember:** Package managers (`apt`, `dnf`) track files, dependencies, and removal. Tarballs and `make install` do not. Anything you install manually is yours to track.

## Disks, Filesystems & Storage

### Partitions, Mounting & /etc/fstab — Concepts

- A **partition** is a physical/logical division of a disk
- **Mounting** attaches a filesystem (partition, USB drive, network share) to a directory in the tree so it becomes accessible
- `/etc/fstab` defines what gets mounted automatically at boot
- This ties into why `/mnt` and `/media` exist in the directory structure

### Viewing Disks and Partitioning

```bash
# View disks and partitions
lsblk                      # Tree view of block devices
fdisk -l                   # List all partitions (detailed)
parted -l                  # Modern alternative to fdisk, supports GPT

# Partitioning (choose one tool)
fdisk /dev/sdb             # Interactive - MBR/legacy, simple menu (n, p, w)
parted /dev/sdb            # Interactive - supports GPT, large disks (>2TB)
```

### Creating Filesystems, Mounting and Swap

```bash
# Create a filesystem on a partition
mkfs.ext4 /dev/sdb1        # Format as ext4
mkfs.xfs /dev/sdb1         # Format as XFS
mkswap /dev/sdb2           # Format as swap space

# Mount / unmount
mkdir /mnt/data
mount /dev/sdb1 /mnt/data       # Mount manually
umount /mnt/data                # Unmount
mount -a                        # Mount everything listed in /etc/fstab

# Enable swap
swapon /dev/sdb2
swapoff /dev/sdb2
swapon -s                       # Show active swap
```

### /etc/fstab Format

Defines what gets mounted automatically at boot:

```text
<device>        <mount point>   <fs type>  <options>       <dump>  <pass>
/dev/sda1       /               ext4       defaults        0       1
/dev/sdb1       /mnt/data       ext4       defaults        0       2
UUID=xxxx-xxxx  none            swap       sw              0       0
```

- `dump`: 1 = back up with `dump` utility, 0 = skip
- `pass`: order `fsck` checks filesystems at boot; `0` = don't check, `1` = root first

#### Mount by UUID, Safely

```bash
blkid                         # UUIDs and types
lsblk -f                      # devices, filesystems, UUIDs, mountpoints
findmnt                       # tree of mounts ; findmnt /data  shows source, options
sudo findmnt --verify         # lint /etc/fstab before you reboot
```

```text
# /etc/fstab — device names (/dev/sdb) can change between boots; UUIDs do not
UUID=3f1c...-9a  /data  xfs  defaults,noatime,nofail  0  2
```

- `nofail`: boot continues if this disk is missing (**without it a bad entry drops you into emergency mode**).
- `_netdev`: wait for the network (NFS, iSCSI). `noatime`: skip access-time writes.
- After editing fstab: `sudo systemctl daemon-reload && sudo mount -a`. Test before rebooting.

### Filesystem Types

| FS | Notes |
| --- | --- |
| **ext4** | Default on Debian/Ubuntu. Journaled, mature, can **grow and shrink** |
| **XFS** | Default on RHEL/Amazon Linux. Great with big files/parallel I/O. Can **grow, not shrink** |
| **Btrfs / ZFS** | Snapshots, checksums, compression, built-in volume management |
| **tmpfs** | RAM-backed (`/dev/shm`, `/run`). Gone at reboot, counts toward memory |
| **overlayfs** | Layered union filesystem; what container images use |
| **NFS** | Network file system (what AWS EFS speaks) |
| **vfat / exFAT / NTFS** | Removable media, Windows interop |

A **journal** records intended metadata changes first, so after a crash the filesystem replays it instead of doing a full `fsck`.

### LVM (Logical Volume Manager) — Resize Disks Without Downtime

`PV` (physical volume: disk/partition) → `VG` (volume group: pool) → `LV` (logical volume: what you format and mount).

```bash
sudo pvcreate /dev/sdb /dev/sdc
sudo vgcreate vg_data /dev/sdb /dev/sdc
sudo lvcreate -n lv_app -L 50G vg_data
sudo mkfs.ext4 /dev/vg_data/lv_app && sudo mount /dev/vg_data/lv_app /data

sudo vgextend vg_data /dev/sdd                          # add a disk to the pool
sudo lvextend -r -L +20G /dev/vg_data/lv_app            # grow LV *and* filesystem (-r)
sudo lvextend -r -l +100%FREE /dev/vg_data/lv_app
sudo lvcreate -s -n snap1 -L 5G /dev/vg_data/lv_app     # point-in-time snapshot
pvs ; vgs ; lvs                                         # status at a glance
```

> Shrinking is risky (ext4: offline only; XFS: impossible). Plan to grow, not shrink. **RAID/LVM mirroring is not a backup.**

### Growing a Cloud Disk (EBS / Azure Managed Disk) Online

1. Enlarge the volume in the console/CLI (AWS: one modification per volume every \~6 hours).
2. Then on the instance:

```bash
lsblk                                  # disk is bigger, the partition is not (NVMe names: /dev/nvme0n1, partition nvme0n1p1)
sudo growpart /dev/nvme0n1 1           # grow partition 1 (note the space between device and number)
sudo resize2fs /dev/nvme0n1p1          # ext4: give the device
sudo xfs_growfs /                      # XFS: give the MOUNT POINT
df -h /
```

> Amazon Linux 2023 root is XFS; Ubuntu is ext4. Use UUIDs in fstab since NVMe device numbering is not stable.

### dd, Swap Files, Loop Devices

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress   # or: fallocate -l 2G /swapfile
sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
sudo mount -o loop image.iso /mnt                      # mount a file as a disk
sudo dd if=/dev/sda of=/backup/sda.img bs=4M status=progress   # disk image — if=/of= swapped = data loss. Triple-check.
dd if=/dev/zero of=test.bin bs=1M count=1024 oflag=direct      # crude write test (use fio for real benchmarks)
truncate -s 1G sparse.img                              # sparse file
```

### RAID (mdadm) — Know the Levels

| Level | Min disks | Survives | Trade-off |
| --- | --- | --- | --- |
| 0 | 2 | nothing | speed only, any disk loss = total loss |
| 1 | 2 | 1 disk | mirror, 50% capacity |
| 5 | 3 | 1 disk | parity, slow rebuilds |
| 6 | 4 | 2 disks | double parity |
| 10 | 4 | 1 per mirror pair | speed + redundancy |

```bash
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
cat /proc/mdstat ; sudo mdadm --detail /dev/md0
```

> In the cloud you rarely build RAID; the provider replicates block storage and you replicate at the application/database layer.

### Filesystem Repair

```bash
sudo umount /data && sudo fsck -f /dev/sdb1     # ext4 (NEVER on a mounted filesystem)
sudo xfs_repair /dev/sdb1                       # XFS (unmounted)
sudo tune2fs -m 1 /dev/sdb1                     # ext4: reduce reserved blocks from 5% to 1% on a big data disk
```

### NFS (Also How AWS EFS Is Mounted)

```bash
# Server: /etc/exports
/srv/share  10.0.0.0/24(rw,sync,no_subtree_check)
sudo exportfs -ra ; showmount -e server
# Client
sudo mount -t nfs4 server:/srv/share /mnt/share
# /etc/fstab
server:/srv/share  /mnt/share  nfs4  defaults,_netdev,nofail  0  0
```

> `Stale file handle` after a server change: `umount -l /mnt/share` then remount.

### Disk Full Runbook

```bash
df -h                                   # which filesystem?
df -i                                   # inodes exhausted? ("No space left" with free GBs)
sudo du -xh / --max-depth=1 2>/dev/null | sort -rh | head      # -x stays on one filesystem
sudo find / -xdev -type f -size +500M -exec ls -lh {} + 2>/dev/null
sudo lsof +L1                           # deleted-but-open files holding space (restart the process, or truncate via /proc/PID/fd/N)
sudo journalctl --vacuum-size=500M      # shrink the journal
docker system df ; docker system prune # container images, layers, build cache
for d in /*; do echo "$d $(sudo find "$d" -xdev 2>/dev/null | wc -l)"; done | sort -k2 -nr | head   # inode hogs
```

> Space "missing" under a mount point: files written to `/data` *before* the disk was mounted are hidden underneath it. `umount /data` and look.

#### Typical Causes When du Doesn't Add Up

```bash
df -h ; df -i
sudo lsof +L1                           # deleted-but-open files (log deleted while the app still writes)
sudo umount /data 2>/dev/null; ls /data # files hidden beneath a mountpoint
```

- **Deleted-but-open files** — the space is not freed until every process closes the file.
- **Inode exhaustion** — millions of tiny files (session dirs, mail queues).
- **Data under a mountpoint** — files hidden beneath a mounted filesystem.

#### "No space left on device" With Free GBs

Check `df -i`. Find the directory with the most entries (loop with `find | wc -l`, see the inode-hogs command above), then delete/rotate the junk (old sessions, tmp files, mail queue).

## System Monitoring & Resources

### df — Disk Free

```bash
df -h       # Human-readable (KB, MB, GB)
df -H       # Same but uses 1000 instead of 1024
df -T       # Show filesystem type
df -i       # Show inode usage instead of space
df -hT      # Combine: human-readable + filesystem type
```

Example output:

```bash
$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        50G   20G   30G  40% /
tmpfs           1.9G     0  1.9G   0% /dev/shm
/dev/sdb1       100G   80G   20G  80% /data
```

Reading the columns: Filesystem (device/partition) · Size (total) · Used · Avail · Use% · Mounted on.

> Pro tip: when `Use%` hits 90%+ on `/` (root), your system may start having issues — commonly checked in disk alert scripts.

### du — Disk Usage

```bash
du -sh /var/log          # Human-readable size of /var/log
du -sh *                 # Size of each item in current directory (also: size of items in current directory)
du -h --max-depth=1 /    # Size of top-level dirs in root
du -h /home | sort -rh   # Sort dirs by size (largest first)
du -ah /etc              # All files and dirs with sizes (also: du -ah — size of all files and directories)
du -sh /var/log/*.log    # Size of individual log files

# Practical: Find top 10 largest directories
du -h /home | sort -rh | head -10

# Finding largest files, not just directories
find / -xdev -type f -exec du -h {} + | sort -rh | head -10
```

### System Resource Overview

#### CPU and Processes

```bash
top                      # Interactive process monitor
htop                     # Enhanced version of top
ps aux                   # Show all running processes
ps -ef                   # Full-format process list
vmstat 1                 # Virtual memory stats every 1 second
vmstat -s                # Summary memory stats
mpstat                   # Per-CPU statistics
pidstat                  # CPU usage per process
uptime                   # Load average overview.
# The three uptime numbers are averages of processes wanting CPU over the last 1/5/15 min.
# Compare against nproc — load 4.0 is fine on 8 cores, maxed out on 4.
```

#### Memory

```bash
free -m                  # Memory in megabytes
free -h                  # Human-readable
cat /proc/meminfo        # Detailed memory information
sar -r                   # Memory usage statistics
slabtop                  # Kernel slab cache usage
```

#### Disks and Disk I/O

```bash
lsblk                    # Block devices and partitions
blkid                    # Filesystem UUIDs and types

iostat                   # I/O stats for disks
iostat -x 1              # Extended stats every 1 second
iotop                    # Real-time disk I/O per process
```

(For `df` and `du`, see the sections above.)

#### CPU Information

```bash
lscpu                    # CPU architecture details
cat /proc/cpuinfo        # Raw CPU information
nproc                    # Number of CPU cores
cat /proc/loadavg        # Current system load average
```

#### Network I/O

```bash
iftop                    # Real-time network bandwidth by connection
nethogs                  # Network usage per process
sar -n DEV               # Network interface statistics
```

#### System Information

```bash
uname -a                 # Kernel and system information
hostnamectl              # Hostname and OS information
lsb_release -a           # Linux distribution details
cat /etc/os-release      # OS release information
```

#### Running Services, Logs and Open Files

```bash
systemctl status                                    # List failed and loaded services
systemctl --type=service                            # List all services
systemctl list-units --type=service --state=running

journalctl                # View systemd logs
journalctl -xe            # Recent errors
dmesg                     # Kernel messages

lsof                      # List all open files
lsof -p PID                # Files opened by a process
```

#### Hardware Information

```bash
lsmem                     # Memory layout
lspci                     # PCI devices
lsusb                     # USB devices
dmidecode                 # BIOS and hardware information (root)
```

#### Monitor Commands Continuously

```bash
watch free -h             # Refresh memory usage
watch df -h                # Refresh disk usage
watch uptime                # Refresh system load
watch ps aux                 # Refresh process list
```

#### Shutdown / Reboot Commands

```bash
shutdown -h now         # Shutdown immediately
shutdown -r now         # Reboot immediately
reboot                  # Reboot
poweroff                # Power off
shutdown -r +5 "Rebooting in 5 mins"   # Scheduled with message
shutdown -c             # Cancel a scheduled shutdown
```

## Kernel, Memory & Performance Troubleshooting

### Swap Space & Virtual Memory

When physical RAM fills up, the kernel moves inactive memory pages to disk (swap) to free RAM. Swap can be a **partition** or a **file**, and several can be active at once. (Creating swap partitions and swap files is covered in the Disks, Filesystems & Storage section.)

#### Checking Which Swap Is Active

```bash
cat /proc/swaps
```

```text
Filename        Type        Size      Used    Priority
/dev/sda2       partition   4194300   10240   -2
/swapfile       file        2097148   0       -3
```

| Column | Meaning |
| --- | --- |
| `Filename` | Device or file in use as swap |
| `Type` | `partition` or `file` |
| `Size` / `Used` | In **KiB** (divide by 1024 twice for GiB) |
| `Priority` | Higher is used first. Equal priorities are used round-robin (striped) |

> If `cat /proc/swaps` prints only the header line, **no swap is active**. A swap entry in `/etc/fstab` that is not listed here is configured but not turned on.

| Command | What it shows |
| --- | --- |
| `cat /proc/swaps` | Kernel's list of active swap areas (source of truth) |
| `swapon --show` | Same data in a friendly table (`NAME TYPE SIZE USED PRIO`) |
| `swapon -s` | Older equivalent of `/proc/swaps` |
| `free -h` | Total, used, and free swap alongside RAM |
| `grep -i swap /proc/meminfo` | `SwapTotal`, `SwapFree`, `SwapCached` |
| `lsblk` | A swap partition shows `[SWAP]` as its mountpoint |
| `blkid \| grep -i swap` | Partitions formatted as swap (`TYPE="swap"`) |
| `grep swap /etc/fstab` | Swap that is *configured* to start at boot |
| `systemctl list-units --type=swap` | systemd swap units (`dev-sda2.swap`) |
| `zramctl` | Compressed RAM swap (`/dev/zram0`) |
| `vmstat 1` | `si` / `so` columns above 0 for a sustained time means active swapping |

#### Turning Swap On and Off, and Setting Priority

```bash
sudo swapon /dev/sdb2                 # activate
sudo swapon -p 10 /dev/sdb2           # activate with priority 10
sudo swapoff /dev/sdb2                # deactivate (pages are moved back into RAM first)
sudo swapon -a                        # activate everything in /etc/fstab
# /etc/fstab with priority:  UUID=xxxx  none  swap  sw,pri=10  0  0
```

#### Which Processes Are Using Swap

```bash
grep VmSwap /proc/<PID>/status
for f in /proc/[0-9]*/status; do awk '/^Name|^VmSwap/{printf $2" "} END{print ""}' "$f"; done | sort -k2 -nr | head
```

#### Notes

- Hibernation needs swap at least as large as the RAM in use. Servers rarely need it.
- Swap partition versus swap file performs about the same on modern kernels. A file is easier to resize.
- `vm.swappiness` (see **Swap and the OOM Killer**) controls how eagerly the kernel swaps.

### Reading free -h Correctly

```text
              total   used   free  shared  buff/cache  available
Mem:           7.7G   2.1G   300M    50M        5.3G       5.2G
```

- Linux uses spare RAM as **page cache** (`buff/cache`) and gives it back on demand. Low `free` is normal.
- **`available`** is the number that matters. Alert on that, not on `free`.
- Do not "drop caches" in production; it just makes the next reads slow.

### Swap and the OOM Killer

```bash
cat /proc/sys/vm/swappiness            # default 60; lower = prefer keeping data in RAM
swapon --show ; vmstat 1               # si/so columns > 0 sustained = swapping (memory pressure)
sudo dmesg -T | grep -iE 'out of memory|killed process'      # the OOM killer's decision log
cat /proc/PID/oom_score                # higher = more likely to be killed
echo -500 | sudo tee /proc/PID/oom_score_adj                 # protect a process (systemd: OOMScoreAdjust=-500)
```

When RAM and swap are exhausted, the kernel kills the process with the highest `oom_score` (usually the biggest, not the guilty one). Inside a cgroup/container the limit is enforced the same way: exit code **137**, `OOMKilled` in Kubernetes.

### sysctl — Kernel Tunables

```bash
sysctl -a | grep somaxconn                     # read
sudo sysctl -w vm.swappiness=10                # change now (lost on reboot)
echo 'vm.swappiness = 10' | sudo tee /etc/sysctl.d/99-custom.conf && sudo sysctl --system   # persist
```

| Parameter | Why you touch it |
| --- | --- |
| `vm.swappiness` | Swap eagerness (databases: low) |
| `vm.max_map_count` | Elasticsearch/OpenSearch require `262144` |
| `fs.file-max`, `fs.inotify.max_user_watches` | Many files/watchers (dev servers, Kubernetes nodes) |
| `net.core.somaxconn` | Accept-queue length for busy servers |
| `net.ipv4.ip_local_port_range` | Ephemeral ports for outbound-heavy hosts |
| `net.ipv4.ip_forward` | Routers, NAT, Kubernetes nodes |
| `kernel.pid_max` | Many threads/containers |

### Kernel Modules

```bash
lsmod | head                          # loaded modules
modinfo overlay                       # details
sudo modprobe br_netfilter            # load (resolves dependencies). modprobe -r to unload
echo br_netfilter | sudo tee /etc/modules-load.d/k8s.conf    # load at boot
# /etc/modprobe.d/blacklist-foo.conf  ->  blacklist foo     # prevent loading
```

### CPU: What the Numbers Mean

| `top`/`mpstat` field | Meaning | If high |
| --- | --- | --- |
| `us` / `sy` | User / kernel CPU | App is busy / many syscalls or I/O |
| `wa` (iowait) | CPU idle while waiting for disk | Storage bottleneck |
| `st` (steal) | Hypervisor took CPU from your VM | **Cloud noisy neighbor, or burstable instance out of credits** |
| `si` | Soft interrupts | Network-heavy |

Load average counts runnable **and** uninterruptible (I/O-wait) tasks. High load with low CPU = I/O blocking. Compare to `nproc`.

### The 60-Second Checklist (First Things to Run on a Slow Server)

```bash
uptime                      # load trend (1/5/15 min)
dmesg -T | tail -20         # OOM kills, disk/network errors, hardware faults
vmstat 1 5                  # r (run queue), b (blocked), si/so (swap), wa
mpstat -P ALL 1 3           # one hot core = single-threaded bottleneck
pidstat 1 3                 # per-process CPU
iostat -xz 1 3              # disk: await (latency), %util, aqu-sz (queue)
free -m                     # memory (watch "available")
sar -n DEV 1 3              # network throughput per interface
sar -n TCP,ETCP 1 3         # retransmits = network problems
top                         # confirm the culprit
```

**USE method** — for each resource (CPU, memory, disk, network) ask: **U**tilization? **S**aturation (queues, waiting)? **E**rrors?

### strace — See What a Process Is Actually Doing

```bash
strace -f -tt -T -p PID -e trace=network,file    # live: syscalls with timestamps and duration
strace -c -p PID                                 # summary table after Ctrl+C: which syscalls dominate?
strace -f -e trace=openat ./app 2>&1 | grep -E 'ENOENT|EACCES'   # "which config file can't it find / read?"
strace -o trace.txt -ff ./app                    # one file per child process
```

> `strace` slows the target a lot; use briefly on production. For CPU profiling use `perf top` / `perf record -g -p PID -- sleep 30`; for always-on deep tracing look at eBPF tools (`bpftrace`, `bcc`).

## Process Management

### Processes, Threads & Process States

- **Process vs thread**: a thread is a lightweight unit within a process, sharing memory.
- **Process vs program**: a program is a static file on disk (executable code, not running). A process is a program in execution — loaded into memory, with its own PID, memory space, and system resources.
- **fork()**: creates a new process by duplicating the calling process.
- **exec()**: replaces the current process with another program.
- **Process states**: Running, Sleeping, Zombie (finished but not reaped by parent), Orphan (parent died first).

### What Is a Daemon?

A **daemon** is a background process with no controlling terminal, usually started at boot and running for the system's lifetime (e.g. `sshd`, `crond`, `systemd`). By convention many daemon names end in `d`. You interact with most daemons via `systemctl` rather than by talking to them directly.

### ps vs top

| Feature | `ps` | `top` |
| --- | --- | --- |
| View type | Static snapshot | Dynamic real-time |
| Auto-refresh | No | Yes (every 3 seconds) |
| Interactive | No | Yes (press keys to interact) |
| Use case | Quick one-time check | Ongoing monitoring |

```bash
# ps - Process Snapshot
ps              # Processes in current shell
ps -e           # All processes on system
ps -ef          # Full format: UID, PID, PPID, CPU, start time
ps -ef | grep nginx    # Find specific process
ps aux          # BSD format: user, CPU%, MEM%, command
ps aux --sort=-%cpu    # Sort by CPU usage (descending)
ps aux --sort=-%mem    # Sort by memory usage
```

Example output of `ps -ef`:

```text
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 09:01 ?        00:00:03 /sbin/init
hitesh    1234  1200  0 09:05 pts/0    00:00:00 bash
```

#### Process STAT Codes

| Code | Meaning | Details |
| --- | --- | --- |
| `R` | Running/runnable | The process is currently running on a CPU or is ready and waiting to be scheduled. |
| `S` | Sleeping | The process is waiting for an event or resource, such as input, a timer, or another process. This is normal for many processes when they are idle. |
| `D` | Uninterruptible sleep | The process is usually waiting for I/O, such as disk or device operations. It generally cannot be interrupted until the operation completes. |
| `Z` | Zombie | The process has **finished execution**, but its parent process has not yet collected its exit status. The process is already dead, but a small entry remains in the process table until it is **reaped** by its parent. |
| `T` | Stopped | The process has been suspended, usually by a signal such as `SIGSTOP` or `SIGTSTP`. It is not currently executing until it is continued. |

> You can't kill a zombie directly — it's already dead. Fix it by killing/fixing its **parent** so the parent reaps it. If the parent dies first, the zombie is re-parented to `init`/`systemd` (PID 1), which reaps it automatically.

Find zombies and their parents (fix or restart the **parent**, which must `wait()` for children):

```bash
ps aux | awk '$8=="Z"'
```

#### top — Interactive Process Monitor

```bash
top             # Launch top
# While inside top:
# q = quit
# k = kill a process (enter PID)
# M = sort by memory
# P = sort by CPU
# u = filter by user
# 1 = show per-CPU stats
```

> Alternative: `htop` is a more user-friendly, colored version of `top`. Install with: `apt install htop`

### nice / renice — Process Priority

Every process has a **niceness** value from `-20` (highest priority) to `19` (lowest priority). Default is `0`. Lower niceness = more CPU priority.

```bash
nice -n 10 ./script.sh        # start a process with lower priority (nice to others)
nice -n -5 ./script.sh        # higher priority (requires root for negative values)
renice 5 -p PID                # change priority of an already-running process
renice -n -10 -p PID           # requires sudo for negative values
ps -o pid,ni,cmd -p PID        # check a process's current niceness
```

> Rule of thumb: raise niceness (be "nicer") for background/batch jobs so they don't starve interactive processes.

### Kill, Background & Foreground

```bash
# List processes
ps -ef | grep nginx            # Find process
ps aux --sort=-%cpu | head     # Top CPU consumers

# Kill processes
kill PID                       # Send SIGTERM (graceful)
kill -9 PID                    # Send SIGKILL (force)
kill -15 PID                   # Send SIGTERM explicitly
kill -l                        # list all available signal names and numbers
kill -l 9                      # look up the name for signal number 9 (SIGKILL)
killall nginx                  # Kill all processes named nginx
pkill -u hitesh                # Kill all processes by user

# Background/foreground
command &                      # Run in background
jobs                           # List background jobs
fg %1                          # Bring job 1 to foreground
bg %1                          # Send to background
nohup command &                # Persist after logout

# Suspend and resume
Ctrl+Z              # suspend current foreground job
bg                  # resume suspended job in background
fg                  # bring background job to foreground
disown %1           # remove job from shell's job table (keeps running after logout)

command1 & command2 &
wait                   # pause script until ALL background jobs finish
wait $!                # wait for a specific PID (last backgrounded process)
```

*kill vs pkill vs killall:*

```bash
kill PID              # kill by process ID
pkill nginx            # kill by process name (pattern match)
killall nginx          # kill all processes with exact name match
```

**Interview Q&A — `kill` vs `kill -9`?** `kill` (SIGTERM) asks the process to shut down gracefully — it can catch the signal and clean up first. `kill -9` (SIGKILL) terminates it immediately at the kernel level — it cannot be caught, ignored, or blocked, so no cleanup happens.

### Signals Reference and Exit Codes

| Signal | # | Default | Typical use |
| --- | --- | --- | --- |
| `SIGHUP` | 1 | terminate | Terminal closed; many daemons **reload config** on it |
| `SIGINT` | 2 | terminate | Ctrl+C |
| `SIGQUIT` | 3 | core dump | Ctrl+\\ |
| `SIGKILL` | 9 | terminate | **Cannot be caught/ignored**; no cleanup |
| `SIGSEGV` | 11 | core dump | Invalid memory access (bug) |
| `SIGTERM` | 15 | terminate | Polite shutdown; what `kill`, systemd and Kubernetes send first |
| `SIGSTOP` / `SIGCONT` | 19 / 18 | stop / resume | `SIGSTOP` cannot be caught; Ctrl+Z sends `SIGTSTP` (20) |
| `SIGUSR1` / `SIGUSR2` | 10 / 12 | terminate | App-defined (log reopen, dump state) |

**Exit code = 128 + signal number** when a process dies from a signal: `137` = SIGKILL (often OOM), `143` = SIGTERM, `139` = SIGSEGV, `130` = Ctrl+C.

```bash
pgrep -af nginx                  # find by name, show full command line
pkill -f 'python app.py'         # match the whole command line (careful!)
pstree -p                        # process tree with PIDs
kill -0 PID && echo alive        # signal 0: just test existence/permission
kill -HUP $(pidof nginx)         # reload
setsid ./job.sh &                # new session: survives terminal close (alternative to nohup)
```

> Graceful shutdown pattern (and what Kubernetes does): send `SIGTERM`, wait for a grace period, then `SIGKILL`. Your app must handle `SIGTERM` (finish requests, close connections) or it will be killed mid-work.

### File Descriptors (FDs) and /proc/PID

A **file descriptor** is a small integer a process uses to refer to an open file, socket, pipe, or device. Every process starts with `0` (stdin), `1` (stdout), `2` (stderr). This is the mechanism behind "everything is a file" and behind redirection (`2>&1` means "make fd 2 point where fd 1 points").

```bash
ls -l /proc/$$/fd                     # fds of your current shell
ls /proc/PID/fd | wc -l               # how many fds a process holds open
lsof -p PID                           # same, human-readable (files, sockets, pipes)
grep -i "open files" /proc/PID/limits # that process's soft/hard limit
ulimit -n                             # soft limit for the current shell
cat /proc/sys/fs/file-nr              # system-wide: allocated  unused  max
```

#### "Too many open files"

A process hit its fd limit, or has a leak (connections never closed).

```bash
ls -l /proc/PID/fd | awk '{print $NF}' | sed 's/[0-9]*$//' | sort | uniq -c | sort -rn | head   # what kind of fds?
# Fix for a systemd service (the shell's ulimit does NOT apply to services):
#   [Service]
#   LimitNOFILE=65535
# Fix for login sessions: /etc/security/limits.conf  ->  appuser  soft/hard  nofile  65535
```

#### Custom fds in Scripts

```bash
exec 3> out.log        # open fd 3 for writing
echo "hello" >&3
exec 3>&-              # close it
```

#### Deleted-but-Still-Open Files

The classic "disk is full but `du` shows nothing": the space is not freed until every process closes the file.

```bash
lsof +L1                              # open files with link count 0 (deleted)
: > /proc/PID/fd/N                    # truncate it in place to free space without restarting
```

#### Useful /proc/PID/ Entries

| Path | Shows |
| --- | --- |
| `cmdline` | Exact command line (NUL-separated): `tr '\0' ' ' < /proc/PID/cmdline` |
| `environ` | Environment the process started with (**secrets leak here**) |
| `status` | State, memory (`VmRSS`), threads, UID/GID |
| `limits` | Resource limits actually in force |
| `cwd`, `exe` | Symlinks to working directory and the binary |
| `fd/`, `net/`, `maps` | Open files, per-process network tables, memory mappings |

### ulimit — Per-Process Resource Limits

`ulimit` controls the resource limits (file handles, memory, processes, etc.) available to processes started from the current shell — commonly checked/tuned for servers running databases or high-connection services.

```bash
ulimit -a               # show all current limits
ulimit -n                # max open file descriptors
ulimit -n 4096            # set max open file descriptors (session only)
ulimit -u                  # max number of user processes
ulimit -Hn                  # show the hard limit (ceiling) for open files
ulimit -Sn                   # show the soft limit (current enforced value)
```

> Permanent changes go in `/etc/security/limits.conf`, not in a shell session (session changes reset on logout).

## Containers: Namespaces & cgroups

### Containers vs. Virtual Machines

- A **VM** virtualizes entire hardware + OS via a hypervisor
- A **container** (Docker, etc.) shares the host kernel but isolates processes using namespaces and cgroups

### What a Container Really Is

A container is an ordinary Linux process with **isolated views** (namespaces) and **resource limits** (cgroups). There is no "container" object in the kernel.

| Namespace | Isolates |
| --- | --- |
| `pid` | Process IDs (container's main process is PID 1) |
| `net` | Interfaces, routes, ports, iptables |
| `mnt` | Mount points / filesystem view |
| `uts` | Hostname |
| `ipc` | Shared memory, semaphores |
| `user` | UID/GID mapping (root in container ≠ root on host) |
| `cgroup` | View of the cgroup tree |

```bash
lsns                                          # list namespaces on the host
sudo unshare --pid --fork --mount-proc bash   # new PID namespace: ps shows only your shell
sudo nsenter -t <PID> -n ip addr              # run a host tool inside a container's network namespace
sudo nsenter -t <PID> -m -u -i -n -p bash     # "exec" into a container without docker/kubectl
sudo ip netns list                            # named network namespaces
```

#### cgroups (v2) — Limits and Accounting

```bash
stat -fc %T /sys/fs/cgroup        # "cgroup2fs" = v2
cat /sys/fs/cgroup/<path>/memory.max       # memory limit (bytes, or "max")
cat /sys/fs/cgroup/<path>/memory.current   # current usage
cat /sys/fs/cgroup/<path>/cpu.max          # "50000 100000" = 50% of one CPU
cat /sys/fs/cgroup/<path>/cpu.stat         # nr_throttled > 0 means the limit is slowing you down
systemd-cgls ; systemd-cgtop               # cgroup tree / live usage per service
systemd-run --scope -p MemoryMax=200M -p CPUQuota=50% ./myjob   # limit any command
```

#### Why This Matters in Production

- Memory limit exceeded → kernel OOM-kills the process → exit code **137** (128 + SIGKILL 9) → Kubernetes shows `OOMKilled`.
- CPU limit exceeded → the process is **throttled** (slow), not killed. High latency with low CPU graphs usually means throttling.
- Container PID 1 does not get default signal handling and does not reap zombies. Use `docker run --init` or `tini`, and make the app handle `SIGTERM`.
- Other building blocks: `chroot` (change root dir), **overlayfs** (layered image filesystem), **capabilities** (split root into \~40 privileges), **seccomp** (syscall filter).

## Scheduling (cron & at)

| Feature | `cron` | `at` |
| --- | --- | --- |
| Purpose | Recurring/scheduled tasks | One-time future tasks |
| Config file | `/etc/crontab`, `/var/spool/cron/` | No config file |
| Frequency | Runs repeatedly on schedule | Runs once at specified time |
| Persistence | Survives reboots | Runs once and is done |
| Use case | Backups, cleanups, monitoring | One-off maintenance task |

### Cron Syntax

```text
* * * * * command_to_execute
| | | | |
| | | | +-- Day of week (0=Sun, 6=Sat)
| | | +---- Month (1-12)
| | +------ Day of month (1-31)
| +-------- Hour (0-23)
+---------- Minute (0-59)
```

```bash
crontab -e    # Edit current user's cron jobs
crontab -l    # List current user's cron jobs
crontab -r    # Remove all cron jobs

# Common cron schedules:
0 1 * * *      /home/user/backup.sh     # Daily at 1:00 AM
*/5 * * * *    /usr/bin/monitor.sh      # Every 5 minutes
0 0 * * 0      /scripts/weekly.sh       # Every Sunday midnight
0 9-17 * * 1-5 /scripts/workday.sh      # 9AM-5PM Mon-Fri (hourly)
@reboot        /scripts/startup.sh      # Run at boot
@daily         /scripts/daily.sh        # Alias for 0 0 * * *
```

### at Command

```bash
at 10:30 PM          # Schedule for 10:30 PM tonight
at 2:00 AM tomorrow  # Tomorrow at 2 AM
at now + 1 hour      # One hour from now
at 09:00 06/15/2024  # Specific date and time

# Usage (interactive)
$ at 10:30 PM
at> echo "Hello" > /tmp/test.txt
at> <Ctrl+D>

atq    # List pending at jobs
atrm 3 # Remove job number 3
```

### cron Pitfalls (Why "It Works When I Run It Manually")

- **Minimal environment**: cron's `PATH` is basically `/usr/bin:/bin`, with no profile or `.bashrc`. Use absolute paths and set `PATH=` at the top of the crontab.
- **`%` is special** in a crontab line (means newline). Escape it: `date +\%F`.
- **No terminal**: no prompts, no colors. Redirect output or you lose errors (or get local mail): `0 2 * * * /opt/backup.sh >> /var/log/backup.log 2>&1`
- **Time zone** = the system's. DST can skip or repeat 02:30. Run servers in UTC.
- `/etc/crontab` and `/etc/cron.d/*` have an extra **user field**: `0 2 * * * root /opt/backup.sh`.
- `/etc/cron.daily/*` scripts are run by `run-parts`: **no dots in filenames** (`backup.sh` is silently skipped; use `backup`) and the file must be executable.
- **Prevent overlap** if a run can outlast its interval:

```bash
*/5 * * * * flock -n /var/lock/sync.lock /opt/sync.sh >> /var/log/sync.log 2>&1
```

- **Debug**: `grep CRON /var/log/syslog` (RHEL: `/var/log/cron`), `journalctl -u cron`. See the environment cron gives you: `* * * * * env > /tmp/cronenv`. Reproduce it: `env -i /bin/sh -c '/opt/backup.sh'`.
- `anacron` runs missed daily/weekly jobs after downtime (laptops, powered-off machines). **systemd timers** (see the systemd Deep Dive section) give logging, dependencies, and `Persistent=true` catch-up.

## Logs, Auditing & Time

### Log Files

Linux stores logs in `/var/log/`. Different services write to different files.

| Log File | Purpose |
| --- | --- |
| `/var/log/syslog` | General system messages (Debian/Ubuntu) |
| `/var/log/messages` | General system messages (RHEL/CentOS) |
| `/var/log/auth.log` | Authentication, SSH logins, sudo usage |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/dmesg` | Hardware detection at boot |
| `/var/log/nginx/access.log` | Nginx web server access |
| `/var/log/nginx/error.log` | Nginx errors |
| `/var/log/dpkg.log` | Package install/remove history (Debian) |

```bash
tail -f /var/log/syslog           # Follow real-time
tail -100 /var/log/auth.log       # Last 100 lines
grep "Failed" /var/log/auth.log   # Find failed SSH attempts
cat /var/log/syslog | less        # Scroll through logs
dmesg                             # Kernel ring buffer (boot messages)
dmesg | grep -i error             # Kernel errors
journalctl                        # systemd journal (all logs)
journalctl -u nginx               # Logs for specific service
journalctl -f                     # Follow mode (like tail -f)
journalctl --since "2024-01-01"   # Logs since a date
journalctl -p err                 # Only error-level and above
```

### journalctl — View systemd Journal Logs

`journalctl` displays logs collected by the systemd journal. It is commonly used to troubleshoot services, boot problems, authentication issues, and system errors.

```bash
journalctl                        # all logs
journalctl -n 50                  # Show recent log entries
journalctl -u nginx               # Show logs for a particular service
journalctl -f                     # Follow logs in real time
journalctl -b                     # Show logs from the current boot
journalctl -b -1                  # Show logs from the previous boot
journalctl --since "1 hour ago"   # Show logs since a specific time
journalctl --since "2026-09-21 10:00:00"
journalctl -p warning             # Show only warning/error-level messages
journalctl -p err
journalctl -u nginx -f            # Combine service filtering and live monitoring
journalctl -k                     # Show kernel-related journal messages
```

Useful troubleshooting pattern:

```bash
systemctl status nginx
journalctl -u nginx -n 100
journalctl -u nginx -f
```

> `journalctl` works with systems using systemd's journal. Traditional text logs such as `/var/log/syslog` may still exist depending on the distribution and logging configuration.

#### journald Persistence and Size

```bash
journalctl --disk-usage
sudo journalctl --vacuum-time=7d ; sudo journalctl --vacuum-size=500M
# /etc/systemd/journald.conf
#   [Journal]
#   Storage=persistent     # survive reboots (needs /var/log/journal)
#   SystemMaxUse=500M
```

### logrotate — Stop Logs Filling the Disk

```text
# /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress          # compress the previous rotation, not the newest
    missingok
    notifempty
    create 0640 myapp myapp
    sharedscripts
    postrotate
        systemctl kill -s HUP myapp.service   # tell the app to reopen its log file
    endscript
}
```

```bash
sudo logrotate -d /etc/logrotate.d/myapp   # dry run / debug
sudo logrotate -f /etc/logrotate.d/myapp   # force now
cat /var/lib/logrotate/status              # when each log last rotated
```

> `copytruncate` rotates apps that cannot reopen logs, but can lose lines written during the copy. Prefer a reload signal. Containers should log to stdout and let the platform handle it.

### rsyslog, logger, and Shipping Logs

```bash
logger -p local0.info -t myapp "deploy finished"       # write to syslog from scripts
sudo tail -f /var/log/syslog | grep myapp
# /etc/rsyslog.d/50-forward.conf  ->  *.* @@logserver.internal:514    (@@ = TCP, @ = UDP)
```

Syslog **facilities** (`auth`, `kern`, `local0-7`) × **severities** (`emerg`=0 ... `debug`=7). On servers you normally run an agent (CloudWatch agent, Azure Monitor agent, Fluent Bit, Vector) to ship logs to a central place; local disks are not an archive.

### auditd — Who Changed What

```bash
sudo auditctl -w /etc/passwd -p wa -k identity     # watch writes/attribute changes
sudo auditctl -w /etc/ssh/sshd_config -p wa -k sshd
sudo ausearch -k identity -i | tail                # search by key, interpreted output
sudo aureport --auth --summary                     # authentication summary
# Persist rules in /etc/audit/rules.d/*.rules
```

### Time Synchronization and NTP

Wrong clocks break TLS validation, JWT/token expiry, AWS request signatures, Kerberos (±5 minutes), log correlation, and distributed databases.

#### NTP Concepts

**NTP** (Network Time Protocol) synchronizes clocks over **UDP 123**. Servers form a hierarchy of **strata**.

| Stratum | Meaning |
| --- | --- |
| 0 | Reference clock (atomic, GPS), not on the network |
| 1 | Server directly attached to a stratum 0 clock |
| 2 to 15 | Each level synchronizes from the level above |
| 16 | Unsynchronized |

| Term | Meaning |
| --- | --- |
| Offset | Difference between your clock and the server's |
| Delay (RTT) | Network round-trip time to the server |
| Jitter | Variation in measurements |
| Step vs slew | Step jumps the clock (for large errors). Slew speeds up or slows down the clock gradually |
| NTS | Network Time Security (RFC 8915), authenticated NTP |
| SNTP | Simplified client-only NTP |

#### NTP Software

| Daemon | Notes |
| --- | --- |
| `chrony` (`chronyd`) | Default on RHEL/Fedora and many cloud images. Good on VMs and unstable networks |
| `systemd-timesyncd` | Lightweight SNTP client, default on Ubuntu desktop and many servers |
| `ntpd` (`ntp`, `ntpsec`) | Classic reference implementation |
| `ntpdate` | Obsolete one-shot tool. Use `chronyd -q` or `sntp` |

```text
# /etc/chrony/chrony.conf  (RHEL: /etc/chrony.conf)
pool 2.pool.ntp.org iburst            # use several servers; iburst = fast initial sync
makestep 1.0 3                        # step the clock if off by >1 s during the first 3 updates
rtcsync                               # keep the hardware clock in sync
driftfile /var/lib/chrony/drift
allow 192.168.1.0/24                  # serve time to this LAN
# local stratum 10                    # for an isolated network with no upstream
```

#### Check Status

```bash
timedatectl                                  # "System clock synchronized: yes", "NTP service: active"
sudo timedatectl set-timezone UTC            # servers: use UTC
sudo timedatectl set-ntp true
chronyc tracking                             # Stratum, System time offset, Frequency, Leap status
chronyc sources -v                           # ^* best, ^+ usable, ^- not combined, ^? unreachable
chronyc sourcestats
sudo chronyc makestep                        # force an immediate step
chronyc clients                              # clients served (when allow is set)
ntpq -p                                      # ntpd: remote refid st when poll reach delay offset jitter
timedatectl timesync-status                  # systemd-timesyncd
hwclock --show ; sudo hwclock --systohc      # hardware clock; copy system time to it
```

| `ntpq -p` mark | Meaning |
| --- | --- |
| `*` | Current system peer (selected) |
| `+` | Good candidate, included in the combined result |
| `-` / `x` | Outlier / false ticker |
| `reach` `377` | All of the last 8 polls succeeded |

#### Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `System clock synchronized: no` | NTP service stopped, firewall blocking UDP 123, or no reachable source |
| `reach 0` | Server unreachable. Check DNS, firewall, routing |
| Huge offset | Enable step (`makestep`), or run `chronyc makestep` |
| Two daemons fight | Only one of `chrony`, `ntpd`, `timesyncd` should run (`timedatectl` shows the active one) |
| Clock drifts in a VM | Use `chrony`. Avoid having both hypervisor time sync and NTP adjusting the clock |
| Dual-boot with Windows shows wrong time | Linux keeps the RTC in UTC, Windows in local time. Use `timedatectl set-local-rtc 0` and set Windows `RealTimeIsUniversal` |

> Cloud: use the provider's source (AWS Time Sync at `169.254.169.123`; Azure syncs from the host). Don't point cloud VMs at random public pools.

## Links (Soft vs Hard)

### What Is an Inode?

Every file on Linux is represented by an **inode** — a data structure storing metadata (permissions, owner, size, timestamps, pointers to data blocks) but **not** the filename itself. The filename is just a label in a directory that points to an inode number.

```bash
ls -i file.txt        # show a file's inode number
df -i                  # show inode usage per filesystem
```

This is why you can run out of disk space ("No space left on device") even with free bytes available — if inodes are exhausted, no new files can be created.

### Soft Link vs Hard Link

| Feature | Soft Link (Symbolic) | Hard Link |
| --- | --- | --- |
| Points to | File name/path | File inode (actual data) |
| Breaks if original deleted | Yes (dangling link) | No (data persists) |
| Can link directories | Yes | No |
| Cross filesystem links | Yes | No |
| Shows as separate file type | `l` in `ls -l` | Appears identical |
| File size shown | Size of path string | Size of actual file |

```bash
# Soft Link (Symbolic Link)
ln -s /path/to/original link_name

# Hard Link
ln /path/to/original link_name
```

Examples:

```bash
ln -s /var/www/html /home/hitesh/www
# Creates a shortcut named 'www' pointing to /var/www/html.
# Opening /home/hitesh/www actually accesses /var/www/html.

ln -s /usr/bin/python3 /usr/bin/python
# Creates another name (alias) for the python3 executable.

ln important.txt backup_link.txt
# Creates a hard link.
# Both filenames point to the same file (same inode).
# Editing either file changes the same data.
```

### Viewing Links

```bash
ls -l
# Soft links are displayed with -> showing the target path.
# Example:
# mysyslog -> /var/log/syslog

ls -li
# Displays inode numbers.
# Hard-linked files have exactly the same inode number,
# proving they are the same file with different names.

readlink -f link_name
# Prints the final absolute path that a soft link points to.
```

Soft link example:

```bash
$ ln -s /var/log/syslog mysyslog
# Creates a symbolic link named "mysyslog".

$ ls -l mysyslog
lrwxrwxrwx 1 hitesh hitesh 15 Jun 10 10:00 mysyslog -> /var/log/syslog
```

### Gotcha — Moving a Symlink vs Moving Its Target

```bash
ln -s /tmp/data.txt link.txt

mv link.txt /home/user/     # fine — the link itself just moves, still points to /tmp/data.txt

mv /tmp/data.txt /tmp/new.txt   # BREAKS the link — link.txt now points to a path that no longer exists ("dangling link")
```

A symlink stores a **path string**, not a reference to the file itself — moving or renaming the *target* breaks every symlink pointing to the old path. Hard links are immune to this because they point to the inode, not a path.

### Interview Q&A

- *Can you hard-link a directory?* No — hard links to directories are disallowed by the filesystem (to prevent loops in the directory tree). Only symbolic links can point to directories.
- *Can a hard link cross filesystems/partitions?* No — hard links require the same inode table, so source and link must be on the same filesystem. Symlinks have no such restriction.
- *If you `cat` a broken symlink, what happens?* `cat: link.txt: No such file or directory` — the link itself still exists (`ls -l` shows it), but it points nowhere.
- *What happens to a hard link's data if the original file is deleted?* Nothing — the data survives. Hard links point to the same inode, and the data is only actually removed once the *link count* on that inode drops to zero (i.e., every hard link pointing to it has been deleted).

## Linux Security: SELinux, AppArmor & Hardening

### SELinux

Security-Enhanced Linux (SELinux) is a mandatory access control (MAC) security framework built into the Linux kernel — primarily used in RHEL/CentOS systems.

Traditional Linux uses Discretionary Access Control (DAC) — owner decides permissions. SELinux adds Mandatory Access Control (MAC) — system policy controls access regardless of owner.

| Mode | Behavior |
| --- | --- |
| `enforcing` | Actively blocks and logs policy violations |
| `permissive` | Only logs violations (does NOT block) — used for debugging |
| `disabled` | SELinux completely off |

```bash
getenforce              # Check current mode
sestatus                # Full SELinux status
setenforce 0            # Temporarily set to permissive (until reboot)
setenforce 1            # Temporarily set to enforcing

# Permanent change: edit /etc/selinux/config
SELINUX=enforcing       # Options: enforcing, permissive, disabled

# Check SELinux context of file
ls -Z /var/www/html/index.html

# Fix file context (common fix for web servers)
restorecon -Rv /var/www/html/

# View SELinux denials in audit log
grep "denied" /var/log/audit/audit.log
```

### AppArmor (Ubuntu/Debian's MAC) vs SELinux

|  | AppArmor | SELinux |
| --- | --- | --- |
| Model | **Path-based** profiles per program | **Label-based** (contexts on every file/process) |
| Default on | Ubuntu, Debian, SUSE | RHEL family, Fedora, Amazon Linux |
| Modes | enforce / complain | enforcing / permissive / disabled |
| Complexity | Easier | Finer-grained, steeper |

```bash
sudo aa-status                          # loaded profiles and their modes
sudo aa-complain /usr/sbin/nginx        # log violations but don't block (debugging)
sudo aa-enforce /usr/sbin/nginx
# Denials appear in the journal/syslog as "apparmor=DENIED"
```

> When something "works as root but not as the service" and file modes are right, check the MAC layer before blaming permissions. Do not disable it as a fix; switch to complain/permissive, find the denial, and add a rule.

### Server Hardening Checklist

```text
Accounts & access
  [ ] SSH key-only, PermitRootLogin no, AllowUsers/AllowGroups set (see the SSH section)
  [ ] No shared accounts; lock unused ones: passwd -l <user>
  [ ] sudo rules are specific; MFA on bastion/VPN
Patching
  [ ] Automatic security updates: unattended-upgrades (Debian) / dnf-automatic (RHEL)
  [ ] Know what needs a restart: needrestart (Debian) / needs-restarting -r (RHEL)
  [ ] Hold risky packages deliberately: apt-mark hold <pkg> (and track why)
Attack surface
  [ ] ss -tulnp : every listener is expected. Remove/disable the rest: systemctl disable --now <svc>
  [ ] Host firewall default-deny inbound (ufw/firewalld/nftables) in addition to cloud SG/NSG
  [ ] Uninstall compilers/tools you don't need on production hosts
Detection
  [ ] fail2ban (fail2ban-client status sshd) or equivalent rate limiting
  [ ] auditd rules on identity/config files; logs shipped off-host
  [ ] File integrity (AIDE) and periodic audit: sudo lynis audit system ; CIS Benchmark / OpenSCAP
Hygiene
  [ ] No secrets in command-line args (visible in `ps` and /proc/PID/cmdline) or in shell history
  [ ] World-writable files: find / -xdev -type f -perm -0002 ; SUID audit: find / -xdev -perm -4000
  [ ] Time sync on, logs rotated, disks monitored
```

#### Kernel Hardening via sysctl

Put these in `/etc/sysctl.d/99-hardening.conf`:

```text
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.rp_filter = 1       # test first: multi-NIC hosts and some CNIs need 2 (loose)
kernel.randomize_va_space = 2
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
```

## Encoding, Hashing & Cryptography

### Base64

An encoding algorithm, **not** encryption. Encoding converts data into text-safe format; decoding reverses it.

```bash
# Syntax
base64 [OPTION]... [FILE]

# Encode a file
echo "Hello World" > file.txt
base64 file.txt

# Decode a File
cat encoded.txt
base64 -d encoded.txt

# Encode Text
echo "Linux" | base64        # TGludXgK
echo -n "Linux" | base64     # No trailing newline: TGludXg=

# Decode Text
echo "TGludXg=" | base64 -d

# Encode and Decode Binary Files
base64 image.png > image.b64
base64 -d image.b64 > image_copy.png

# Encode and Decode JSON
echo -n '{"name":"Alice"}' | base64
echo "eyJuYW1lIjoiQWxpY2UifQ==" | base64 -d
```

### Hashing

```bash
# Hashing File
echo "Hello" > test.txt
md5sum test.txt

echo "hello" | md5sum    # Hashing text
```

(For SHA-256 checksums and signature verification of downloads, see Package Management → Verifying Downloads; for `openssl dgst`, see below.)

### openssl — Certificates, Keys, and Randomness

```bash
# Keys and certificates
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out key.pem
openssl req -new -key key.pem -subj "/CN=example.com" \
  -addext "subjectAltName=DNS:example.com,DNS:www.example.com" -out req.csr     # CSR to send to a CA
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 365 \
  -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"    # self-signed for dev

# Inspect
openssl x509 -in cert.pem -noout -subject -issuer -dates -ext subjectAltName
openssl x509 -in cert.pem -noout -checkend 2592000 || echo "expires within 30 days"   # monitoring-friendly exit code
openssl verify -CAfile ca.pem cert.pem

# Check a live server (-servername is required for SNI; without it you may get the wrong cert)
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -dates -subject -issuer
openssl s_client -connect example.com:443 -servername example.com -showcerts     # full chain served

# Does this key belong to this cert? (hashes must match)
openssl x509 -in cert.pem -noout -pubkey | sha256sum
openssl pkey -in key.pem -pubout | sha256sum

# Convert / secrets / hashes
openssl pkcs12 -export -out bundle.pfx -inkey key.pem -in cert.pem -certfile chain.pem   # PEM -> PFX
openssl rand -base64 32 ; openssl rand -hex 16                                           # random secrets
openssl enc -aes-256-cbc -pbkdf2 -salt -in secret.txt -out secret.enc                    # symmetric encrypt (-d to decrypt)
openssl dgst -sha256 file
```

| Format | Meaning |
| --- | --- |
| PEM (`.pem .crt .key`) | Base64 text with `-----BEGIN ...-----` (most common on Linux) |
| DER (`.der .cer`) | Binary |
| PKCS#12 (`.pfx .p12`) | Cert + key + chain in one password-protected file (Windows/Java) |

> A "certificate expired" outage is one of the most avoidable. Put `openssl x509 -checkend` (or your monitoring's cert check) on every public endpoint.

## Sending Email from the Linux Terminal

Linux can send email from the command line using mail utilities such as `mail` or `mailx`. A configured mail transfer agent (MTA) or external SMTP service is usually required.

**Install a mail utility**

```bash
sudo apt update
sudo apt install mailutils
```

**Send a simple email**

```bash
echo "This is a test email." | mail -s "Test Email" user@example.com
```

- `echo` — provides the email body.
- `|` — passes the text to the next command.
- `mail` — sends an email using the configured mail system.
- `-s` — specifies the subject.
- `user@example.com` — recipient address; replace it with the actual recipient.

**Send an email with multiple lines**

```bash
mail -s "Server Report" admin@example.com <<EOF
Hello Admin,

The server report is ready.
Please check the system logs.

Regards,
Linux Server
EOF
```

**Send a file as an attachment**

```bash
echo "Please find the report attached." | \
mail -s "Daily Report" -A report.txt admin@example.com
```

The `-A` option is supported by certain mail implementations, including common `mailutils` versions. Check `man mail` on your system for the available options.

**Troubleshooting**

```bash
mailq                         # Check queued messages (if supported)
sudo journalctl -u postfix    # Check Postfix service logs
```

> Installing `mailutils` alone does not guarantee delivery. Configure an MTA such as Postfix or an authorized SMTP relay, and check the logs if messages fail to arrive. Use a real recipient address and never include passwords or other secrets in test emails.

## Shell Scripting Basics

### What Is a Shell Script?

A shell script is a plain text file containing a series of Linux/Unix commands executed sequentially by the shell interpreter (`bash`, `sh`, `zsh`, etc.). Used for automating repetitive tasks (backups, deployments, cleanups), batch processing, system administration, and DevOps/CI-CD pipelines.

### Basic Script Structure

```bash
#!/bin/bash
# This is a comment
# Script: hello.sh
# Purpose: Basic shell script example
# Author: Hitesh
# Date: 2024-06-10

# Variables
NAME="Hitesh"
echo "Hello, $NAME"     # Hello, Hitesh   (double quotes expand variables)
echo 'Hello, $NAME'     # Hello, $NAME    (single quotes DO NOT expand — printed literally)
DATE=$(date +%Y-%m-%d)

# Main logic
echo "Hello, $NAME!"
echo "Today is: $DATE"
echo "Script completed successfully."
```

#### Commenting Out Multiple Lines

Bash has no native block-comment syntax, but this trick works:

```bash
: <<'COMMENT'
This whole block
is ignored by the shell
COMMENT
```

For short blocks, prefixing each line with `#` is simpler and clearer.

### Running a Script

Use `./script.sh` instead of just `script.sh` — even after `chmod +x`, running just `script.sh` fails with "command not found" because the current directory (`.`) is intentionally not in `PATH` by default (security reasons: prevents accidentally running a malicious script named like a real command). That's why you must specify the path explicitly with `./script.sh`.

```bash
# Method 1: Make executable and run
chmod +x hello.sh
./hello.sh

# Method 2: Run with bash directly
bash hello.sh

# Method 3: Source (run in current shell)
source hello.sh
. hello.sh    # Shorthand for source

# Full workflow
cat > myscript.sh << 'EOF'
#!/bin/bash
echo "Hello World"
EOF

chmod +x myscript.sh
./myscript.sh           # Run from current directory
bash myscript.sh        # Explicitly use bash
sh myscript.sh          # Use sh interpreter
/full/path/myscript.sh  # Use full path

sudo ./myscript.sh       # Run as root
sudo bash myscript.sh

./myscript.sh &          # Run in background
nohup ./myscript.sh &    # Keep running after logout

./myscript.sh arg1 arg2  # Pass arguments
```

### The Shebang (#!)

The first line of a script — tells the OS which interpreter to use.

```bash
#!/bin/bash         # Use bash shell
#!/bin/sh           # Use POSIX sh (more portable)
#!/usr/bin/python3  # Run as Python 3 script
#!/usr/bin/env node # Run as Node.js script (portable path)
#!/usr/bin/perl     # Run as Perl script
```

```bash
#!/usr/bin/env bash    # More portable - finds bash in PATH
#!/bin/bash            # Hardcoded path - may fail if bash is elsewhere
```

> Best practice: use `#!/usr/bin/env bash` for portability across systems.

```bash
# Check what shell is being used
echo $SHELL       # Your login shell
echo $0           # Current shell or script name
```

### Variables

```bash
#!/bin/bash

# Assign variables (no spaces around =)
name="Hitesh"
age=25
city="Mumbai"

# Access variables with $
echo "Name: $name"
echo "Age: $age"
echo "City: $city"

# Curly braces (recommended for clarity)
echo "Hello, ${name}!"

# Command substitution (store command output in variable)
current_date=$(date +%Y-%m-%d)
current_user=$(whoami)
file_count=$(ls | wc -l)

echo "Date: $current_date"
echo "User: $current_user"
echo "Files in current dir: $file_count"

# Read-only variables (constants)
readonly MAX_RETRIES=3
readonly APP_NAME="MyApp"

# Unset a variable
unset age
echo "Age: $age"    # Will print nothing

# Default values
echo ${undefined_var:-"default value"}   # Use default if unset
echo ${name:="Anonymous"}                # Assign default if unset
```

> Variable rules: no spaces around `=`; names are case-sensitive (`NAME` != `name`); convention: UPPERCASE for constants, lowercase for regular vars.

#### declare — Variable Attributes

```bash
declare -i count=5        # integer type - arithmetic works without $(( ))
count=count+1
echo $count                # 6

declare -r PI=3.14         # read-only, same effect as `readonly`
declare -x APP_ENV=prod    # exported, same effect as `export`
declare -a arr             # explicitly declare an indexed array
declare -A map             # explicitly declare an associative array
declare -p count            # print a variable's declared attributes and value
```

For `export`, shell vs environment variables, and the PATH variable, see the Environment Variables and export topic under Shell & Terminal Basics.

### Special Variables

#### Environment Variables

```bash
$HOME        # Current user's home directory
$PATH        # Directories searched for commands
$USER        # Current username
$HOSTNAME    # Machine hostname
$SHELL       # Current shell
$PWD         # Current working directory
$OLDPWD      # Previous working directory
$LANG        # Current system language/locale
```

#### Shell Variables

```bash
$RANDOM      # Random number
$LINENO      # Current line number in script
```

#### Process Variables

```bash
$$           # PID of current shell/script
$!           # PID of last background process
$?           # Exit status of last command (0 = success, non-zero = failure)
```

#### Positional Parameters

```bash
./script.sh arg1 arg2 arg3
```

| Variable | Meaning |
| --- | --- |
| `$0` | Name of the script |
| `$1` | First argument |
| `$2` | Second argument |
| `$n` | nth argument |
| `$#` | Number of arguments passed |
| `$@` | All arguments as separate words (preserves each argument) |
| `$*` | All arguments as one string |
| `$?` | Exit status of last command |
| `$$` | PID of current script |

#### The Difference Between @ and \* in Quotes

```bash
set -- "a b" "c"
for x in "$@"; do echo "[$x]"; done   # [a b]  [c]   -> preserves each argument
for x in "$*"; do echo "[$x]"; done   # [a b c]        -> merges into ONE string
```

> Interview one-liner: `"$@"` expands to separate quoted words (safe for loops over arguments), `"$*"` expands to a single word joined by the first character of `$IFS`. Always prefer `"$@"` when looping over script arguments.

### Using Positional Parameters in a Script

```bash
#!/bin/bash
# Usage: ./greet.sh Hitesh Mumbai

echo "Script name: $0"
echo "First arg: $1"
echo "Second arg: $2"
echo "Total args: $#"
echo "All args: $@"

# Real-world example: deploy.sh
if [ $# -lt 2 ]; then
    echo "Usage: $0 <environment> <version>"
    echo "Example: $0 production 1.2.3"
    exit 1
fi

ENVIRONMENT=$1
VERSION=$2
echo "Deploying version $VERSION to $ENVIRONMENT..."
```

```bash
$ ./deploy.sh production 1.2.3
Deploying version 1.2.3 to production...

$ ./deploy.sh
Usage: ./deploy.sh <environment> <version>
Example: ./deploy.sh production 1.2.3
```

### getopts

Parses flag-style options (`-v`, `-f file`) instead of relying only on positional order.

```bash
#!/bin/bash
while getopts "v:f:h" opt; do
    case $opt in
        v) VERSION="$OPTARG" ;;
        f) FILE="$OPTARG" ;;
        h) echo "Usage: $0 -v version -f file"; exit 0 ;;
        \?) echo "Invalid option: -$OPTARG"; exit 1 ;;
    esac
done
# Run: ./script.sh -v 1.2.3 -f config.txt
```

### Conditionals — \[ \] vs \[\[ \]\] vs (( ))

```text
[ ] -> POSIX test command, works in all shells (sh, dash, bash)
       no pattern matching, word-splitting can cause bugs with unquoted variables

[[ ]] -> bash-only extended test, safer, supports =~ (regex) and && / || directly
```

```bash
# [ ] needs quotes to be safe:
if [ "$name" == "hitesh" ]; then echo "match"; fi

# [[ ]] handles unquoted vars safely and supports regex:
if [[ $name == "hitesh" ]]; then echo "match"; fi
if [[ $email =~ ^[a-z]+@[a-z]+\.com$ ]]; then echo "valid email"; fi

# (( )) -> arithmetic evaluation context, no need for -eq/-gt, no $ needed on vars
if (( x > 5 )); then echo "x is greater than 5"; fi
if (( count % 2 == 0 )); then echo "even"; fi
```

### if / elif / else Syntax

```bash
if [ condition ]; then
    # code if true
elif [ condition ]; then
    # code if elif is true
else
    # code if all above false
fi
```

- **Numeric comparison operators:** `-eq` equal, `-ne` not equal, `-gt` greater than, `-lt` less than, `-ge` greater or equal, `-le` less or equal
- **String comparison operators:** `==`/`=` equal, `!=` not equal, `-z` empty, `-n` not empty
- **File test operators:** `-f` regular file exists, `-d` directory exists, `-e` exists, `-r` readable, `-w` writable, `-x` executable, `-s` exists and not empty

### The test Command

```bash
# [ $a -eq $b ] is shorthand for the test command:
test $a -eq $b
echo $?          # 0 = true, 1 = false

# These are equivalent:
if [ -f file.txt ]; then echo "exists"; fi
if test -f file.txt; then echo "exists"; fi
```

### Conditional Examples

```bash
#!/bin/bash

# Numeric comparison
num=15
if [ $num -gt 10 ]; then
    echo "$num is greater than 10"
fi

# String comparison
env="production"
if [ "$env" == "production" ]; then
    echo "WARNING: Running in production!"
elif [ "$env" == "staging" ]; then
    echo "Running in staging"
else
    echo "Running in development"
fi

# File check
config_file="/etc/nginx/nginx.conf"
if [ -f "$config_file" ]; then
    echo "Nginx config found"
elif [ ! -f "$config_file" ]; then
    echo "Nginx config NOT found!"
fi

# Multiple conditions
age=25
city="Mumbai"
if [ $age -gt 18 ] && [ "$city" == "Mumbai" ]; then
    echo "Adult from Mumbai"
fi

if [ "$env" == "production" ] || [ "$env" == "staging" ]; then
    echo "Running in a live environment"
fi

# Using [[ ]] (bash extended test - more features)
if [[ $name =~ ^[A-Z] ]]; then
    echo "Name starts with uppercase"
fi
```

### == vs -eq — String vs Numeric Comparison

| Operator | Type | Used For |
| --- | --- | --- |
| `==` or `=` | String operator | Comparing text/strings |
| `-eq` | Arithmetic operator | Comparing integers |

```bash
#!/bin/bash

# String comparison with ==
name1="hitesh"
name2="hitesh"
if [ "$name1" == "$name2" ]; then
    echo "Names are equal"
fi

# WRONG: Using == for numbers (compares as strings, not values!)
if [ "10" == "9" ]; then
    echo "This is string comparison - '10' is not '9' as strings"
fi

# Correct: Using -eq for numbers
num1=10
num2=10
if [ $num1 -eq $num2 ]; then
    echo "Numbers are equal"
fi

# The difference matters:
# String "10" > "9" is FALSE (because "1" < "9" alphabetically)
# Integer 10 > 9 is TRUE
if [ "10" \> "9" ]; then
    echo "Wrong! String comparison: '10' is NOT > '9'"
fi
if [ 10 -gt 9 ]; then
    echo "Correct! Integer comparison: 10 > 9"
fi

# Summary of comparison operators:
# Strings: == != < > -z (empty) -n (not empty)
# Integers: -eq -ne -gt -lt -ge -le
```

### Checking File/Directory Existence

```bash
#!/bin/bash

# File checks
if [ -f "/etc/hosts" ]; then
    echo "File exists"
fi

if [ ! -f "/tmp/missing.txt" ]; then
    echo "File does NOT exist"
fi

# Directory checks
if [ -d "/var/log" ]; then
    echo "Directory exists"
fi

# Readable, writable, executable
if [ -r "/etc/hosts" ]; then echo "File is readable"; fi
if [ -w "/tmp/test.txt" ]; then echo "File is writable"; fi
if [ -x "/usr/bin/bash" ]; then echo "File is executable"; fi

# File not empty
if [ -s "/var/log/syslog" ]; then
    echo "Log file is not empty"
fi

# Comprehensive example
check_file() {
    local file="$1"
    
    if [ ! -e "$file" ]; then
        echo "Error: $file does not exist"
        return 1
    fi
    
    [ -f "$file" ] && echo "Type: Regular file"
    [ -d "$file" ] && echo "Type: Directory"
    [ -L "$file" ] && echo "Type: Symbolic link"
    [ -r "$file" ] && echo "Readable: Yes" || echo "Readable: No"
    [ -w "$file" ] && echo "Writable: Yes" || echo "Writable: No"
    [ -x "$file" ] && echo "Executable: Yes" || echo "Executable: No"
}

check_file "/etc/hosts"
```

### Loops

#### for Loop

```bash
#!/bin/bash

# for loop - Loop over a list
for fruit in apple banana mango orange; do
    echo "Fruit: $fruit"
done

# Loop over a range
for i in {1..10}; do
    echo "Number: $i"
done

# Loop with step
for i in {0..20..5}; do
    echo "Step: $i"
done

# C-style for loop
for ((i=1; i<=5; i++)); do
    echo "Count: $i"
done

# Loop over files
for file in /var/log/*.log; do
    echo "Processing: $file"
    wc -l "$file"
done

# Loop over command output
for user in $(cat /etc/passwd | cut -d: -f1); do
    echo "User: $user"
done
```

#### while and until Loops

```bash
#!/bin/bash

# while loop - repeat while condition is true
count=1
while [ $count -le 5 ]; do
    echo "Count: $count"
    count=$((count + 1))
done

# Read file line by line
while IFS= read -r line; do
    echo "Line: $line"
done < /etc/hosts

# Infinite loop with break
while true; do
    echo "Checking service..."
    if systemctl is-active --quiet nginx; then
        echo "nginx is running!"
        break
    fi
    sleep 5
done

# until loop (opposite of while - runs until condition is TRUE)
until [ -f /tmp/done.flag ]; do
    echo "Waiting for task to complete..."
    sleep 2
done
echo "Task completed!"
```

#### select — Interactive Menus

```bash
select fruit in "apple" "banana" "exit"; do
    case $fruit in
        apple) echo "You chose apple" ;;
        banana) echo "You chose banana" ;;
        exit) break ;;
    esac
done
```

#### continue and break

```bash
# Skip even numbers
for i in {1..10}; do
    if [ $((i % 2)) -eq 0 ]; then
        continue    # Skip this iteration
    fi
    echo "Odd: $i"
done

# Stop loop when limit hit
for i in {1..100}; do
    if [ $i -eq 10 ]; then
        break    # Exit loop entirely
    fi
    echo "$i"
done
```

### Reading User Input

```bash
#!/bin/bash

# Basic read
read name
echo "Hello, $name"

# Read with prompt message
read -p "Enter your name: " name
echo "Hello, $name!"

# Read with timeout (5 seconds)
read -t 5 -p "Enter value (5s timeout): " value
if [ $? -ne 0 ]; then
    echo "Timeout! Using default value."
    value="default"
fi

# Read password (hidden input)
read -sp "Enter password: " password
echo ""    # New line after hidden input
echo "Password received (length: ${#password})"

# Read into array
read -a fruits -p "Enter fruits (space separated): "
echo "First fruit: ${fruits[0]}"
echo "All fruits: ${fruits[@]}"

# Read from file
while IFS= read -r line; do
    echo "-> $line"
done < config.txt

# Read with delimiter
IFS=',' read -ra items <<< "apple,banana,mango"
for item in "${items[@]}"; do
    echo "Item: $item"
done
```

### Exit Status and Exit Codes

`$?` is the exit status of the last executed command — `0` = success, any non-zero value (1–255) = failure.

```bash
#!/bin/bash

# Check if previous command succeeded
ping -c 1 google.com > /dev/null 2>&1
if [ $? -eq 0 ]; then
    echo "Internet is reachable"
else
    echo "No internet connection!"
fi
```

Common exit codes: `0` Success · `1` General error · `2` Misuse of shell command · `126` Command found but not executable · `127` Command not found · `128+N` Killed by signal N (e.g. `130` Script terminated with Ctrl+C — see the Signals Reference under Process Management)

```bash
# Store exit status immediately (it changes after next command!)
ls /nonexistent/path 2>/dev/null
STATUS=$?
echo "Exit status was: $STATUS"

# Using || and && with exit status
mkdir /tmp/mydir && echo "Created successfully"
rm /nonexistent 2>/dev/null || echo "File not found, skipping"

# Return custom exit codes from functions/scripts
validate_input() {
    if [ -z "$1" ]; then
        echo "Error: Empty input"
        return 1     # Return non-zero = error
    fi
    return 0         # Success
}

validate_input ""
echo "Return value: $?"   # Prints: 1
```

```bash
# exit with custom codes
#!/bin/bash
if [ ! -f "$1" ]; then
    echo "Error: file not found"
    exit 2
fi
echo "File found"
exit 0
```

### Debugging a Script

```bash
# Method 0: Check syntax only, without running anything
bash -n script.sh
# Reports syntax errors (missing "fi", unmatched quotes, etc.)
# without executing a single command — always run this first

# Method 1: Run with -x flag (trace mode - prints each command before executing)
bash -x script.sh

# Method 2: Run with -v flag (verbose - prints script lines as they're read)
bash -v script.sh

# Method 3: Combine both
bash -xv script.sh

# Method 4: Add debug inside script
#!/bin/bash
set -x    # Turn on trace mode
# ... your code ...
set +x    # Turn off trace mode

# Method 5: set options for safer scripts
set -e    # Exit immediately if any command fails
set -u    # Treat unset variables as errors
set -o pipefail  # Catch errors in pipelines
set -x    # Trace mode

# Best practice - combine them:
set -euo pipefail

# Method 6: Debug specific section only
#!/bin/bash
echo "Before debug section"
set -x
# This section will be traced
result=$(ls /nonexistent 2>&1)
echo "Result: $result"
set +x
echo "After debug section"

# Method 7: echo statements for manual tracing
echo "[DEBUG] Variable value: $my_var"
echo "[DEBUG] About to run: $command"
```

### set -e — Exit on Error

`set -e` makes the script exit immediately when any command returns a non-zero exit status (fails).

```bash
#!/bin/bash
set -e    # Exit on error

echo "Step 1: Starting"
cp /etc/hosts /tmp/hosts_backup    # If this fails, script stops
echo "Step 2: File copied"
ls /nonexistent/dir                # This fails - script exits here
echo "Step 3: Never reached"      # This will NOT execute
```

Recommended script safety settings:

```bash
#!/bin/bash
set -euo pipefail

# -e  = Exit on error
# -u  = Treat unset variables as errors
# -o pipefail = Exit if any part of a pipe fails
```

Bypassing `set -e` when needed:

```bash
set -e

# Use || true to allow a command to fail without exiting
rm /tmp/file.txt || true         # Won't stop script if file missing

# Use if-statement (doesn't trigger set -e)
if ! some_command; then
    echo "Command failed, handling it..."
fi

# Temporarily disable
set +e    # Turn off exit-on-error
risky_command
set -e    # Turn it back on
```

> `set -e` does **not** trigger inside `if`/`while` conditions, in `cmd || true`, or on the left of `&&`. Don't treat it as complete error handling; check critical commands explicitly.

## Advanced Shell Scripting

### Subshell ( ) vs Grouping { }

```bash
(cd /tmp && rm -rf *)     # runs in a SUBSHELL — cd doesn't affect the parent shell
{ cd /tmp && rm -rf *; }  # runs in the CURRENT shell — cd affects your session; needs trailing ;

x=10
(x=20); echo $x    # prints 10 — subshell variables don't leak out
{ x=20; }; echo $x  # prints 20 — same shell, variable changes persist
```

> Interview one-liner: `()` forks a child shell (isolates variables/cd), `{}` does not.

### Functions

```bash
#!/bin/bash

# Method 1: function keyword
function greet() {
    echo "Hello, $1!"
}

# Method 2: shorthand (more portable)
greet() {
    echo "Hello, $1!"
}

# Call function
greet "Hitesh"
greet "World"

# Function with return value
add_numbers() {
    local result=$(( $1 + $2 ))
    echo $result    # "Return" via echo/stdout
}

sum=$(add_numbers 10 20)
echo "Sum: $sum"

# Function with exit status
is_file_exists() {
    if [ -f "$1" ]; then
        return 0    # True/success
    else
        return 1    # False/failure
    fi
}
# `return` only exits the function (control goes back to the caller with an exit status in `$?`). `exit` terminates the entire script/shell. Using `exit` inside a function you meant to just `return` from is a common bug — it kills the whole script.

if is_file_exists "/etc/hosts"; then
    echo "File exists!"
fi

# Local variables (prevent polluting global scope)
my_function() {
    local local_var="I am local"
    global_var="I am global"
    echo "Inside function: $local_var"
}

my_function
echo "Global: $global_var"    # Works
echo "Local: $local_var"      # Empty - local variable not accessible outside

# Recursive function
factorial() {
    local n=$1
    if [ $n -le 1 ]; then
        echo 1
    else
        local prev=$(factorial $((n - 1)))
        echo $(( n * prev ))
    fi
}

echo "5! = $(factorial 5)"
```

### case Statement

Clean alternative to multiple if-elif conditions — especially useful for menus and option parsing.

```bash
#!/bin/bash

# Basic case statement
read -p "Enter your choice (1-3): " choice
case $choice in
    1)
        echo "You selected Option 1"
        ;;
    2)
        echo "You selected Option 2"
        ;;
    3)
        echo "You selected Option 3"
        ;;
    *)
        echo "Invalid choice!"
        ;;
esac

# Pattern matching
day=$(date +%A)
case $day in
    Monday|Tuesday|Wednesday|Thursday|Friday)
        echo "It's a weekday"
        ;;
    Saturday|Sunday)
        echo "It's the weekend!"
        ;;
esac

# Real-world: service manager script
SERVICE=$1
ACTION=$2

case $ACTION in
    start)
        systemctl start $SERVICE
        echo "$SERVICE started"
        ;;
    stop)
        systemctl stop $SERVICE
        echo "$SERVICE stopped"
        ;;
    restart)
        systemctl restart $SERVICE
        echo "$SERVICE restarted"
        ;;
    status)
        systemctl status $SERVICE
        ;;
    *)
        echo "Usage: $0 <service> {start|stop|restart|status}"
        exit 1
        ;;
esac
```

### Arrays

```bash
#!/bin/bash

# Declare and initialize array
fruits=("apple" "banana" "mango" "orange")

# Access elements (0-indexed)
echo "${fruits[0]}"     # apple
echo "${fruits[1]}"     # banana
echo "${fruits[-1]}"    # orange (last element)

# All elements
echo "${fruits[@]}"     # All elements
echo "${fruits[*]}"     # All elements as one string

# Number of elements
echo "${#fruits[@]}"    # 4

# Add element
fruits+=("grape")
fruits[5]="cherry"

# Loop over array
for fruit in "${fruits[@]}"; do
    echo "-> $fruit"
done

# Array with index
for i in "${!fruits[@]}"; do
    echo "[$i] = ${fruits[$i]}"
done

# Remove element
unset fruits[1]         # Remove "banana"

# Associative arrays (key-value pairs - like dictionaries)
declare -A person
person[name]="Hitesh"
person[age]=25
person[city]="Mumbai"

echo "Name: ${person[name]}"
echo "All keys: ${!person[@]}"
echo "All values: ${person[@]}"

# Practical: store server list
servers=("web1.example.com" "web2.example.com" "db1.example.com")
for server in "${servers[@]}"; do
    echo "Checking $server..."
    ping -c 1 $server > /dev/null && echo "OK $server UP" || echo "FAIL $server DOWN"
done
```

### String Manipulation

```bash
str="Hello World"

echo ${#str}              # length: 11
echo ${str:0:5}           # substring from index 0, length 5: "Hello"
echo ${str:6}              # from index 6 to end: "World"
echo ${str/World/Bash}    # replace first match: "Hello Bash"
echo ${str//o/0}          # replace all matches: "Hell0 W0rld"
echo ${str^^}              # uppercase: "HELLO WORLD"
echo ${str,,}              # lowercase: "hello world"
```

### Arithmetic

#### Arithmetic Expansion $(( ))

The modern, preferred way to do math in bash — evaluates an expression and returns the result.

```bash
echo $((5 + 3))          # 8
x=$((10 * 2))
echo $x                  # 20
echo $((i % 2))           # remainder (used constantly for even/odd checks)
count=$((count + 1))      # increment a variable
```

Supports `+ - * / %` and parentheses for grouping. Prefer this over `let` or `expr` — no risk of word-splitting, and it's easier to read.

> **Gotcha:** arithmetic expansion only supports integers. `echo $((5/2))` gives `2`, not `2.5`. For decimals, use `bc` or `awk`:

```bash
echo "5/2" | bc -l        # 2.50000000000000000000
awk 'BEGIN{print 5/2}'    # 2.5
```

#### let and expr

```bash
let x=5+3
echo $x            # 8

y=$(expr 5 + 3)
echo $y            # 8
```

### Parameter Expansion Cheat Sheet

| Form | Result |
| --- | --- |
| `${v:-default}` | Use `default` if `v` is unset or empty |
| `${v:?message}` | **Abort with message** if unset/empty (great for required config) |
| `${v:+alt}` | `alt` if `v` is set, else empty |
| `${v#prefix}` / `${v##*/}` | Strip shortest / longest matching prefix (`##*/` = basename) |
| `${v%suffix}` / `${v%%.*}` | Strip shortest / longest matching suffix (`%%.*` removes all extensions) |
| `${!name}` | Indirect: value of the variable whose name is in `name` |

```bash
f=/var/log/app.tar.gz
echo "${f##*/}"   # app.tar.gz     ${f%.gz} -> /var/log/app.tar   ${f%%.*} -> /var/log/app
: "${DB_HOST:?DB_HOST must be set}"
```

### trap — Signal Handling

```bash
#!/bin/bash

# Catch Ctrl+C (SIGINT)
trap "echo 'Ctrl+C pressed! Exiting...'; exit 1" SIGINT

# Cleanup on exit
cleanup() {
    echo "Cleaning up temporary files..."
    rm -f /tmp/script_temp_*
    echo "Cleanup done."
}
trap cleanup EXIT    # Always run cleanup when script exits
```

Common signals: `SIGINT (2)` Ctrl+C · `SIGTERM (15)` kill command (graceful) · `SIGKILL (9)` kill -9 (cannot be caught!) · `SIGHUP (1)` Terminal closed / reload config · `EXIT` Script exits (any reason) · `ERR` Any command fails

```bash
# Real-world example: database backup with cleanup
BACKUP_FILE="/tmp/backup_$(date +%F).sql"

trap "rm -f $BACKUP_FILE; echo 'Backup interrupted and temp file removed'; exit 1" SIGINT SIGTERM

echo "Starting backup..."
mysqldump -u root mydb > $BACKUP_FILE
echo "Backup complete: $BACKUP_FILE"

# Temporarily ignore a signal
trap "" SIGINT    # Ignore Ctrl+C
echo "Critical section - cannot be interrupted"
sleep 5
trap SIGINT       # Restore default behavior
```

### exec

The shell builtin `exec` replaces the current shell process with the specified program instead of spawning a child. In scripts it is also used to redirect all subsequent output (and, with numbered descriptors, to open custom file descriptors — see File Descriptors under Process Management).

```bash
exec /bin/bash         # replaces the current shell with bash
exec bash              # replaces current shell with a new bash instance
exec > output.log      # redirect all subsequent script output to a file
exec 2>&1              # redirect stderr to stdout for rest of script
```

### Quoting, Word Splitting, and Classic Traps

```bash
for f in $(ls *.log); do ...      # BREAKS on spaces/newlines. Use a glob: for f in *.log; do
find . -name '*.log' -print0 | while IFS= read -r -d '' f; do rm -- "$f"; done   # safe for any filename
[ -z $var ]                       # breaks when var is empty/has spaces. Quote it: [ -z "$var" ]  (or use [[ ]])
cd "$dir" || exit 1               # never continue after a failed cd (the next rm runs in the wrong place)
local out; out=$(cmd)             # `local out=$(cmd)` MASKS cmd's exit status (always 0). Declare, then assign.
```

> `set -e` does **not** trigger inside `if`/`while` conditions, in `cmd || true`, or on the left of `&&`. Don't treat it as complete error handling; check critical commands explicitly.

### Production Script Template

```bash
#!/usr/bin/env bash
set -Eeuo pipefail                       # -E: ERR trap also fires inside functions
IFS=$'\n\t'
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
LOCK_FILE="/var/lock/$(basename "$0").lock"
TMP_DIR="$(mktemp -d)"

log()  { printf '%s [%s] %s\n' "$(date -u +%FT%TZ)" "$1" "${*:2}" >&2; }
die()  { log ERROR "$*"; exit 1; }
cleanup() { rm -rf "$TMP_DIR"; }
trap cleanup EXIT
trap 'log ERROR "failed at line $LINENO: $BASH_COMMAND"' ERR

usage() { echo "Usage: $0 [-n] -e <env>" >&2; exit 2; }
DRY_RUN=0 ENVIRONMENT=""
while getopts "ne:h" opt; do
  case $opt in
    n) DRY_RUN=1 ;;
    e) ENVIRONMENT=$OPTARG ;;
    *) usage ;;
  esac
done
[[ -n $ENVIRONMENT ]] || usage

require_cmd() { command -v "$1" >/dev/null || die "missing dependency: $1"; }
require_cmd jq; require_cmd curl

exec 9>"$LOCK_FILE"; flock -n 9 || die "another instance is running"   # no overlapping runs

run() { if (( DRY_RUN )); then log INFO "[dry-run] $*"; else "$@"; fi; }

main() {
  log INFO "starting for $ENVIRONMENT"
  run echo "do the work here"
  log INFO "done"
}
main "$@"
```

**Make scripts idempotent** (safe to run twice): `mkdir -p`, `ln -sfn`, `grep -q 'line' f || echo 'line' >> f`, `command -v tool || install_tool`, `rm -f`.

### Tooling

```bash
shellcheck script.sh                  # static analysis: catches quoting bugs, bashisms (apt install shellcheck)
shfmt -w script.sh                    # formatter
bash -n script.sh                     # syntax only
PS4='+ ${BASH_SOURCE##*/}:${LINENO}: ' bash -x script.sh    # readable xtrace with file:line
mapfile -t lines < file               # read a file into an array (bash 4+; macOS ships 3.2)
```

Test with **bats** (`bats-core`) for scripts that matter.

### bash vs POSIX sh ("Bashisms")

| Works only in bash | POSIX alternative |
| --- | --- |
| `[[ ... ]]`, `=~` | `[ ... ]`, `case`, `expr`/`grep` |
| arrays, `declare -A` | positional params / newline-delimited strings |
| `<<<` here-string, `<( )` | `echo "$x" \|` / temp files |
| `{1..5}`, `${v^^}` | `seq 1 5`, `tr` |
| `function name {}` | `name() {}` |

Alpine/BusyBox and Debian's `/bin/sh` (dash) are not bash. Use `#!/usr/bin/env bash` when you need bash, or verify with `dash -n script.sh` / `checkbashisms`.

## I/O Redirection & Pipelines

Linux programs use three standard streams:

- **stdin (0)** — Standard Input (where a program reads input from, usually the keyboard)
- **stdout (1)** — Standard Output (normal output shown on the terminal)
- **stderr (2)** — Standard Error (error messages shown on the terminal)

| Symbol | Purpose |
| --- | --- |
| `>` | Redirect stdout to a file (overwrites existing contents) |
| `>>` | Redirect stdout to a file, appending instead of replacing |
| `2>` | Redirect stderr only to a file; normal output still shows on terminal |
| `2>>` | Append stderr to a file without overwriting existing contents |
| `&>` | Redirect both stdout and stderr to the same file (Bash shortcut) |
| `2>&1` | Redirect stderr to wherever stdout is currently going |
| `< file` | Use the specified file as the program's stdin instead of the keyboard |
| `/dev/null` | A "black hole" device — anything redirected here is discarded permanently |

> Easy to remember: `>` replace · `>>` append · `2>` errors only · `2>&1` combine normal output + errors · `<` read input from a file · `/dev/null` throw the output away.

```bash
# Basic redirects
ls > filelist.txt           # Save output to file (overwrite)
ls >> filelist.txt          # Append output to file
ls /noexist 2> errors.txt   # Save errors to file
ls /noexist 2>> errors.txt  # Append errors

# Redirect both stdout and stderr
ls /valid /noexist &> all_output.txt
ls /valid /noexist > output.txt 2>&1   # Same effect

# Discard output (silence commands)
command > /dev/null 2>&1    # Completely silent
command 2>/dev/null         # Silence errors only

# Redirect to both screen and file (tee)
ls -l | tee output.txt          # Show AND save
ls -l | tee -a output.txt       # Show AND append

# Input redirect
mysql -u root -p database < dump.sql    # Feed SQL file
sort < unsorted.txt > sorted.txt        # Sort file

# Here-string
grep "pattern" <<< "This is the string to search"
```

### tee — Read stdin and Write to Both Screen and File

`tee` reads data from standard input and writes it both to standard output and to one or more files. This makes it useful when you want to **see command output on the terminal while also saving it to a file**.

```bash
ls -l | tee output.txt          # displayed on the terminal and saved to output.txt
ls -l | tee -a output.txt       # -a appends to the file
```

#### Common Examples

```bash
df -h | tee disk_usage.txt                       # Save command output while still seeing it
ps aux | grep nginx | tee nginx_processes.txt    # Save a pipeline result

# Use tee with sudo when writing to a protected file:
echo "test" | sudo tee /etc/example.conf

# Append to a protected file:
echo "another line" | sudo tee -a /etc/example.conf
```

> `sudo echo "text" > /etc/example.conf` usually does **not** work as expected because the shell performs the `>` redirection before `sudo` is applied. `sudo tee` allows the file-writing operation itself to run with elevated privileges.

Conceptually:

```text
command
   ↓
stdout
   ↓
 tee ─────→ file
   │
   └──────→ terminal
```

### Pipelines

A pipeline (`|`) connects the stdout of one command to the stdin of another, chaining commands to process data progressively.

```bash
# Basic pipeline
ls -l | grep ".sh"                    # Find .sh files
cat /etc/passwd | grep "hitesh"      # Find user
ps -ef | grep nginx                   # Find process

# Multiple pipes (pipeline chain)
cat /var/log/auth.log | grep "Failed" | awk '{print $11}' | sort | uniq -c | sort -rn | head -10
# Find top 10 IPs with failed SSH attempts

# Real-world pipeline examples
cat file.txt | wc -l                          # Count lines in a file
wc -l < file.txt                              # More efficient (no cat needed)

ps aux | grep nginx | grep -v grep | wc -l    # Find and count processes

ps aux --sort=-%cpu | head -5                 # Monitor CPU-heavy processes

cat access.log | awk '{print $1}' | sort | uniq   # Find unique IPs in a web log

echo "Hello World 2024" | sed 's/World/Linux/' | awk '{print $1, $3}'   # sed + awk

# Named pipe (FIFO)
mkfifo mypipe
command1 > mypipe &
command2 < mypipe
```

### Here-Documents (heredoc)

Allows providing multi-line input to a command inline in the script.

```bash
#!/bin/bash

# Basic heredoc
cat << EOF
Hello World
This is a multi-line
text block
EOF

# Heredoc without variable expansion (use 'EOF' with quotes)
cat << 'EOF'
Variables like $HOME will NOT be expanded here
This is literal text
EOF

# Heredoc with variable expansion
NAME="Hitesh"
cat << EOF
Hello, $NAME!
Your home directory is: $HOME
Today is: $(date)
EOF

# Write file using heredoc
cat > /etc/myapp/config.conf << EOF
APP_NAME=MyApp
PORT=8080
DEBUG=false
LOG_LEVEL=info
EOF

# Send email with heredoc
mail -s "Alert" admin@example.com << EOF
Dear Admin,

Disk usage on $(hostname) has exceeded 80%.
Current usage: $(df -h / | tail -1 | awk '{print $5}')

Please take action.

Regards,
Monitoring System
EOF

# Pass SQL via heredoc
mysql -u root -p << SQL
USE mydb;
SELECT * FROM users WHERE active=1;
QUIT
SQL
```

### Process Substitution

Lets a command's output be treated as if it were a file.

```bash
diff <(sort file1.txt) <(sort file2.txt)   # compare two sorted streams without temp files
cat <(echo "a") <(echo "b")
```

## Linux Directory Structure

The Linux filesystem follows the Filesystem Hierarchy Standard (FHS), which standardizes directory structure across all distributions.

### Directory Reference

| Directory | Purpose | Examples |
| --- | --- | --- |
| `/` | Root directory; the top-level directory. Everything in Linux starts from here. |  |
| `/bin` | Essential user commands (ls, cp, mv, rm, cat, etc.). Required for booting and basic system operation. | `ls`, `cp`, `mv`, `cat`, `echo` |
| `/boot` | Bootloader files, Linux kernel (vmlinuz), initramfs, and GRUB configuration used during system startup. | `vmlinuz`, `grub/`, `initrd.img` |
| `/dev` | Device files representing hardware (disks, USB, terminals, etc.). In Linux, devices are treated as files. | `/dev/sda`, `/dev/null`, `/dev/tty` |
| `/etc` | System-wide configuration files (network, users, services, SSH, DNS, etc.). No user data is stored here. | `/etc/passwd`, `/etc/fstab`, `/etc/ssh/` |
| `/home` | Home directories for normal users (e.g., /home/alice, /home/john). Stores personal files and settings. | `/home/hitesh`, `/home/user1` |
| `/lib` | Essential shared libraries required by programs in /bin and /sbin. Similar to DLLs in Windows. | `libc.so`, `libm.so` |
| `/lost+found` | Files recovered by `fsck` (one per ext4 filesystem) |  |
| `/media` | Automatically mounted removable media like USB drives, DVDs, and external hard disks. | `/media/usb`, `/media/cdrom` |
| `/mnt` | Temporary mount point used by administrators for manually mounting filesystems. | `mount /dev/sdb1 /mnt` |
| `/opt` | Optional or third-party software installed outside the default package manager (e.g., Oracle, Tomcat). | `/opt/google/chrome`, `/opt/docker/` |
| `/proc` | Virtual filesystem containing live process and kernel information (CPU, memory, processes). Files are generated by the kernel, not stored on disk. | `/proc/cpuinfo`, `/proc/meminfo` |
| `/root` | Home directory of the root (administrator) user. Different from the root directory (/). | `/root/.bashrc` |
| `/run` | Runtime data such as PID files, sockets, and lock files. Cleared automatically after reboot. Runtime state since boot. | `/run/user/<UID>`, `docker.sock` |
| `/sbin` | Essential system administration commands (fsck, reboot, shutdown, mkfs, iptables). Mainly used by root. | `fsck`, `mount`, `shutdown`, `iptables` |
| `/srv` | Data served by system services such as web servers (HTTP), FTP servers, or Git repositories. |  |
| `/sys` | Virtual filesystem exposing kernel, driver, and hardware information. Used for hardware management. |  |
| `/tmp` | Temporary files created by users and applications. Often cleaned automatically after reboot or periodically. | Session data, temp downloads |
| `/usr` | User applications, utilities, libraries, documentation, and shared resources. Most installed software resides here. | `/usr/bin/python3`, `/usr/lib/` |
| `/var` | Variable data that changes frequently, including logs, cache, mail, spool files, databases, and temporary application data. | `/var/log/`, `/var/cache/`, `/var/mail/` |

`/etc/hostname` stores just this machine's hostname (one line). `/etc/hosts` maps hostnames/IPs for local name resolution:

```bash
cat /etc/hostname
# webserver01

cat /etc/hosts
# 127.0.0.1   localhost
# 192.168.1.5 webserver01
```

### Modern Layout Note: /bin, /sbin, /lib Are Symlinks

On current distros (Ubuntu, Debian 12+, Fedora, RHEL 8+), `/bin`, `/sbin`, and `/lib` are symlinks into `/usr`:

```bash
ls -ld /bin /sbin /lib
# lrwxrwxrwx ... /bin -> usr/bin
```

### Important Files Inside Each Directory

#### /etc (System Configuration)

| File | What it does |
| --- | --- |
| `passwd`, `shadow`, `group`, `gshadow` | User accounts, password hashes, groups |
| `sudoers`, `sudoers.d/` | Who may use `sudo` (edit with `visudo`) |
| `fstab` | Filesystems mounted at boot |
| `hosts` | Static hostname-to-IP mappings |
| `hostname` | This machine's name |
| `resolv.conf` | DNS servers (often managed by systemd-resolved) |
| `nsswitch.conf` | Lookup order for hosts, users, groups |
| `os-release` | Distro name and version |
| `ssh/sshd_config`, `ssh/ssh_config` | SSH server and client settings |
| `crontab`, `cron.d/`, `cron.daily/` | System-wide scheduled jobs |
| `profile`, `bash.bashrc` (`bashrc` on RHEL) | System-wide shell startup |
| `environment` | System-wide environment variables (Debian/Ubuntu) |
| `shells`, `services` | Valid login shells, service-name-to-port map |
| `apt/sources.list`, `yum.repos.d/` | Package repositories |
| `default/grub` | GRUB boot settings (then run `update-grub`) |
| `systemd/system/` | Your own service unit files and overrides |
| `issue`, `motd` | Banner before login, message after login |
| `localtime`, `timezone` | System time zone |

#### /var (Data That Changes)

| Path | What it does |
| --- | --- |
| `log/` | Logs (`syslog`, `auth.log`, `nginx/`, `journal/`) |
| `cache/` | Re-creatable cached data (e.g. downloaded `.deb` files in `apt/`) |
| `lib/` | Persistent program state (`dpkg/` package database, `docker/`, `mysql/`) |
| `spool/` | Queued jobs: cron tabs, mail, print |
| `tmp/` | Temp files that **survive reboot** (`/tmp` is usually cleared) |
| `www/` | Default web root on Debian/Ubuntu |

#### /proc and /sys (Virtual, Generated by the Kernel)

| Path | What it shows |
| --- | --- |
| `/proc/cpuinfo`, `/proc/meminfo` | CPU and memory details |
| `/proc/loadavg`, `/proc/uptime` | Load average, uptime in seconds |
| `/proc/version`, `/proc/cmdline` | Kernel version, boot parameters |
| `/proc/mounts` | Currently mounted filesystems |
| `/proc/<PID>/` | Per-process info: `cmdline`, `status`, `environ`, `fd/`, `cwd`, `exe` |
| `/proc/sys/` | Kernel settings you can change (`sysctl`) |
| `/sys/class/net/`, `/sys/block/` | Network interfaces, disks |

#### /dev (Devices)

| File | What it does |
| --- | --- |
| `null` | Discards everything written; reads as empty |
| `zero` | Endless zero bytes |
| `random`, `urandom` | Random bytes |
| `tty`, `pts/` | Terminals |
| `stdin`, `stdout`, `stderr` | Links to file descriptors 0, 1, 2 |
| `sda`, `sda1`, `nvme0n1`, `loop0` | Disks, partitions, NVMe drives, loop devices |

#### /boot

| File | What it does |
| --- | --- |
| `vmlinuz-*` | Compressed Linux kernel |
| `initrd.img-*` / `initramfs-*` | Temporary root filesystem used during boot |
| `grub/grub.cfg` | Generated boot menu (don't edit by hand) |
| `config-*`, `System.map-*` | Kernel build config and symbol map |
| `efi/` | EFI system partition (UEFI systems) |

#### /usr

| Path | What it does |
| --- | --- |
| `bin/`, `sbin/` | Most user and admin commands |
| `lib/` | Libraries for those commands |
| `local/` | Software you installed manually (`make install` default) |
| `share/` | Architecture-independent data: docs, man pages, icons |
| `include/` | C/C++ header files |

#### A User's Home Directory (Hidden Files Start With .)

| File | What it does |
| --- | --- |
| `.bashrc` | Aliases, prompt, functions for interactive shells |
| `.bash_profile`, `.profile` | Run at login: environment variables |
| `.bash_logout` | Runs when a login shell exits |
| `.bash_history` | Saved command history |
| `.ssh/authorized_keys` | Public keys allowed to log in as this user |
| `.ssh/known_hosts` | Servers you have connected to before |
| `.ssh/id_ed25519` | Your private key (permissions must be `600`) |
| `.ssh/config` | Per-host SSH shortcuts |
| `.config/`, `.local/`, `.cache/` | Per-user app settings, data, cache |
| `.viminfo`, `.gitconfig` | Vim state, Git identity and settings |

## Linux Boot Process

### Complete Boot Flow

```text
Power ON
BIOS / UEFI -> POST (Power-On Self Test) -> Detects hardware
Bootloader (GRUB) -> Loads kernel + initramfs into memory
Linux Kernel -> Initializes drivers, mounts root filesystem
systemd (PID 1) -> Starts services and targets
Login Prompt (CLI or GUI)
```

### Stage 1 — BIOS / UEFI

- Performs POST (Power-On Self Test)
- Detects and initializes hardware (CPU, RAM, disk, keyboard)
- Finds bootable device from configured boot order
- Loads bootloader from MBR (legacy) or EFI partition (modern UEFI)

| BIOS | UEFI |
| --- | --- |
| Legacy standard | Modern replacement |
| Uses MBR (512 bytes) | Uses GPT partition table |
| Limited to 2TB drives | Supports drives >2TB |
| Slower boot | Faster boot |
| Basic text interface | Graphical interface possible |

### Stage 2 — GRUB Bootloader

- Located at `/boot/grub/`
- Presents boot menu (OS selection, kernel version selection)
- Loads the kernel (`/boot/vmlinuz-*`) and initramfs (`/boot/initrd.img-*`) into memory
- Passes kernel parameters (e.g., `quiet splash`)

```bash
# View/edit GRUB config
cat /etc/default/grub
sudo update-grub

# GRUB command line (if GRUB fails to boot, press 'e' to edit)
# grub rescue> - appears when GRUB is broken

# Fix broken GRUB:
grub-install /dev/sda
update-grub
```

### Stage 3 — Linux Kernel

- Decompresses itself into memory
- Initializes CPU, memory management, device drivers
- Mounts temporary root filesystem from initramfs
- Detects and loads hardware modules
- Mounts actual root filesystem (`/`)
- Starts the first user-space process: systemd (PID 1)

```bash
uname -r               # Show kernel version
dmesg                  # View kernel boot messages
dmesg | grep -i error  # Check for hardware errors during boot
ls /boot/               # View available kernels
```

### Stage 4 — systemd

- First userspace process (PID = 1)
- Manages all services, mounts, and targets
- Parallel service startup (faster than old init)

```bash
ps -p 1                          # Verify PID 1 is systemd
systemd-analyze                  # Show total boot time
systemd-analyze blame            # Time taken by each service
systemd-analyze critical-chain   # Critical path in boot

systemctl list-units --type=service    # All services
systemctl get-default                  # Current boot target
```

### Stage 5 — Targets (Replaced Runlevels)

| Old Runlevel | systemd Target | Purpose |
| --- | --- | --- |
| 0 | `poweroff.target` | Shutdown |
| 1 | `rescue.target` | Single-user mode |
| 2 | `multi-user.target` | Multi-user, no networking (Debian legacy) |
| 3 | `multi-user.target` | CLI only |
| 4 | unused | User-definable |
| 5 | `graphical.target` | GUI desktop |
| 6 | `reboot.target` | Reboot |

```bash
systemctl get-default                         # Current target
systemctl set-default multi-user.target       # Set CLI mode
systemctl set-default graphical.target        # Set GUI mode
systemctl isolate rescue.target               # Switch to rescue mode now
```

## systemd Deep Dive

### Service Management with systemctl

```bash
systemctl status nginx          # Check service status
systemctl start nginx           # Start service
systemctl stop nginx            # Stop service
systemctl restart nginx         # Restart service
systemctl reload nginx          # Reload config (no downtime)
systemctl enable nginx          # Auto-start on boot
systemctl disable nginx         # Remove from boot startup
systemctl is-active nginx       # Check if running (returns 0 or non-zero)
systemctl list-units --failed   # List failed services
```

### Unit Types and Where Files Live

`.service` (processes) · `.timer` (schedules) · `.socket` (socket activation) · `.mount`/`.automount` · `.target` (groups, like runlevels) · `.path` (file watchers).

| Location | Purpose | Precedence |
| --- | --- | --- |
| `/etc/systemd/system/` | **Yours** (units and overrides) | Highest |
| `/run/systemd/system/` | Runtime/transient | Middle |
| `/usr/lib/systemd/system/` | Packages ship here; **never edit** | Lowest |

### Writing a Service

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My App
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
EnvironmentFile=-/etc/myapp/env          # leading "-" = don't fail if missing
ExecStart=/opt/myapp/bin/myapp --port 8080   # absolute path; no shell syntax (no pipes/redirects/&&)
Restart=on-failure
RestartSec=5
LimitNOFILE=65535
StateDirectory=myapp                     # creates /var/lib/myapp owned by User=
# Hardening (check the score with: systemd-analyze security myapp)
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload             # REQUIRED after creating/editing unit files
sudo systemctl enable --now myapp        # start now and at boot
systemctl status myapp ; journalctl -u myapp -f
systemd-analyze verify /etc/systemd/system/myapp.service
```

| `Type=` | Use when |
| --- | --- |
| `simple` | Process stays in the foreground (default; most modern apps) |
| `forking` | Classic daemon that forks to background (set `PIDFile=`) |
| `oneshot` | Runs and exits (scripts, timers' jobs) |
| `notify` | App signals readiness via `sd_notify` |

**Dependencies vs ordering are separate:** `Wants=` (soft dependency), `Requires=` (hard: stops if the dependency fails), `After=`/`Before=` (**ordering only**, does not start anything). You usually need both, e.g. `Requires=postgresql.service` + `After=postgresql.service`.

### Overriding Packaged Units (Drop-ins)

```bash
sudo systemctl edit nginx            # creates /etc/systemd/system/nginx.service.d/override.conf
#   [Service]
#   LimitNOFILE=65535
#   ExecStart=                       # to REPLACE ExecStart, blank it first, then set the new one
#   ExecStart=/usr/sbin/nginx -g 'daemon off;'
systemctl cat nginx                  # base unit + all overrides, merged
systemctl show nginx -p LimitNOFILE  # effective value
sudo systemctl revert nginx          # drop your overrides
sudo systemctl mask foo              # make it impossible to start (stronger than disable)
```

### Timers (Modern cron)

```ini
# /etc/systemd/system/backup.service
[Unit]
Description=Nightly backup
[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh

# /etc/systemd/system/backup.timer
[Unit]
Description=Run backup nightly
[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true            # run on boot if a run was missed while powered off
RandomizedDelaySec=300     # spread load across a fleet
[Install]
WantedBy=timers.target
```

```bash
sudo systemctl enable --now backup.timer          # enable the TIMER, not the service
systemctl list-timers --all
systemd-analyze calendar "Mon..Fri *-*-* 09:00"   # test an OnCalendar expression
sudo systemd-run --on-calendar="+10m" /usr/local/bin/once.sh   # ad-hoc scheduled job
```

|  | cron | systemd timer |
| --- | --- | --- |
| Logs | mail / your redirect | `journalctl -u backup` automatically |
| Missed runs | skipped (needs anacron) | `Persistent=true` |
| Dependencies, resource limits, sandboxing | no | yes |
| Simplicity | one line | two unit files |

### Troubleshooting a Failed Service

```bash
systemctl status myapp                   # "Active: failed", exit status, last log lines
journalctl -xeu myapp --no-pager         # full logs with explanations
systemctl list-units --failed
sudo systemctl reset-failed myapp        # clear "start request repeated too quickly" (StartLimitBurst)
sudo -u myapp /opt/myapp/bin/myapp       # run exactly what the unit runs, as the unit's user
```

| Status in logs | Meaning |
| --- | --- |
| `status=203/EXEC` | `ExecStart` binary missing, not executable, wrong shebang/arch |
| `status=200/CHDIR` | `WorkingDirectory` does not exist |
| `status=217/USER` | `User=` does not exist |
| `status=226/NAMESPACE` | A sandbox option (`ProtectSystem`, `ReadWritePaths`) references a bad path |
| `status=1/FAILURE` | The app itself exited with an error. Read the app's log |

Works by hand but fails as a service? Compare: user, environment (services get a **minimal** env; no `.bashrc`), working directory, file permissions, SELinux/AppArmor (`ausearch -m avc -ts recent`), and `ProtectSystem` blocking writes.

## Practical Shell Script Examples

### Directory Backup Script

```bash
#!/bin/bash
set -euo pipefail

SRC="/home/user/data"
DEST="/backup"
DATE=$(date +%Y-%m-%d_%H-%M-%S)
BACKUP_FILE="$DEST/backup_$DATE.tar.gz"

mkdir -p "$DEST"

echo "[$(date)] Starting backup of $SRC..."
tar -czf "$BACKUP_FILE" "$SRC"
echo "[$(date)] Backup saved: $BACKUP_FILE"
echo "[$(date)] Size: $(du -sh $BACKUP_FILE | cut -f1)"
```

### Disk Usage Alert Script

```bash
#!/bin/bash
THRESHOLD=80
FILESYSTEM="/"

USAGE=$(df "$FILESYSTEM" | tail -1 | awk '{print $5}' | cut -d'%' -f1)

if [ "$USAGE" -gt "$THRESHOLD" ]; then
    echo "ALERT: Disk usage on $FILESYSTEM is ${USAGE}% (threshold: ${THRESHOLD}%)"
    df -h "$FILESYSTEM"
    # Send email
    # mail -s "Disk Alert on $(hostname)" admin@example.com <<< "Disk is $USAGE% full"
else
    echo "OK: Disk usage is ${USAGE}%"
fi
```

### Service Health Check

```bash
#!/bin/bash
SERVICES=("nginx" "mysql" "redis")

for service in "${SERVICES[@]}"; do
    if systemctl is-active --quiet "$service"; then
        echo "OK $service is running"
    else
        echo "DOWN $service is DOWN - attempting restart..."
        systemctl restart "$service" && echo "  -> Restarted successfully" || echo "  -> Restart FAILED!"
    fi
done
```

### Bulk User Creation from File

```bash
#!/bin/bash
USER_FILE="users.txt"

if [ ! -f "$USER_FILE" ]; then
    echo "Error: $USER_FILE not found"
    exit 1
fi

while IFS=',' read -r username password group; do
    if id "$username" &>/dev/null; then
        echo "User $username already exists, skipping..."
        continue
    fi
    
    useradd -m -s /bin/bash "$username"
    echo "$username:$password" | chpasswd
    usermod -aG "$group" "$username"
    echo "Created user: $username (group: $group)"
done < "$USER_FILE"
```

### Even or Odd Number Check

```bash
#!/bin/bash
read -p "Enter a number: " num

if ! [[ "$num" =~ ^-?[0-9]+$ ]]; then
    echo "Error: '$num' is not a valid integer"
    exit 1
fi

if [ $(( num % 2 )) -eq 0 ]; then
    echo "$num is EVEN"
else
    echo "$num is ODD"
fi
```

## Quick Reference Cheatsheet

### File Operations

```bash
ls -lah             # List all, long format, human-readable
cp -r src dst        # Copy recursively
mv old new           # Move/rename
rm -rf dir           # Force delete recursively
mkdir -p a/b/c        # Create nested dirs
touch file.txt        # Create empty file / update timestamp
```

### Text Processing

```bash
cat file             # Print file
less file             # Page through file
head -n 20 file        # First 20 lines
tail -f file            # Follow file in real time
grep -rn "text" .        # Recursive search with line numbers
sort file | uniq          # Sort + remove adjacent duplicates
cut -d: -f1 file           # Extract delimited field
awk '{print $1}' file       # Print first column
sed 's/old/new/g' file       # Replace text (global)
wc -l file                    # Count lines
```

### Process Management

```bash
ps aux             # All processes
top / htop         # Real-time monitor
kill -9 PID        # Force kill
jobs               # Background jobs
nohup cmd &        # Run persistently
```

### Permissions

```bash
chmod 755 file          # rwxr-xr-x
chmod +x file            # Add execute
chown user:group file     # Change owner
```

### Networking

```bash
ip addr show       # Show IPs
ss -tulnp          # Open ports
ping host          # Test connectivity
curl -I url        # HTTP headers
wget url            # Download
```

### Shell Scripting

```bash
#!/bin/bash
set -euo pipefail          # Safe script settings
VAR=$(command)             # Command substitution
[ -f file ]                # File test
$1, $2, $#, $@, $?         # Special variables
if/elif/else/fi            # Conditionals
for x in list; do; done    # For loop
while [ cond ]; do; done   # While loop
function_name() { }        # Define function
trap cleanup EXIT          # Signal handling
```

## Scenario-Based Troubleshooting

### Find and Terminate a Process Filling the Disk With Log Output

**Task:** A developer created a testing program that is continuously writing to a log file `/var/log/bad.log` and filling up the disk. You can check for example with `tail -f /var/log/bad.log`. This program is no longer needed. Find it and terminate it. Do not delete the log file.

```bash
tail -f /var/log/bad.log             # confirm something is writing to it
sudo lsof /var/log/bad.log           # find the process that has the file open
sudo fuser /var/log/bad.log          # alternative: PIDs using the file
sudo kill 1234                       # terminate it (use the PID found above)
```

### Find the IP Address With the Most Requests in an Access Log

**Task:** There's a web server access log file at `/home/admin/access.log`. The file consists of one line per HTTP request, with the requester's IP address at the beginning of each line (first column). Find what's the IP address that has the most requests in this file (there's no tie; the IP is unique). Write the solution into a file `/home/admin/highestip.txt`. For example, if your solution is "1.2.3.4", you can do `echo "1.2.3.4" > /home/admin/highestip.txt`

```bash
awk '{print $1}' /home/admin/access.log | sort | uniq -c | sort -nr | head -1 | awk '{print $2}' > /home/admin/highestip.txt
```

### Calculate the Average Score Truncated to Two Decimals

**Task:** There's a file `/home/admin/scores.txt` with two columns (the first number is a line number and the second one is a test score for example). Find the average (more precisely; the arithmetic mean: sum of numbers divided by how many numbers are there) of the numbers in the second column (find the average score). Use exactly two digits to the right of the decimal point. i. e., use exactly two "decimal digits" without any rounding. E.g.: if average = 21.349 , the solution is 21.34. If average = 33.1 , the solution is 33.10. Save the solution in the `/home/admin/solution` file, for example: `echo "123.45" > ~/solution`

**Tip:** There's `bc`, Python3, Golang and sqlite3 installed in this VM. **Test:** `md5sum /home/admin/solution` returns `6d4832eb963012f6d8a71a60fac77168`

```bash
vi python.py
```

```python
numbers = []

with open("/home/admin/scores.txt") as file:
    for line in file:
        parts = line.split()
        score = float(parts[1])
        numbers.append(score)

average = sum(numbers) / len(numbers)
average = int(average * 100) / 100

print(f"{average:.2f}")
```

```bash
python3 /home/user/python.py > /home/user/solution ; md5sum /home/user/solution
```

(An awk alternative that truncates instead of rounding is in the awk section: `awk '{s+=$2; n++} END {printf "%.2f\n", int(s/n*100)/100}'`.)

### Disk Is Full but du Doesn't Add Up

```bash
df -h ; df -i
sudo lsof +L1                           # deleted-but-open files (log deleted while the app still writes)
sudo umount /data 2>/dev/null; ls /data # files hidden beneath a mountpoint
```

Cause: deleted-open files, inode exhaustion (millions of tiny files: session dirs, mail queues), or data under a mountpoint. See the Disk Full Runbook under Disks, Filesystems & Storage.

### Server Is Slow / High Load

Run the 60-second checklist (see Kernel, Memory & Performance Troubleshooting). Decide: CPU (`us`), I/O (`wa`, `iostat await`), memory/swap (`si/so`), steal (`st` in a VM: noisy neighbor or burstable credits exhausted), or network (`sar -n TCP,ETCP`).

### Service Won't Start

`systemctl status` → `journalctl -xeu <svc>` → run the `ExecStart` command manually as the service user → check `203/EXEC`, ports in use (`ss -ltnp`), permissions, SELinux/AppArmor, missing `EnvironmentFile`. (See Troubleshooting a Failed Service under systemd Deep Dive.)

### Can't SSH In

```bash
ssh -vvv user@host                       # client view: where does it stop? (timeout vs refused vs publickey)
```

- Timeout → network/security group/NSG/firewall/route.
- `Connection refused` → nothing listening (`ss -tlnp | grep ssh`) or host firewall.
- `Permission denied (publickey)` → user, key, modes, `AllowUsers`, `sshd -T`.
- Server unreachable but running → console/serial/SSM; full disk or an exhausted `/` also breaks logins.

### Permission Denied on a File You Think You Can Read

```bash
namei -l /path/to/file                   # permissions of EVERY path component (you need x on each directory)
getfacl file ; lsattr file               # ACLs, immutable bit
findmnt -T file                          # mounted read-only? noexec?
ls -Z file ; sudo ausearch -m avc -ts recent    # SELinux denial (AppArmor: journalctl | grep DENIED)
sudo -u appuser test -r file && echo ok         # test as the real user
```

### Port Already in Use

```bash
ss -ltnp 'sport = :8080'   # or: sudo lsof -i :8080
```

### Process Keeps Dying / Shows "Killed"

```bash
sudo dmesg -T | grep -iE 'killed process|out of memory'    # OOM killer? (exit 137 / OOMKilled)
```

See Swap and the OOM Killer under Kernel, Memory & Performance Troubleshooting.

### DNS Failing Intermittently

```bash
getent hosts name ; dig name ; dig @8.8.8.8 name      # app view vs direct vs external resolver
resolvectl status ; cat /etc/resolv.conf ; grep hosts /etc/nsswitch.conf
```

Cause candidates: wrong resolver, search/`ndots` expansion, `/etc/hosts` override, security group/NACL blocking UDP/TCP 53, resolver rate limits.

### Forgot Root Password / Broken fstab Prevents Boot

- Physical/VM with GRUB: press `e` on the boot entry, append `init=/bin/bash` (Debian) or `rd.break` (RHEL), boot, then `mount -o remount,rw /` (RHEL: `mount -o remount,rw /sysroot; chroot /sysroot`), fix fstab or `passwd root`. On SELinux systems also `touch /.autorelabel`.
- Cloud VM (no GRUB access): stop the instance, **detach the root volume, attach it to a rescue instance**, mount, fix, re-attach. Or use the serial console.

### Too Many Open Files / Zombies Piling Up

`ls /proc/PID/fd | wc -l` vs `grep -i 'open files' /proc/PID/limits`; raise `LimitNOFILE`, fix the leak. Zombies (`ps aux | awk '$8=="Z"'`): fix or restart the **parent**, which must `wait()` for children. (See File Descriptors and the Process STAT Codes under Process Management.)

### "No Space Left on Device" With Free GBs

Run `df -i`. Find the directory with the most entries (loop with `find | wc -l`), delete/rotate the junk (old sessions, tmp files, mail queue). (See the Disk Full Runbook.)

### Script Works Manually but Fails From cron

Minimal `PATH`/env, relative paths, `%` unescaped, no TTY. `* * * * * env > /tmp/cronenv`, use absolute paths, log to a file with `2>&1`. (See cron Pitfalls under Scheduling.)

---

*This document covers Linux Commands and Shell Scripting from beginner to DevOps-level. Practice these concepts hands-on for best results.*
