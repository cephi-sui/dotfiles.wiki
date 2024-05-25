<!-- # User Setup -->
## Primary User Configuration
Configure the primary user.
```shell
useradd -m <username>
passwd <username>
```

Add user to sudoers, either through adding the user or uncommenting the
 wheel/sudo group lines and then adding the user to the group.
```shell
pacman -Syu sudo
EDITOR=vim visudo
```

---

Before starting this section, log in as a non-root user.

## System and CLI Application Installation
```shell
sudo pacman -Syu git stow
git config --global init.defaultBranch main
git clone https://github.com/cephi-sui/dotfiles ~/.files
cd !$/install
./install_cli.sh
```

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
cd ~/.files/git
git clone https://aur.archlinux.org/paru.git && cd paru
makepkg -si
```

### mkinitcpio Firmware
Install firmware for mkinitcpio so it stops reporting warnings.
```shell
paru -S mkinitcpio-firmware
```