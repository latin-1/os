# OS

```sh
sudo bluebuild generate-iso --iso-name OS.iso --variant silverblue --secure-boot-url '' --enrollment-password '' image ghcr.io/latin-1/os
```

## Kernel

### Btrfs

> https://discussion.fedoraproject.org/t/root-mount-options-are-ignored-in-fedora-atomic-desktops-42-and-later/148562

```sh
sudo rpm-ostree kargs --delete=rootflags=subvol=root --append=rootflags=subvol=root,compress=zstd:1
```

### AMDGPU

```sh
sudo rpm-ostree kargs --append-if-missing=amdgpu.abmlevel=0
```

## System

### Shell

```sh
chsh --shell /usr/bin/fish
```

### Date & Time

```sh
timedatectl set-ntp true
```

### Display

> https://gitlab.gnome.org/GNOME/gnome-control-center/-/work_items/3742

```sh
gdctl set --persistent --logical-monitor --monitor eDP-1 --primary --color-mode sdr-native
```

## Flatpak

### Fonts

> https://github.com/flatpak/flatpak/issues/1563

```sh
mkdir -p ~/.config/fontconfig/conf.d
cp /usr/share/fontconfig/conf.avail/99-os.conf ~/.config/fontconfig/conf.d/99-os.conf
sudo flatpak override --system --filesystem=xdg-config/fontconfig:ro
```
