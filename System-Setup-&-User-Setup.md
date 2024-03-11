# Arch Linux System Setup
To dual boot Windows, mount the partition with the Windows bootloader and run this command again. It should have output stating that Windows was found.
```shell
grub-mkconfig -o /boot/grub/grub.cfg
```

Enable the firewall before connecting to the Internet.
```shell
ufw enable
```

Enable networking.
```shell
systemctl enable --now ufw NetworkManager systemd-networkd systemd-resolved
```

Allow systemd-resolved to manage DNS resolution instead of NetworkManager.
```shell
sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

If desired, connect to Wi-Fi.
> `<network>` and `<password>` are dependent on the desired network.
```shell
nmcli d wifi list
nmcli d wifi connect <network> password <password>
```

Enable time synchronization
```shell
systemctl enable --now systemd-timesyncd
```

Enable SSD trimming to prolong the SSD lifespan.
```shell
systemctl enable fstrim.timer
```

Refresh mirrors on a weekly basis.
```shell
pacman -Syu reflector && systemctl enable reflector.timer
```

Install CPU frequency controls.
```shell
pacman -Syu power-profiles-daemon python-gobject && sudo systemctl enable --now power-profiles-daemon
```

Configure the main user.
```shell
useradd -m <user>
```
```shell
passwd <user>
```

Add user to sudoers, either through adding the user or uncommenting the
 wheel or sudo lines and then adding the user to the group.
```shell
EDITOR=vim visudo
```

## Graphics
### [AMD](https://wiki.archlinux.org/title/AMDGPU)
`mesa` is the DRI driver for 3D acceleration.  
`vulkan-radeon` adds `Vulkan` support.  
`libva-mesa-driver` adds `VA-API` accelerated video decoding.  
`mesa-vdpai` adds `VDPAU` accelerated video decoding.
```shell
pacman -Syu mesa lib32-mesa vulkan-radeon lib32-vulkan-radeon libva-mesa-driver lib32-libva-mesa-driver mesa-vdpau lib32-mesa-vdpau
```

```shell
reboot
```

### [NVIDIA](https://wiki.archlinux.org/title/NVIDIA)
Set up the [NVIDIA mkinitcpio hook](https://wiki.archlinux.org/title/NVIDIA#pacman_hook) for pacman.

```shell
pacman -Syu nvidia nvidia-utils lib32-nvidia-utils nvidia-settings
```

For Wayland compositors, set the `modeset` kernel module parameter in GRUB.
```
nvidia_drm.modeset=1
```

```shell
reboot
```

Make sure that nvidia drivers are in use
```shell
lspci -k | grep -B 2 nvidia
```

### [Intel](https://wiki.archlinux.org/title/Intel_graphics)
`mesa` is the DRI driver for 3D acceleration.  
`vulkan-intel` adds `Vulkan` support.  
`intel-media-driver` adds `VA-API` accelerated video decoding.
```shell
pacman -Syu mesa lib32-mesa vulkan-intel lib32-vulkan-intel intel-media-driver
```

```shell
reboot
```

---

# Arch Linux User Setup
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