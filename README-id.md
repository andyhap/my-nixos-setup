*Baca dalam bahasa lain: [English](README.md) | [Bahasa Indonesia](README-id.md)*

# Andy Hikmal's NixOS Dotfiles

Konfigurasi sistem NixOS lengkap yang dikelola dengan **Nix Flakes** dan **Home Manager**. Ditujukan untuk laptop hybrid Intel/NVIDIA yang menjalankan **Hyprland** (dikonfigurasi dengan Lua), dengan **Caelestia** untuk dynamic theming berbasis wallpaper.

## Daftar Isi

- [Baca Sebelum Menggunakan](#baca-sebelum-menggunakan)
- [Fitur](#fitur)
- [Struktur Repositori](#struktur-repositori)
- [Flake Inputs](#flake-inputs)
- [Instalasi](#instalasi)
- [Kustomisasi](#kustomisasi)
- [Dynamic Theming](#dynamic-theming)
- [Keybinding Hyprland](#keybinding-hyprland)
- [Bash Aliases](#bash-aliases)
- [Catatan Tambahan](#catatan-tambahan)

---

## Baca Sebelum Menggunakan

Repo ini **bukan** template generik. Konfigurasinya disesuaikan untuk satu mesin tertentu. Sebelum menyalin atau mengadaptasinya, perhatikan hal berikut:

- **Nilai spesifik hardware.** Beberapa pengaturan hanya cocok untuk laptop saya dan bisa menyebabkan layar hitam atau gagal boot di mesin lain:
  - Bus ID NVIDIA Prime di `configuration.nix` (`intelBusId = "PCI:0:2:0"`, `nvidiaBusId = "PCI:1:0:0"`).
  - Parameter kernel seperti `i915.force_probe=46a3`.
  - `AQ_DRM_DEVICES` di `home.nix` (kartu DRM yang dipakai Hyprland sebagai GPU utama).
  - Tata letak monitor di `config/hypr/modules/monitors.lua` (`HDMI-A-1` dan `eDP-1` pada 165 Hz).
- **Secure Boot dengan Lanzaboote.** `systemd-boot` dinonaktifkan dan digantikan oleh Lanzaboote. Tanpa kunci Secure Boot di `/var/lib/sbctl`, sistem tidak akan boot dengan benar. Lihat [langkah instalasi 4](#4-siapkan-secure-boot-atau-nonaktifkan-lanzaboote).
- **Username di-hardcode.** User, path, grup, dan alias semuanya memakai username `andyh`.
- **Lokasi repo di-hardcode.** Alias mengasumsikan repo berada di `~/nixos-config`.
- **NixOS unstable.** Flake ini mengikuti `nixos-unstable`, jadi perilaku paket bisa berubah sewaktu-waktu.
- **Backup data** sebelum menjalankan `nixos-rebuild`.

---

## Fitur

| Komponen | Detail |
|---|---|
| Window manager | Hyprland (Wayland) dengan konfigurasi Lua modular, sesi dikelola UWSM |
| Display manager | SDDM dengan `sddm-astronaut-theme` (varian `pixel_sakura_static`) |
| Boot | Lanzaboote (Secure Boot), tema Plymouth `nixos-bgrt`, silent boot, kernel terbaru |
| Grafis | NVIDIA Prime mode **Sync** dengan iGPU Intel, driver VA-API untuk kedua GPU |
| Dynamic theming | Caelestia Shell dan CLI; warna Kitty dan border Hyprland mengikuti wallpaper |
| Terminal | Kitty, dijalankan lewat `kitty-wrapper.sh` untuk menerapkan skema warna terkini |
| Shell | Bash dengan alias untuk manajemen NixOS |
| Prompt | Starship, tema bisa dipilih antara `catppuccin` dan `bracketed` |
| Ikon / kursor | Tela-circle-dark, Bibata cursors |
| File manager | Thunar dengan plugin archive dan volume, GVFS, udisks2 |
| Audio | PipeWire, peredam noise mikrofon NoiseTorch (dimuat otomatis) |
| Virtualisasi & jaringan | libvirtd (QEMU/KVM), GNS3 2.2.59 (lewat overlay) dengan Dynamips dan ubridge |
| Development | VS Code, Node.js 22, Python 3 beserta dev tools, Postman, Claude Code, Codex CLI |
| Memori | zram (zstd, 50%) ditambah swap file 8 GB |

---

## Struktur Repositori

```
.
├── flake.nix                       # Entry point flake: input dan output sistem `nixos`
├── flake.lock                      # Versi input yang dikunci
├── configuration.nix               # Konfigurasi sistem: boot, driver, service, user, overlay
├── home.nix                        # Konfigurasi Home Manager: paket, Kitty, Bash, Starship, user service
├── hosts/
│   └── hardware-configuration.nix  # Hasil scan hardware mesin saya (jangan dipakai ulang)
├── modules/
│   └── starship-theme.nix          # Mendefinisikan opsi `mySettings.starshipTheme`
└── config/
    ├── hypr/
    │   ├── hyprland.lua            # Entry point Hyprland, memuat module di bawah
    │   ├── hyprland.conf           # Konfigurasi lama format hyprlang, masih di-link ke ~/.config/hypr
    │   ├── modules/
    │   │   ├── appearance.lua      # Gaps, border, blur, shadow, animasi
    │   │   ├── autostart.lua       # Polkit agent, volume mic, warna border awal
    │   │   ├── environment.lua     # Environment variable
    │   │   ├── input.lua           # Keyboard, mouse, touchpad, gesture
    │   │   ├── keybinds.lua        # Keybinding
    │   │   ├── monitors.lua        # Tata letak monitor
    │   │   └── programs.lua        # Terminal dan file manager default
    │   └── scripts/
    │       ├── kitty-wrapper.sh    # Menulis skema warna Caelestia untuk Kitty, lalu membuka Kitty
    │       └── update-hypr-colors.sh  # Menerapkan warna wallpaper ke border jendela Hyprland
    └── starship-theme/
        ├── starship-bracketed.toml
        └── starship-catppuccin.toml
```

---

## Flake Inputs

| Input | Fungsi |
|---|---|
| [nixpkgs](https://github.com/NixOS/nixpkgs) (`nixos-unstable`) | Kumpulan paket |
| [home-manager](https://github.com/nix-community/home-manager) | Manajemen environment user |
| [lanzaboote](https://github.com/nix-community/lanzaboote) | Dukungan Secure Boot |
| [helium-browser-nix-flake](https://github.com/schembriaiden/helium-browser-nix-flake) | Browser Helium |
| [caelestia-shell](https://github.com/caelestia-dots/shell) | Desktop shell dan theming berbasis wallpaper |
| [caelestia-cli](https://github.com/caelestia-dots/cli) | Tool command-line untuk Caelestia |
| [claude-code-nix](https://github.com/sadjow/claude-code-nix) | Paket Claude Code (overlay + Cachix) |
| [codex-cli-nix](https://github.com/sadjow/codex-cli-nix) | Paket Codex CLI (overlay + Cachix) |

Substituter Cachix untuk Claude Code dan Codex CLI diatur di `nix.settings` dalam `configuration.nix`.

---

## Instalasi

Langkah berikut mengasumsikan instalasi NixOS yang masih bersih dan terhubung ke internet.

### 1. Aktifkan flakes

Tambahkan baris berikut ke `/etc/nixos/configuration.nix`, lalu jalankan `sudo nixos-rebuild switch` sekali:

```nix
nix.settings.experimental-features = [ "nix-command" "flakes" ];
```

### 2. Clone repositori

Alias mengharapkan repo berada di `~/nixos-config`:

```bash
git clone https://github.com/USERNAME_KAMU/nixos-config.git ~/nixos-config
cd ~/nixos-config
```

### 3. Gunakan hardware configuration milikmu

Langkah ini wajib. Ganti hasil scan hardware saya dengan milikmu:

```bash
cp /etc/nixos/hardware-configuration.nix ~/nixos-config/hosts/hardware-configuration.nix
```

Lalu cari bus ID GPU kamu:

```bash
lspci | grep -E "VGA|3D"
```

Ubah output-nya ke format yang dipakai NixOS, lalu sesuaikan `intelBusId` dan `nvidiaBusId` di `configuration.nix`:

```
00:02.0 VGA compatible controller: Intel ...   ->  PCI:0:2:0
01:00.0 3D controller: NVIDIA ...              ->  PCI:1:0:0
```

Periksa juga nilai spesifik hardware lainnya yang tercantum di [Baca Sebelum Menggunakan](#baca-sebelum-menggunakan).

### 4. Siapkan Secure Boot, atau nonaktifkan Lanzaboote

**Opsi A: pakai Secure Boot.** Buat kunci sebelum rebuild pertama:

```bash
sudo sbctl create-keys
```

Setelah rebuild, aktifkan Setup Mode di firmware UEFI lalu daftarkan kunci dengan `sudo sbctl enroll-keys --microsoft`. Ikuti [panduan Lanzaboote](https://github.com/nix-community/lanzaboote) untuk prosedur lengkapnya.

**Opsi B: tanpa Secure Boot.** Di `configuration.nix`, ubah menjadi `boot.loader.systemd-boot.enable = true;` dan hapus blok `boot.lanzaboote`.

### 5. Ganti username

Ganti semua kemunculan `andyh` dengan username kamu:

| File | Lokasi |
|---|---|
| `flake.nix` | `home-manager.users.andyh` |
| `configuration.nix` | `users.users.andyh`, `services.displayManager.autoLogin.user`, `nix.settings.trusted-users`, `__GL_SHADER_DISK_CACHE_PATH` |
| `home.nix` | `home.username`, `home.homeDirectory` |

### 6. Build dan aktivasi

```bash
cd ~/nixos-config
sudo nixos-rebuild switch --flake .#nixos
```

---

## Kustomisasi

### Tema Starship

Atur tema di `home.nix`. Nilai yang valid adalah `catppuccin` dan `bracketed`:

```nix
mySettings.starshipTheme = "bracketed";
```

File yang dipakai dibaca dari `config/starship-theme/starship-<tema>.toml`.

### Hyprland

`hyprland.lua` hanya memuat module di `config/hypr/modules/`, jadi setiap bagian konfigurasi ada di file masing-masing. Home Manager me-link `hyprland.lua`, `hyprland.conf`, direktori `modules/`, dan `kitty-wrapper.sh` ke `~/.config/hypr/` melalui `xdg.configFile`.

---

## Dynamic Theming

Caelestia membuat skema warna dari wallpaper yang sedang aktif. Ada dua bagian desktop yang memakainya.

**Kitty**

1. Membuka terminal (`SUPER + Q`) menjalankan `kitty-wrapper.sh`, bukan `kitty` secara langsung.
2. Script membaca `caelestia scheme get`, membuang kode warna ANSI, lalu menulis warnanya ke `~/.cache/caelestia/colors-kitty.conf`.
3. Kitty dibuka dan memuat file tersebut lewat baris `include` di konfigurasinya (`home.nix`).

**Border jendela Hyprland**

1. `update-hypr-colors.sh` membaca warna `primary` dan `surfaceVariant` dari `caelestia wallpaper -p`.
2. Jika warnanya berubah, script memperbarui warna border aktif dan tidak aktif lewat `hyprctl eval`, lalu me-reload konfigurasi Kitty.
3. User service systemd `hypr-dynamic-border` menjalankan script ini setiap 2 detik, dan `autostart.lua` menjalankannya sekali dengan `--force` saat Hyprland dimulai.

---

## Keybinding Hyprland

`SUPER` adalah modifier utama. Didefinisikan di `config/hypr/modules/keybinds.lua`.

| Tombol | Aksi |
|---|---|
| `SUPER + Q` | Buka terminal (Kitty lewat wrapper) |
| `SUPER + E` | Buka file manager (Thunar) |
| `SUPER + D` | Buka/tutup launcher Caelestia |
| `SUPER + B` | Buka VS Code |
| `SUPER + H` | Buka browser Helium |
| `SUPER + L` | Kunci layar (Caelestia) |
| `SUPER + C` | Tutup jendela aktif |
| `SUPER + V` | Toggle floating |
| `SUPER + P` | Toggle pseudo-tiling |
| `SUPER + M` | Keluar dari Hyprland |
| `SUPER + Tombol panah` | Pindah fokus |
| `SUPER + 1..0` | Pindah ke workspace 1-10 |
| `SUPER + SHIFT + 1..0` | Pindahkan jendela ke workspace 1-10 |
| `SUPER + S` / `SUPER + SHIFT + S` | Toggle special workspace / pindahkan jendela ke sana |
| `SUPER + Scroll` | Berpindah antar workspace |
| `SUPER + Drag klik kiri / kanan` | Pindahkan / ubah ukuran jendela |
| `Print` | Screenshot penuh, disimpan ke `~/Pictures/Screenshots/Full` dan disalin |
| `SHIFT + Print` | Screenshot area, disimpan ke `~/Pictures/Screenshots/Region` dan disalin |
| `CTRL + Print` | Screenshot area lalu dibuka di Swappy untuk diedit |
| Tombol media | Volume, mute, mute mic, kecerahan, kontrol pemutar |

Swipe tiga jari secara horizontal di touchpad juga berpindah workspace.

---

## Bash Aliases

Didefinisikan di `home.nix`. Semua path mengasumsikan repo berada di `~/nixos-config`.

**Rebuild**

| Alias | Perintah |
|---|---|
| `rebuild` | `sudo nixos-rebuild switch --flake ~/nixos-config` |
| `rebuild-fast` | `sudo nixos-rebuild switch --fast --flake ~/nixos-config` |
| `rebuild-build` | `sudo nixos-rebuild build --flake ~/nixos-config` |
| `rollback` | `sudo nixos-rebuild switch --rollback` |
| `nix-check` | `sudo nixos-rebuild dry-build --flake ~/nixos-config` |

**Update flake**

| Alias | Perintah |
|---|---|
| `update` | Update semua input flake, lalu `rebuild` |
| `update-hm` | Update input `home-manager` saja |
| `update-nixpkgs` | Update input `nixpkgs` saja |

**Generasi dan garbage collection**

| Alias | Perintah |
|---|---|
| `gens` | Tampilkan daftar generasi sistem |
| `gc` | `sudo nix-collect-garbage -d` |
| `nix-clean` | Garbage collection, lalu optimasi store |
| `gc-week` | Hapus generasi yang lebih lama dari 7 hari |
| `gc3` | Hapus generasi yang lebih lama dari 3 hari |

**Edit konfigurasi**

| Alias | Membuka |
|---|---|
| `edit-nix` | `configuration.nix` |
| `edit-home` | `home.nix` |
| `edit-flake` | `flake.nix` |
| `edit-hypr` | `config/hypr/hyprland.lua` |
| `edit-kitty-wrapper` | `config/hypr/scripts/kitty-wrapper.sh` |

**Git dan utilitas**

| Alias | Perintah |
|---|---|
| `gs` / `ga` / `gcm` / `gp` | `git status` / `git add .` / `git commit -m` / `git push` |
| `croot` | `cd ~/nixos-config` |
| `dirty` | Status git singkat untuk repo |
| `store-size` | Ukuran closure sistem saat ini |
| `nixfast` | `nix shell nixpkgs#<paket>` untuk shell sementara |

---

## Catatan Tambahan

- **State version.** `system.stateVersion` dan `home.stateVersion` bernilai `"25.11"`. Nilai ini mencatat rilis NixOS saat pertama kali diinstal. Jangan dinaikkan kecuali kamu paham apa yang dikontrolnya.
- **Pembersihan backup.** `home.activation.removeBackups` menghapus file `*.backup` (dibuat Home Manager saat ada konflik file) dari home directory setiap selesai aktivasi.
- **NoiseTorch.** User service `noisetorch-mic` memuat NoiseTorch pada mikrofon default saat sesi grafis dimulai, dengan jeda 5 detik agar PipeWire siap lebih dulu.
- **Perekaman layar.** `gpu-screen-recorder` dan `gsr-kms-server` mendapat `cap_sys_admin` melalui security wrapper.
- **GNS3.** `ubridge` dipasang sebagai wrapper dengan capability jaringan dan hanya bisa dijalankan oleh grup `ubridge`.
- **Hardware config.** `hosts/hardware-configuration.nix` adalah milik mesin saya dan disertakan hanya sebagai referensi struktur.
