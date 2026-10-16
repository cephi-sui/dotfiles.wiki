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

## Git Configuration
```shell
sudo pacman -Syu git
EDITOR=vim git config --global --edit
```

||
|:-|
| `[user]` |
| `    name = <username>` |
| `    email = <email>` |
| `[init]` |
| `    defaultBranch = main` |
| `[pull]` |
| `    rebase = true` |

## System/CLI Application Installation
```shell
./install.sh
```

# THE SCRIPT TAKES OVER HERE

```shell
sudo pacman -Syu pacman-contrib base-devel man-db man-pages texinfo wget curl unzip openssh btop htop nvtop speedtest-cli
```

## AUR and mkinitcpio Setup
This section could go in the System Setup section, but `rustup` and `paru` install on a per-user basis.

### AUR Helper (paru)
AUR helpers are not recommended, but are nice to have.  
`yay` is the most popular and known-to-work. But `paru` is written in Rust.
```shell
cd ~/.files/git
git clone https://aur.archlinux.org/paru-bin.git && cd paru-bin
makepkg -si
```