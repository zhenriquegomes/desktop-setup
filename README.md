# desktop-setup

Ansible playbook to automate my Linux desktop setup. Supports Debian-based (Ubuntu, Zorin OS) and RedHat-based (Fedora) distributions.

## Supported Distributions

| Family | Distributions |
|--------|--------------|
| Debian | Ubuntu 24.04+, Zorin OS 17.2+ |
| RedHat | Fedora 42+ |

## What It Installs

| Role | Software |
|------|----------|
| common | Build tools, Topgrade |
| programming | Zsh, Oh My Zsh, LazyGit, LunarVim, Podman |
| gpu | NVIDIA drivers, LACT |
| gaming | Steam, Discord, Heroic, Hydra, lsfg-vk, ProtonPlus, Roblox |
| gnome_extensions | ArcMenu, Dash to Panel, AppIndicator, and more |
| profile | Wallpaper, avatar |
| internet | Brave, FreeTube, Kotatogram, WebApps |
| education | Anki |
| utilities | Bitwarden, Bottles, Cloudflare Warp, Flatseal, SCRCPY, GNOME Tweaks, and more |
| video | OBS, Stremio, VLC |
| work | Microsoft Teams, Thunderbird, OnlyOffice, Remmina |

## Usage

```bash
# Full setup
ansible-playbook -i linux/hosts.ini linux/setup.yml --ask-pass --ask-become-pass

# Run specific roles using tags
ansible-playbook -i linux/hosts.ini linux/setup.yml --ask-pass --ask-become-pass --tags gaming
ansible-playbook -i linux/hosts.ini linux/setup.yml --ask-pass --ask-become-pass --tags "programming,utilities"
```

### Available Tags

`repos`, `common`, `programming`, `gpu`, `gaming`, `gnome`, `extensions`, `profile`, `internet`, `education`, `utilities`, `video`, `work`

## Project Structure

```
linux/
├── setup.yml              # Main playbook
├── hosts.ini              # Inventory (localhost)
├── group_vars/
│   ├── all.yml            # Shared variables
│   ├── Debian.yml         # Ubuntu/Zorin package names
│   └── RedHat.yml         # Fedora package names
└── roles/
    ├── repos/             # Repository setup (RPM Fusion / Multiverse)
    ├── common/            # Build tools, Topgrade
    ├── programming/       # Dev environment
    ├── gpu/               # NVIDIA drivers
    ├── gaming/            # Games and launchers
    ├── gnome_extensions/  # GNOME Shell extensions
    ├── profile/           # Wallpaper and avatar
    ├── internet/          # Browsers and messaging
    ├── education/         # Learning tools
    ├── utilities/         # System utilities
    ├── video/             # Media players
    └── work/              # Productivity apps
```

## License

MIT
