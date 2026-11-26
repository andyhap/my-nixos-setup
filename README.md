*Read this in other languages: [English](README.md) | [Bahasa Indonesia](README-id.md)*

# Andy Hikmal's NixOS Dotfiles

A complete NixOS system configuration managed with **Nix Flakes** and **Home Manager**. It targets a hybrid Intel/NVIDIA laptop running **Hyprland** (configured in Lua), with **Caelestia** providing wallpaper-driven dynamic theming.

## Table of Contents

- [Read Before Using](#read-before-using)
- [Features](#features)
- [Repository Structure](#repository-structure)
- [Flake Inputs](#flake-inputs)
- [Installation](#installation)
- [Customization](#customization)
- [Dynamic Theming](#dynamic-theming)
- [Hyprland Keybindings](#hyprland-keybindings)
- [Bash Aliases](#bash-aliases)
- [Additional Notes](#additional-notes)

---

## Read Before Using

This is **not** a generic template. It is tuned to one specific machine. Before copying or adapting it, be aware of the following:

- **Hardware-specific values.** Several settings only fit my laptop and may cause a black screen or a failed boot elsewhere:
  - NVIDIA Prime bus IDs in `configuration.nix` (`intelBusId = "PCI:0:2:0"`, `nvidiaBusId = "PCI:1:0:0"`).
  - Kernel parameters such as `i915.force_probe=46a3`.
  - `AQ_DRM_DEVICES` in `home.nix` (which DRM card Hyprland uses as the primary GPU).
  - Monitor layout in `config/hypr/modules/monitors.lua` (`HDMI-A-1` and `eDP-1` at 165 Hz).
- **Secure Boot via Lanzaboote.** `systemd-boot` is disabled and replaced by Lanzaboote. Without Secure Boot keys created in `/var/lib/sbctl`, the system will not boot correctly. See [Installation step 4](#4-set-up-secure-boot-or-disable-lanzaboote).
- **Hardcoded username.** Users, paths, groups and aliases all assume the username `andyh`.
- **Hardcoded repository path.** The aliases assume the repo lives at `~/nixos-config`.
- **NixOS unstable.** The flake tracks `nixos-unstable`, so package behavior can change at any time.
- **Back up your data** before running `nixos-rebuild`.

---

## Features

| Component | Details |
|---|---|
| Window manager | Hyprland (Wayland) with a modular Lua config, session managed by UWSM |
| Display manager | SDDM with `sddm-astronaut-theme` (`pixel_sakura_static` variant) |
| Boot | Lanzaboote (Secure Boot), Plymouth `nixos-bgrt` theme, silent boot, latest kernel |
| Graphics | NVIDIA Prime **Sync** mode with Intel iGPU, VA-API drivers for both GPUs |
| Dynamic theming | Caelestia Shell and CLI; Kitty colors and Hyprland border colors follow the wallpaper |
| Terminal | Kitty, launched through `kitty-wrapper.sh` to apply the current color scheme |
| Shell | Bash with aliases for NixOS management |
| Prompt | Starship, theme selectable between `catppuccin` and `bracketed` |
| Icons / cursor | Tela-circle-dark, Bibata cursors |
| File manager | Thunar with archive and volume plugins, GVFS, udisks2 |
| Audio | PipeWire, NoiseTorch microphone noise suppression (auto-loaded) |
| Virtualization & networking | libvirtd (QEMU/KVM), GNS3 2.2.59 (via overlay) with Dynamips and ubridge |
| Development | VS Code, Node.js 22, Python 3 with dev tools, Postman, Claude Code, Codex CLI |
| Memory | zram (zstd, 50%) plus an 8 GB swap file |

---

## Repository Structure

```
.
├── flake.nix                       # Flake entry point: inputs and the `nixos` system output
├── flake.lock                      # Pinned input versions
├── configuration.nix               # System config: boot, drivers, services, users, overlays
├── home.nix                        # Home Manager config: packages, Kitty, Bash, Starship, user services
├── hosts/
│   └── hardware-configuration.nix  # Hardware scan of my machine (do not reuse)
├── modules/
│   └── starship-theme.nix          # Defines the `mySettings.starshipTheme` option
└── config/
    ├── hypr/
    │   ├── hyprland.lua            # Hyprland entry point, loads the modules below
    │   ├── hyprland.conf           # Old hyprlang config, still linked into ~/.config/hypr
    │   ├── modules/
    │   │   ├── appearance.lua      # Gaps, borders, blur, shadows, animations
    │   │   ├── autostart.lua       # Polkit agent, mic volume, initial border colors
    │   │   ├── environment.lua     # Environment variables
    │   │   ├── input.lua           # Keyboard, mouse, touchpad, gestures
    │   │   ├── keybinds.lua        # Keybindings
    │   │   ├── monitors.lua        # Monitor layout
    │   │   └── programs.lua        # Default terminal and file manager
    │   └── scripts/
    │       ├── kitty-wrapper.sh    # Writes the Caelestia color scheme for Kitty, then starts Kitty
    │       └── update-hypr-colors.sh  # Applies wallpaper colors to Hyprland window borders
    └── starship-theme/
        ├── starship-bracketed.toml
        └── starship-catppuccin.toml
```

---

## Flake Inputs

| Input | Purpose |
|---|---|
| [nixpkgs](https://github.com/NixOS/nixpkgs) (`nixos-unstable`) | Package set |
| [home-manager](https://github.com/nix-community/home-manager) | User environment management |
| [lanzaboote](https://github.com/nix-community/lanzaboote) | Secure Boot support |
| [helium-browser-nix-flake](https://github.com/schembriaiden/helium-browser-nix-flake) | Helium browser |
| [caelestia-shell](https://github.com/caelestia-dots/shell) | Desktop shell and wallpaper-based theming |
| [caelestia-cli](https://github.com/caelestia-dots/cli) | Command-line tool for Caelestia |
| [claude-code-nix](https://github.com/sadjow/claude-code-nix) | Claude Code package (overlay + Cachix) |
| [codex-cli-nix](https://github.com/sadjow/codex-cli-nix) | Codex CLI package (overlay + Cachix) |

The Cachix substituters for Claude Code and Codex CLI are configured in `nix.settings` inside `configuration.nix`.

---

## Installation

These steps assume a fresh NixOS installation with internet access.

### 1. Enable flakes

Add the following to `/etc/nixos/configuration.nix`, then run `sudo nixos-rebuild switch` once:

```nix
nix.settings.experimental-features = [ "nix-command" "flakes" ];
```

### 2. Clone the repository

The aliases expect the repo at `~/nixos-config`:

```bash
git clone https://github.com/YOUR_USERNAME/nixos-config.git ~/nixos-config
cd ~/nixos-config
```

### 3. Use your own hardware configuration

This step is mandatory. Replace my hardware scan with yours:

```bash
cp /etc/nixos/hardware-configuration.nix ~/nixos-config/hosts/hardware-configuration.nix
```

Then find your GPU bus IDs:

```bash
lspci | grep -E "VGA|3D"
```

Convert the output to the format NixOS expects and update `intelBusId` and `nvidiaBusId` in `configuration.nix`:

```
00:02.0 VGA compatible controller: Intel ...   ->  PCI:0:2:0
01:00.0 3D controller: NVIDIA ...              ->  PCI:1:0:0
```

Also review the other hardware-specific values listed in [Read Before Using](#read-before-using).

### 4. Set up Secure Boot, or disable Lanzaboote

**Option A: use Secure Boot.** Create the keys before the first rebuild:

```bash
sudo sbctl create-keys
```

After rebuilding, enable Setup Mode in your UEFI firmware and enroll the keys with `sudo sbctl enroll-keys --microsoft`. Follow the [Lanzaboote guide](https://github.com/nix-community/lanzaboote) for the full procedure.

**Option B: no Secure Boot.** In `configuration.nix`, set `boot.loader.systemd-boot.enable = true;` and remove the `boot.lanzaboote` block.

### 5. Replace the username

Replace every occurrence of `andyh` with your username:

| File | Location |
|---|---|
| `flake.nix` | `home-manager.users.andyh` |
| `configuration.nix` | `users.users.andyh`, `services.displayManager.autoLogin.user`, `nix.settings.trusted-users`, `__GL_SHADER_DISK_CACHE_PATH` |
| `home.nix` | `home.username`, `home.homeDirectory` |

### 6. Build and activate

```bash
cd ~/nixos-config
sudo nixos-rebuild switch --flake .#nixos
```

---

## Customization

### Starship theme

Set the theme in `home.nix`. Valid values are `catppuccin` and `bracketed`:

```nix
mySettings.starshipTheme = "bracketed";
```

The matching file is read from `config/starship-theme/starship-<theme>.toml`.

### Hyprland

`hyprland.lua` only loads the modules in `config/hypr/modules/`, so each area of the config lives in its own file. Home Manager links `hyprland.lua`, `hyprland.conf`, the `modules/` directory and `kitty-wrapper.sh` into `~/.config/hypr/` through `xdg.configFile`.

---

## Dynamic Theming

Caelestia generates a color scheme from the active wallpaper. Two parts of the desktop pick it up.

**Kitty**

1. Opening a terminal (`SUPER + Q`) runs `kitty-wrapper.sh` instead of `kitty` directly.
2. The script reads `caelestia scheme get`, strips the ANSI color codes, and writes the colors to `~/.cache/caelestia/colors-kitty.conf`.
3. Kitty starts and loads that file through the `include` line in its config (`home.nix`).

**Hyprland window borders**

1. `update-hypr-colors.sh` reads the `primary` and `surfaceVariant` colors from `caelestia wallpaper -p`.
2. If they changed, it updates the active and inactive border colors through `hyprctl eval` and reloads the Kitty config.
3. The `hypr-dynamic-border` systemd user service runs the script every 2 seconds, and `autostart.lua` runs it once with `--force` when Hyprland starts.

---

## Hyprland Keybindings

`SUPER` is the main modifier. Defined in `config/hypr/modules/keybinds.lua`.

| Keys | Action |
|---|---|
| `SUPER + Q` | Open terminal (Kitty via wrapper) |
| `SUPER + E` | Open file manager (Thunar) |
| `SUPER + D` | Toggle Caelestia launcher |
| `SUPER + B` | Open VS Code |
| `SUPER + H` | Open Helium browser |
| `SUPER + L` | Lock screen (Caelestia) |
| `SUPER + C` | Close active window |
| `SUPER + V` | Toggle floating |
| `SUPER + P` | Toggle pseudo-tiling |
| `SUPER + M` | Exit Hyprland |
| `SUPER + Arrow keys` | Move focus |
| `SUPER + 1..0` | Switch to workspace 1-10 |
| `SUPER + SHIFT + 1..0` | Move window to workspace 1-10 |
| `SUPER + S` / `SUPER + SHIFT + S` | Toggle special workspace / move window to it |
| `SUPER + Scroll` | Cycle through workspaces |
| `SUPER + Left / Right mouse drag` | Move / resize window |
| `Print` | Full screenshot, saved to `~/Pictures/Screenshots/Full` and copied |
| `SHIFT + Print` | Region screenshot, saved to `~/Pictures/Screenshots/Region` and copied |
| `CTRL + Print` | Region screenshot opened in Swappy for editing |
| Media keys | Volume, mute, mic mute, brightness, playback |

A three-finger horizontal swipe on the touchpad also switches workspaces.

---

## Bash Aliases

Defined in `home.nix`. All paths assume the repo is at `~/nixos-config`.

**Rebuild**

| Alias | Command |
|---|---|
| `rebuild` | `sudo nixos-rebuild switch --flake ~/nixos-config` |
| `rebuild-fast` | `sudo nixos-rebuild switch --fast --flake ~/nixos-config` |
| `rebuild-build` | `sudo nixos-rebuild build --flake ~/nixos-config` |
| `rollback` | `sudo nixos-rebuild switch --rollback` |
| `nix-check` | `sudo nixos-rebuild dry-build --flake ~/nixos-config` |

**Flake updates**

| Alias | Command |
|---|---|
| `update` | Update all flake inputs, then `rebuild` |
| `update-hm` | Update only the `home-manager` input |
| `update-nixpkgs` | Update only the `nixpkgs` input |

**Generations and garbage collection**

| Alias | Command |
|---|---|
| `gens` | List system generations |
| `gc` | `sudo nix-collect-garbage -d` |
| `nix-clean` | Garbage-collect, then optimize the store |
| `gc-week` | Delete generations older than 7 days |
| `gc3` | Delete generations older than 3 days |

**Editing**

| Alias | Opens |
|---|---|
| `edit-nix` | `configuration.nix` |
| `edit-home` | `home.nix` |
| `edit-flake` | `flake.nix` |
| `edit-hypr` | `config/hypr/hyprland.lua` |
| `edit-kitty-wrapper` | `config/hypr/scripts/kitty-wrapper.sh` |

**Git and utilities**

| Alias | Command |
|---|---|
| `gs` / `ga` / `gcm` / `gp` | `git status` / `git add .` / `git commit -m` / `git push` |
| `croot` | `cd ~/nixos-config` |
| `dirty` | Short git status of the repo |
| `store-size` | Size of the current system closure |
| `nixfast` | `nix shell nixpkgs#<package>` for a temporary shell |

---

## Additional Notes

- **State versions.** `system.stateVersion` and `home.stateVersion` are `"25.11"`. They record the NixOS release of the first install. Do not bump them unless you know what they control.
- **Backup cleanup.** `home.activation.removeBackups` deletes `*.backup` files (created by Home Manager on file conflicts) from the home directory after each activation.
- **NoiseTorch.** The `noisetorch-mic` user service loads NoiseTorch on the default microphone when the graphical session starts, after a 5-second delay so PipeWire is ready.
- **Screen recording.** `gpu-screen-recorder` and `gsr-kms-server` get `cap_sys_admin` through security wrappers.
- **GNS3.** `ubridge` is installed as a wrapper with network capabilities and is limited to the `ubridge` group.
- **Hardware config.** `hosts/hardware-configuration.nix` belongs to my machine and is included only as a structural reference.
