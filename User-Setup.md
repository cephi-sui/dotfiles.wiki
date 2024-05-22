<!-- # User Setup -->
Before starting this section, log in as a non-root user.

## AUR and mkinitcpio Setup
This section could go in the System Setup section, but `rustup` and `paru` install on a per-user basis.

### Dev Tools
`rustup` is needed for `paru`.
```shell
sudo pacman -Syu rustup
rustup default stable
```

### AUR Helper (paru)
AUR helpers are not recommended, but are nice to have.  
`yay` is the most popular and known-to-work. But `paru` is written in Rust so...
```shell
mkdir -p ~/Downloads/git
cd !$
git clone https://aur.archlinux.org/paru.git && cd paru
makepkg -si
```

### mkinitcpio Firmware
Install firmware for mkinitcpio so it stops reporting warnings.
```shell
paru -S mkinitcpio-firmware
```