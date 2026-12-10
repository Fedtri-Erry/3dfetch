# 3dfetch

A fastfetch-style system info tool where your distro logo is a real 3D object spinning in the terminal.

- 30 distros + Tux fallback, auto-detected
- HD mode (default) or classic ASCII donut style (`--ascii`)
- Pure Python 3, no dependencies

## Install

### Debian / Ubuntu / Mint / Pop!_OS (.deb)

```bash
wget https://github.com/Fedtri-Erry/3dfetch/releases/download/v3.0/3dfetch_3.0_all.deb
sudo apt install ./3dfetch_3.0_all.deb
```

### Any Linux distro

```bash
sudo curl -L https://raw.githubusercontent.com/Fedtri-Erry/3dfetch/main/3dfetch -o /usr/local/bin/3dfetch
sudo chmod +x /usr/local/bin/3dfetch
```

## Usage

```bash
3dfetch              # spin your distro's logo (Ctrl+C to quit)
3dfetch --demo       # show every logo
3dfetch --logo arch  # pick a logo
3dfetch --list       # list supported distros
3dfetch --ascii      # classic ASCII style
3dfetch --once       # one still frame (good for ~/.bashrc)
```

## Supported distros

Debian, Ubuntu, Kubuntu, Arch, Fedora, Linux Mint, Manjaro, openSUSE, Gentoo, Slackware, CentOS, RHEL, Rocky, AlmaLinux, Kali, Pop!_OS, elementary OS, Void, NixOS, Alpine, EndeavourOS, Zorin OS, MX Linux, Garuda, Solus, Deepin, Artix, Raspberry Pi OS, Bedrock, Puppy Linux.

## Uninstall

```bash
sudo apt remove 3dfetch        # if installed with the .deb
sudo rm /usr/local/bin/3dfetch # if installed with curl
```

Distro logos are trademarks of their respective owners. Logo shapes are based on [simple-icons](https://simpleicons.org) and [font-logos](https://github.com/lukas-w/font-logos).
