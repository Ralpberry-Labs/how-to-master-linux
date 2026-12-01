# How to Master Linux: The Complete 2027 Roadmap for Linux and the Command Line

> A free, staged path from opening your first terminal to administering servers, writing reliable shell scripts and debugging performance problems, with time estimates, the best free books, practice games, certifications and projects.

**Last reviewed: December 2026** (Ubuntu 26.04 LTS, Debian 13, Linux kernel 7.3 stable / 6.18 LTS)

If you want to learn Linux in 2027, for software development, DevOps, cloud, cybersecurity or simply to stop being afraid of the terminal, this roadmap shows what to learn, in what order and with which free resources. Linux runs the vast majority of servers, cloud instances, containers, Android phones and supercomputers. Mastering the Linux command line and the system underneath it is one of the highest-leverage skills in tech: every other tool you use (Git, Docker, Kubernetes, databases) assumes it.

---

## Table of contents

- [Who this roadmap is for](#who-this-roadmap-is-for)
- [Linux in late 2026](#linux-in-late-2026)
- [The roadmap at a glance](#the-roadmap-at-a-glance)
- [Stage 0: Get a Linux environment](#stage-0-get-a-linux-environment-1-day)
- [Stage 1: Terminal basics](#stage-1-terminal-basics-2-3-weeks)
- [Stage 2: Text processing and pipelines](#stage-2-text-processing-and-pipelines-2-3-weeks)
- [Stage 3: Users, permissions, processes, packages](#stage-3-users-permissions-processes-packages-2-4-weeks)
- [Stage 4: Shell scripting](#stage-4-shell-scripting-3-4-weeks)
- [Stage 5: System administration](#stage-5-system-administration-4-6-weeks)
- [Stage 6: Networking and security](#stage-6-networking-and-security-3-4-weeks)
- [Stage 7: Performance, troubleshooting and internals](#stage-7-performance-troubleshooting-and-internals-ongoing)
- [Choosing a distribution](#choosing-a-distribution)
- [Linux certifications compared](#linux-certifications-compared)
- [Essential command cheat sheet](#essential-command-cheat-sheet)
- [Best free resources](#best-free-resources)
- [Books (free and paid)](#books-free-and-paid)
- [Modern command-line tools](#modern-command-line-tools)
- [Projects](#projects)
- [Common mistakes](#common-mistakes)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)

---

## Who this roadmap is for

| Goal | Focus on | Time (8-12 h/week) |
|---|---|---|
| Developer who wants terminal fluency | Stages 0-4 | 2-3 months |
| DevOps / cloud / SRE | Stages 0-7 | 6-9 months |
| Cybersecurity | Stages 0-6, plus Bandit and security track | 4-6 months |
| Linux desktop user | Stages 0-3 and the distro section | 1-2 months |
| Sysadmin certification (LFCS, RHCSA) | Stages 0-6 + exam objectives | 4-6 months |

---

## Linux in late 2026

- **Ubuntu 26.04 LTS "Resolute Raccoon"** was released on 23 April 2026 with Linux 7.0, with standard support until April 2031 ([release notes](https://documentation.ubuntu.com/release-notes/26.04/)).
- **Debian 13 "trixie"** is Debian's current stable release ([release page](https://www.debian.org/releases/trixie/)).
- **Kernel:** as of 30 November 2026, kernel.org lists 7.3.x as the latest stable series and 6.18, 6.12, 6.6, 6.1, 5.15 and 5.10 as longterm branches ([kernel.org](https://www.kernel.org/), [release policy](https://www.kernel.org/category/releases.html)). You don't need to track kernel versions to learn Linux; your distribution handles them.
- **Trends worth knowing:** systemd is standard on major distros; nftables is replacing iptables; immutable/atomic desktop variants (for example Fedora Silverblue) are growing; eBPF is changing observability and networking; Rust code is increasingly part of the kernel.

---

## The roadmap at a glance

```
Stage 0  Environment             1 day       VM, WSL2, cloud VM or a spare laptop
Stage 1  Terminal basics         2-3 weeks   navigation, files, help, editors
Stage 2  Text + pipelines        2-3 weeks   grep, sed, awk, find, pipes, redirection
Stage 3  System concepts         2-4 weeks   users, permissions, processes, packages
Stage 4  Shell scripting         3-4 weeks   bash, ShellCheck, robust scripts, cron
Stage 5  Administration          4-6 weeks   systemd, logs, storage, boot, backups
Stage 6  Networking + security   3-4 weeks   ip, ss, DNS, SSH, firewalls, hardening
Stage 7  Performance + internals ongoing     /proc, strace, perf, eBPF, kernel basics
```

---

## Stage 0: Get a Linux environment (1 day)

| Option | Effort | Best for | Notes |
|---|---|---|---|
| WSL2 on Windows | Low | Windows users who code | [Install guide](https://learn.microsoft.com/en-us/windows/wsl/install); a real Linux kernel in a lightweight VM |
| Virtual machine | Low-medium | Safe experimentation | [VirtualBox](https://www.virtualbox.org/) (free), or [Multipass](https://canonical.com/multipass) for quick Ubuntu VMs |
| Cloud VM | Low | Server skills | Small VPS or free tiers from major clouds; learn SSH from day one |
| Browser labs | None | Zero install | [Killercoda](https://killercoda.com/) and [iximiuz Labs](https://labs.iximiuz.com/) give free browser-based Linux playgrounds |
| Dual boot / spare laptop | Medium | Daily driving | Best immersion; back up first |
| macOS terminal | None | Mac users | Unix-like and useful, but BSD tools differ from GNU; still practice on real Linux |

**Best pick:** a VM or WSL2 for daily practice, plus a cheap cloud VM once you reach Stage 5, because administering a real internet-facing server teaches things a VM can't.

---

## Stage 1: Terminal basics (2-3 weeks)

### Learn

- What the shell is (bash, zsh, fish) vs the terminal emulator
- The filesystem hierarchy: `/`, `/home`, `/etc`, `/var`, `/usr`, `/tmp`, `/proc`, `/dev`
- Navigation: `pwd`, `ls -la`, `cd`, absolute vs relative paths, `~`, `.` and `..`
- Files: `touch`, `mkdir -p`, `cp -r`, `mv`, `rm -r` (no undo), `ln -s`
- Viewing: `cat`, `less`, `head`, `tail -f`, `wc`
- Getting help: `man`, `--help`, `tldr` ([tldr pages](https://tldr.sh/)), [explainshell](https://explainshell.com/)
- Globbing: `*`, `?`, `[abc]`, brace expansion `{a,b}`
- History and shortcuts: `Ctrl-R`, `Ctrl-A/E`, `Ctrl-C`, `!!`, tab completion
- One terminal editor: `nano` for now, and learn enough `vim` to edit and quit (`i`, `Esc`, `:wq`, `:q!`)

### Resources

| Resource | Format | Why |
|---|---|---|
| [*The Linux Command Line* by William Shotts](https://linuxcommand.org/tlcl.php) | Free PDF (CC BY-NC-ND 3.0) | **Best pick**: the classic, freely available book; part 1 covers this stage |
| [Linux Journey](https://linuxjourney.com/) | Free interactive lessons (now hosted by LabEx) | Bite-sized topics from basics to networking |
| [The Odin Project: Command line basics](https://www.theodinproject.com/lessons/foundations-command-line-basics) | Free lesson | Developer-focused intro |
| [Ryan's Linux tutorial](https://ryanstutorials.net/linuxtutorial/) | Free tutorial | Clear, short chapters |
| [MIT Missing Semester](https://missing.csail.mit.edu/) | Free lectures | Shell, scripting, editors, data wrangling for programmers |
| [freeCodeCamp: Introduction to Linux](https://www.youtube.com/watch?v=sWbUDq4S6Y8) | Video course | Full beginner course |
| [freeCodeCamp: 50 most popular Linux commands](https://www.youtube.com/watch?v=ZtqBQ68cfJc) | Video | Command-by-command tour |
| [Vim Adventures](https://vim-adventures.com/) / [Open Vim](https://www.openvim.com/) | Game (first levels free) / free tutorial | Painless vim basics; `vimtutor` in your terminal is also free |

### Exercises

1. Organize a messy downloads folder entirely from the terminal.
2. Find out what every top-level directory under `/` is for and write one line each.
3. Play [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) levels 0-10.

---

## Stage 2: Text processing and pipelines (2-3 weeks)

The Unix philosophy: small programs that do one thing, combined with pipes.

### Learn

- Standard streams: stdin, stdout, stderr; `>`, `>>`, `2>`, `2>&1`, `&>`, `<`, `|`, `tee`
- `grep` (and `grep -rniE`), `sort`, `uniq -c`, `cut`, `tr`, `paste`, `column`
- `find` with `-name`, `-type`, `-mtime`, `-size`, `-exec`; `xargs`
- `sed` for substitution (`sed -E 's/old/new/g'`)
- `awk` for columns and simple reports
- Regular expressions (basic vs extended)
- `jq` for JSON ([jqlang.org](https://jqlang.org/))
- Command substitution `$(...)`, process substitution `<(...)`

```bash
# Top 10 IP addresses in a web server access log
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

# Files over 100 MB modified in the last week
find / -xdev -type f -size +100M -mtime -7 2>/dev/null

# Count error lines per hour from a log with ISO timestamps
grep ERROR app.log | cut -c1-13 | uniq -c
```

### Resources

- [learnbyexample](https://learnbyexample.github.io/): free online books on grep, sed, awk and more, with exercises ([GNU grep and ripgrep](https://learnbyexample.github.io/learn_gnugrep_ripgrep/))
- [Command-line text processing](https://github.com/learnbyexample/Command-line-text-processing): companion collection
- [Grymoire Unix tutorials](https://www.grymoire.com/Unix/): long-standing guides to sed, awk, regex and quoting
- [The Art of Command Line](https://github.com/jlevy/the-art-of-command-line): one page of dense, practical tips
- [Effective Shell](https://effective-shell.com/): free online book on productive shell use
- [cmdchallenge](https://cmdchallenge.com/): solve tasks with one-line commands in the browser

### Exercises

1. Solve 20 cmdchallenge problems.
2. Bandit levels 11-20.
3. Download a public CSV and answer five questions using only `cut`, `sort`, `uniq`, `awk`.

---

## Stage 3: Users, permissions, processes, packages (2-4 weeks)

### Learn

**Users and permissions**

- Users, groups, `/etc/passwd`, `/etc/group`, `id`, `whoami`
- `sudo` and why you don't log in as root
- Permissions `rwx` for user/group/other, octal (`chmod 640`), `chown`, `umask`
- Special bits: setuid, setgid, sticky bit (`/tmp`)
- ACLs (`getfacl`, `setfacl`) at a high level

**Processes**

- `ps aux`, `top`/`htop`, `pgrep`, `kill`, signals (`SIGTERM` vs `SIGKILL`)
- Foreground/background jobs: `&`, `jobs`, `fg`, `bg`, `nohup`; terminal multiplexers ([tmux](https://github.com/tmux/tmux/wiki))
- Exit codes, `$?`, `&&`, `||`
- Environment variables, `PATH`, `export`, shell startup files (`.bashrc`, `.profile`)

**Packages**

| Family | Tool | Distros |
|---|---|---|
| Debian | `apt` | Debian, Ubuntu, Mint |
| Red Hat | `dnf` | Fedora, RHEL, Rocky, AlmaLinux |
| Arch | `pacman` | Arch, Manjaro |
| SUSE | `zypper` | openSUSE, SLES |
| Universal | Flatpak, Snap, AppImage | Desktop apps across distros |

### Exercises

1. Create two users and a shared group directory where both can write but others can't read.
2. Start a long-running process, find it, send it `SIGTERM`, then explore what happens with `SIGSTOP`/`SIGCONT`.
3. Bandit levels 21-30.

---

## Stage 4: Shell scripting (3-4 weeks)

### Learn

- Shebangs (`#!/usr/bin/env bash`), making scripts executable
- Variables and **quoting** (`"$var"` almost always)
- Conditionals with `[[ ... ]]`, `case`, loops, functions, `local`
- Arguments: `$1`, `$@`, `$#`, `shift`, `getopts`
- Exit codes and `set -euo pipefail` (and its caveats)
- `trap` for cleanup; temporary files with `mktemp`
- Here-documents
- Arrays and parameter expansion (`${var:-default}`, `${file%.txt}`)
- Scheduling with `cron` and systemd timers
- When to stop and use Python instead (complex data structures, error handling, anything over a couple of hundred lines)

```bash
#!/usr/bin/env bash
# backup.sh: archive a directory with a timestamp, keep the last 7 archives
set -euo pipefail

src=${1:?usage: backup.sh <dir> [dest]}
dest=${2:-$HOME/backups}
mkdir -p "$dest"

stamp=$(date +%Y%m%d-%H%M%S)
archive="$dest/$(basename "$src")-$stamp.tar.gz"

tar -czf "$archive" -C "$(dirname "$src")" "$(basename "$src")"
echo "Created $archive"

# keep newest 7
ls -1t "$dest"/*.tar.gz | tail -n +8 | xargs -r rm --
```

### Resources

| Resource | Why |
|---|---|
| [BashGuide (Greg's Wiki)](https://mywiki.wooledge.org/BashGuide) | **Best pick**: correct, careful bash teaching |
| [Bash Pitfalls](https://mywiki.wooledge.org/BashPitfalls) | The common mistakes, explained |
| [ShellCheck](https://www.shellcheck.net/) | Lints your scripts; run it on everything |
| [GNU Bash manual](https://www.gnu.org/software/bash/manual/) | The reference |
| [Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/) | Huge and old; useful for examples, but cross-check style with ShellCheck |
| *The Linux Command Line*, part 4 | Scripting chapters in the free book |

### Exercises

1. Write `backup.sh` above yourself from memory, then make it pass ShellCheck with zero warnings.
2. A script that checks disk usage and prints a warning when any filesystem exceeds 80%.
3. A log-rotation script with a `--dry-run` flag parsed by `getopts`.
4. Schedule one of them with a systemd timer.

---

## Stage 5: System administration (4-6 weeks)

### Learn

| Topic | Key commands/files |
|---|---|
| Boot process | Firmware/UEFI, bootloader (GRUB), kernel, initramfs, systemd |
| Services | `systemctl status/start/enable`, unit files, timers ([systemd.io](https://systemd.io/)) |
| Logs | `journalctl -u nginx -f`, `/var/log`, log rotation |
| Storage | `lsblk`, `df -h`, `du -sh`, partitions, `mkfs`, `mount`, `/etc/fstab`, LVM, ext4/XFS/Btrfs |
| Scheduling | cron, systemd timers |
| Users at scale | `useradd`, `/etc/sudoers` via `visudo`, SSH keys |
| Backups | `rsync -a`, snapshots, offsite copies, restore tests |
| Time | `timedatectl`, NTP/chrony |
| Updates | Unattended security upgrades, reboots for kernel updates |
| Containers intro | Namespaces and cgroups underneath Docker (see [How to Master Docker](https://github.com/Ralpberry-Labs/how-to-master-docker)) |

### Resources

- [Linux Upskill Challenge](https://linuxupskillchallenge.org/): free month-long course where you run your own internet-facing server; **best pick for this stage**
- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [The Debian Administrator's Handbook](https://debian-handbook.info/) (free, open license; also on [debian.org](https://www.debian.org/doc/manuals/debian-handbook/))
- [Fedora documentation](https://docs.fedoraproject.org/en-US/docs/)
- [ArchWiki](https://wiki.archlinux.org/): excellent even if you don't use Arch
- [DigitalOcean community tutorials](https://www.digitalocean.com/community/tutorials) and their [Getting Started with Linux series](https://www.digitalocean.com/community/tutorial_series/getting-started-with-linux)
- [Linux Foundation: Introduction to Linux (LFS101)](https://training.linuxfoundation.org/training/introduction-to-linux/) (free course; also on [edX](https://www.edx.org/learn/linux/the-linux-foundation-introduction-to-linux))
- [Learn Linux TV (YouTube)](https://www.youtube.com/@LearnLinuxTV): sysadmin-focused tutorials

### Exercises

1. Write your own systemd service for a small web app; make it restart on failure and run as a non-root user.
2. Add a disk to a VM, partition it, format it, mount it permanently via `/etc/fstab` using a UUID.
3. Break the VM's boot on purpose (snapshot first), then recover it.

---

## Stage 6: Networking and security (3-4 weeks)

### Networking

- IP addressing, subnets/CIDR, routing, DNS, ports, TCP vs UDP
- `ip addr`, `ip route`, `ss -tulpn` (replaces `netstat`), `ping`, `traceroute`/`mtr`, `dig`, `curl -v`, `nc`
- `/etc/hosts`, `/etc/resolv.conf`, systemd-resolved, NetworkManager/netplan
- Firewalls: nftables ([wiki](https://wiki.nftables.org/)), ufw and firewalld front-ends
- Reverse proxies: Nginx or Caddy, TLS certificates via Let's Encrypt
- `tcpdump` basics

### SSH

- Key-based auth (`ssh-keygen -t ed25519`), `~/.ssh/config`, agent forwarding risks, `scp`/`rsync`
- Port forwarding (`-L`, `-R`), jump hosts (`-J`)
- Hardening: disable password and root login, use fail2ban or equivalent ([OpenSSH manuals](https://www.openssh.com/manual.html))

### Security hardening checklist

- [ ] Automatic security updates
- [ ] SSH keys only; root login disabled
- [ ] Firewall default-deny inbound, allow only needed ports
- [ ] Services run as dedicated unprivileged users
- [ ] Least-privilege `sudo` rules
- [ ] Logs shipped somewhere you'll look at them
- [ ] Backups tested; at least one copy offsite
- [ ] Mandatory access control understood (SELinux on Fedora/RHEL, AppArmor on Ubuntu/Debian) rather than disabled

### Resources

- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) (finish it), then other OverTheWire wargames
- [NetworkChuck (YouTube)](https://www.youtube.com/@NetworkChuck): beginner-friendly networking and Linux videos
- [*Linux Basics for Hackers*, 2nd edition](https://nostarch.com/linux-basics-hackers-2nd-edition) (paid): security-oriented introduction

---

## Stage 7: Performance, troubleshooting and internals (ongoing)

### A troubleshooting method

1. **What changed?** Deploys, updates, config, traffic.
2. **USE method** for each resource (CPU, memory, disk, network): Utilization, Saturation, Errors.
3. Check logs (`journalctl -p err -b`), then dig with tools.

| Question | Tools |
|---|---|
| What's using CPU? | `top`, `htop`, `pidstat`, `perf top` |
| Memory? | `free -h`, `vmstat 1`, `/proc/meminfo`, OOM killer messages in `dmesg` |
| Disk? | `iostat -xz 1`, `iotop`, `df -i` (inodes!) |
| Network? | `ss -s`, `sar -n DEV 1`, `nstat` |
| What is this process doing? | `strace -p PID`, `ltrace`, `lsof -p PID`, `/proc/PID/` |
| Deep observability | eBPF tools: [bpftrace](https://github.com/bpftrace/bpftrace), BCC ([ebpf.io](https://ebpf.io/)) |

### Resources

| Resource | Cost | Why |
|---|---|---|
| [Linux performance (Brendan Gregg)](https://www.brendangregg.com/linuxperf.html) | Free | Tool maps, methods and talks; the standard reference page |
| [*Systems Performance*, 2nd ed.](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) | Paid | Definitive book on performance analysis |
| [*How Linux Works*, 3rd ed.](https://nostarch.com/howlinuxworks3) by Brian Ward | Paid | How the system fits together, from boot to networking |
| [*The Linux Programming Interface*](https://man7.org/tlpi/) by Michael Kerrisk | Paid | The system-call bible for programmers |
| [Linux man pages (man7.org)](https://man7.org/linux/man-pages/) | Free | Online, well-maintained man pages |
| [Kernel documentation](https://www.kernel.org/doc/html/latest/) | Free | Official kernel docs |
| [Kernel Newbies](https://kernelnewbies.org/) | Free | Starting point for kernel development, plus readable per-release change summaries |
| [Linux Kernel Labs](https://linux-kernel-labs.github.io/) | Free | Hands-on kernel programming labs |
| [Linux From Scratch](https://www.linuxfromscratch.org/) | Free book | Build a Linux system from source; you'll understand every piece |
| [Google SRE book](https://sre.google/sre-book/table-of-contents/) | Free online | Operations culture: monitoring, incidents, on-call |
| [LWN.net](https://lwn.net/) | Free articles (some subscriber-early) | The best reporting on kernel and Linux development |

---

## Choosing a distribution

| Distro | Best for | Package manager | Release style |
|---|---|---|---|
| **Ubuntu (LTS)** | Beginners, servers, cloud, most tutorials | apt | LTS every 2 years, 5 years standard support |
| Debian | Stable servers, minimalism | apt | Stable releases roughly every 2 years |
| Fedora | Up-to-date workstation, upstream of RHEL ecosystem | dnf | Every ~6 months |
| RHEL / Rocky / AlmaLinux | Enterprise servers, RHCSA prep | dnf | Long lifecycles |
| Linux Mint | Windows switchers | apt | Based on Ubuntu LTS |
| Arch | Learning by building your own setup | pacman | Rolling |
| openSUSE (Leap/Tumbleweed) | Stable or rolling, strong admin tooling | zypper | Fixed or rolling |
| Alpine | Containers, tiny images | apk | Small, musl-based |

**Best pick:** Ubuntu 26.04 LTS or Debian 13 for learning and servers; Fedora if you want newer software on the desktop; Rocky/Alma if you're studying for RHCSA. Browse more at [DistroWatch](https://distrowatch.com/).

---

## Linux certifications compared

All exams are paid. None are required to get a job, but they give structure and can help with HR filters.

| Certification | Body | Format | Level | Best for |
|---|---|---|---|---|
| [Linux Essentials](https://www.lpi.org/our-certifications/linux-essentials-overview/) | LPI | Multiple choice | Entry | Proving basics |
| [LPIC-1](https://www.lpi.org/our-certifications/lpic-1-overview/) | LPI | Multiple choice, 2 exams | Junior admin | Vendor-neutral sysadmin |
| [LFCS](https://training.linuxfoundation.org/certification/linux-foundation-certified-sysadmin-lfcs/) | Linux Foundation | Performance-based (hands-on) | Junior-mid admin | Practical, distro-flexible |
| [RHCSA (EX200)](https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam) | Red Hat | Performance-based | Mid admin | Enterprise/RHEL jobs; well respected |

**Best pick:** RHCSA if you target enterprise roles; LFCS for a hands-on vendor-neutral option.

---

## Essential command cheat sheet

```bash
# Navigation and files
pwd; ls -lah; cd -; tree -L 2
cp -a src/ dst/; mv old new; rm -ri dir/
find . -name '*.log' -mtime +7 -delete

# Viewing and searching
less file; tail -f /var/log/syslog
grep -rn "pattern" .; rg "pattern"

# Permissions and ownership
chmod 640 file; chmod -R u+rwX,go-rwx dir; chown user:group file

# Processes
ps aux --sort=-%mem | head; pgrep -a nginx; kill -TERM <pid>
htop

# Disk and memory
df -h; du -sh * | sort -h; free -h; lsblk

# Services and logs
systemctl status nginx; sudo systemctl restart nginx
journalctl -u nginx --since "1 hour ago"

# Networking
ip -br addr; ip route; ss -tulpn; dig example.com; curl -I https://example.com

# Archives
tar -czf out.tar.gz dir/; tar -xzf out.tar.gz

# Remote
ssh -i ~/.ssh/id_ed25519 user@host; rsync -avz dir/ user@host:/path/
```

---

## Best free resources

### Learn and practice

| Resource | Type | Level |
|---|---|---|
| [*The Linux Command Line*](https://linuxcommand.org/tlcl.php) | Free book | Beginner-intermediate |
| [Linux Journey](https://linuxjourney.com/) | Interactive lessons | Beginner |
| [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) | Game | Beginner-intermediate |
| [cmdchallenge](https://cmdchallenge.com/) | Puzzles | Beginner-intermediate |
| [Linux Upskill Challenge](https://linuxupskillchallenge.org/) | Month-long course | Intermediate |
| [MIT Missing Semester](https://missing.csail.mit.edu/) | Lectures | Beginner-intermediate |
| [Effective Shell](https://effective-shell.com/) | Free book | Intermediate |
| [learnbyexample books](https://learnbyexample.github.io/) | Free books | Intermediate |
| [Linux Foundation LFS101](https://training.linuxfoundation.org/training/introduction-to-linux/) | Course | Beginner |
| [Killercoda](https://killercoda.com/) / [iximiuz Labs](https://labs.iximiuz.com/) | Browser labs | All |
| [roadmap.sh Linux](https://roadmap.sh/linux) | Visual roadmap | All |

### Reference

- [ArchWiki](https://wiki.archlinux.org/)
- [man7.org man pages](https://man7.org/linux/man-pages/)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [The Linux Documentation Project](https://tldp.org/) (many guides are old; good for concepts)
- [tldr pages](https://tldr.sh/), [explainshell](https://explainshell.com/)

### Community Q&A

- [Unix & Linux Stack Exchange](https://unix.stackexchange.com/)
- [Ask Ubuntu](https://askubuntu.com/)

### YouTube

- [Learn Linux TV](https://www.youtube.com/@LearnLinuxTV): sysadmin tutorials and full courses
- [NetworkChuck](https://www.youtube.com/@NetworkChuck): energetic beginner content
- [DistroTube](https://www.youtube.com/@DistroTube): desktop Linux, window managers, command-line tools
- [Brodie Robertson](https://www.youtube.com/@BrodieRobertson): Linux news and tools
- [freeCodeCamp: Linux crash course](https://www.youtube.com/watch?v=ROjZy1WbCIA)

---

## Books (free and paid)

| Book | Cost | Level |
|---|---|---|
| [*The Linux Command Line*](https://linuxcommand.org/tlcl.php) (free internet edition; [3rd print edition from No Starch](https://nostarch.com/tlcl2), paid) | Free / paid print | Beginner |
| [*The Debian Administrator's Handbook*](https://debian-handbook.info/) | Free | Intermediate |
| [*Effective Shell*](https://effective-shell.com/) | Free online | Intermediate |
| [*Linux From Scratch*](https://www.linuxfromscratch.org/) | Free | Advanced |
| [*How Linux Works*, 3rd ed.](https://nostarch.com/howlinuxworks3) | Paid | Intermediate |
| [*Linux Basics for Hackers*, 2nd ed.](https://nostarch.com/linux-basics-hackers-2nd-edition) | Paid | Beginner (security) |
| [*Systems Performance*, 2nd ed.](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) | Paid | Advanced |
| [*The Linux Programming Interface*](https://man7.org/tlpi/) | Paid | Advanced |

---

## Modern command-line tools

| Classic | Modern alternative | Why |
|---|---|---|
| `grep -r` | [ripgrep](https://github.com/BurntSushi/ripgrep) (`rg`) | Much faster, respects `.gitignore` |
| `find` | [fd](https://github.com/sharkdp/fd) | Simpler syntax |
| history search | [fzf](https://github.com/junegunn/fzf) | Fuzzy-find anything |
| JSON with sed/awk | [jq](https://jqlang.org/) | Proper JSON processing |
| `top` | `htop`, `btop` | Friendlier views |
| `man` | [tldr](https://tldr.sh/) | Example-first summaries |
| `screen` | [tmux](https://github.com/tmux/tmux/wiki) | Persistent, splittable sessions |
| bash | zsh + [Oh My Zsh](https://ohmyz.sh/), or [fish](https://fishshell.com/) | Nicer interactive experience (still script in bash/sh for portability) |

Learn the classics first: they're on every server; the modern tools often aren't.

---

## Projects

### Beginner

1. **Dotfiles repo:** your `.bashrc`, aliases and editor config in Git, with an install script.
2. **Log detective:** analyze a public web server log; produce a top-10 report with a single pipeline.
3. **Finish Bandit** and write up each level's lesson (without publishing passwords).

### Intermediate

4. **Personal server:** VPS with SSH hardening, firewall, Nginx/Caddy, HTTPS, automatic updates, and a static site.
5. **Backup system:** scripted `rsync` or snapshot backups with retention and a monthly restore test.
6. **Monitoring script:** a systemd timer that checks disk, memory and service health and sends you an alert.
7. **Home lab:** Raspberry Pi or old laptop running file sharing, DNS ad-blocking and a reverse proxy.

### Advanced

8. **Infrastructure as code:** provision and configure the personal server with Ansible so you can rebuild it from scratch.
9. **Performance investigation:** load-test a service, find the bottleneck with the USE method and `perf`/bpftrace, write a report.
10. **Linux From Scratch:** complete the book.
11. **Kernel module:** a "hello world" module, then a simple character device (in a VM).

---

## Common mistakes

1. Running everything as root, or `chmod 777` to "fix" permissions.
2. `rm -rf $DIR/` with an unset variable. Use `set -u` and `${DIR:?}`.
3. Unquoted variables in scripts (`$file` instead of `"$file"`).
4. Copy-pasting commands from the internet without understanding them (check with explainshell).
5. Parsing `ls` output in scripts.
6. Disabling SELinux/AppArmor instead of learning to read their denials.
7. No backups, or backups never restored.
8. Learning only on a desktop and never managing a remote server over SSH.
9. Memorizing commands instead of understanding concepts (processes, permissions, file descriptors).
10. Distro-hopping instead of learning.

---

## FAQ

**How long does it take to learn Linux?**
Basic terminal comfort: 2-3 weeks of daily practice. Junior sysadmin level: 4-6 months. Real expertise grows over years of operating systems.

**Which Linux distro is best for beginners?**
Ubuntu LTS or Linux Mint on the desktop; Ubuntu LTS or Debian for servers. The skills transfer across distros.

**Can I learn Linux on Windows or a Mac?**
Yes: WSL2 on Windows gives you a real Linux environment; on a Mac use a VM or a cloud server. macOS's terminal is Unix-like but differs in many details.

**Do I need Linux for programming?**
Not strictly, but most servers and containers run Linux, so Linux skills make deployment, debugging and DevOps far easier.

**Bash or zsh?**
Use whichever you like interactively (zsh is macOS's default). Write scripts in bash (or POSIX sh) for portability.

**Is Linux hard to learn?**
The basics aren't. What takes time is building a mental model of processes, files, permissions and networking. Learning by solving real problems is the fastest path.

**Which Linux certification is most valuable?**
RHCSA is the most widely recognized hands-on admin certification; LFCS is a good vendor-neutral alternative. Projects and a home lab often matter as much.

**Should I learn Linux before Docker and Kubernetes?**
Yes. Containers are Linux processes with namespaces and cgroups; Linux knowledge makes container problems much easier to debug.

---

## Where to go next

- **Containers:** [How to Master Docker](https://github.com/Ralpberry-Labs/how-to-master-docker)
- **Version control:** [How to Master Git](https://github.com/Ralpberry-Labs/how-to-master-git)
- **Databases on Linux:** [How to Master SQL](https://github.com/Ralpberry-Labs/how-to-master-sql)
- **DevOps path:** [roadmap.sh DevOps](https://roadmap.sh/devops), then configuration management, CI/CD, Kubernetes and cloud
- **Security path:** more wargames, then capture-the-flag events and a security certification

---

## Contributing

Suggestions and corrections are welcome as issues or pull requests. Please link only to official, author-hosted or openly licensed resources, mark paid ones as paid, and write explanations in your own words.

If this helped you, a star helps others find it.

## License

Content licensed under [CC BY 4.0](LICENSE).

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
