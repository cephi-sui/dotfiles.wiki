<!-- # System Setup -->
## Networking
Enable firewall and networking.
```shell
systemctl enable --now firewalld NetworkManager systemd-networkd systemd-resolved
```

Allow systemd-resolved to manage DNS resolution instead of NetworkManager.
```shell
ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

If desired, connect to Wi-Fi.
> `<network>` and `<password>` are dependent on the desired network.
```shell
nmcli d wifi list
nmcli d wifi connect <network> password <password>
```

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

## System and CLI Application Installation
```shell
pacman -Syu git stow
sudo -u <username> git clone https://github.com/cephi-sui/dotfiles /home/<username>/.files
cd !$/install
./install_cli.sh
```

## Time Synchronization
```shell
systemctl enable --now systemd-timesyncd
```

## SDD Trimming
```shell
systemctl enable fstrim.timer
```

## Reflector
Refresh pacman mirrors on a weekly basis.
```shell
pacman -Syu reflector && systemctl enable reflector.timer
```

Editor `/etc/xdg/reflector/reflector.conf` to prefer faster, closer mirrors.
| /etc/xdg/reflector/reflector.conf |
|:----------------------------------|
|--country "United States" |
|--sort rate               |

## CPU Frequency Control
```shell
pacman -Syu power-profiles-daemon python-gobject && systemctl enable --now power-profiles-daemon
powerprofilesctl
```

## Optional: Windows Dual-Boot
```shell
pacman -Syu os-prober
```

Edit `/etc/default/grub`.
| /etc/default/grub |
|:------------------|
|GRUB_DISABLE_OS_PROBER=false |

Mount the partition containing the Windows bootloader and run this command.  
 It should have output stating that Windows was found.
```shell
grub-mkconfig -o /boot/grub/grub.cfg
```

## Graphics
### [AMD](https://wiki.archlinux.org/title/AMDGPU)
`mesa` is the DRI driver for 3D acceleration.  
`vulkan-radeon` adds `Vulkan` support.  
`libva-mesa-driver` adds `VA-API` accelerated video decoding.  
`mesa-vdpau` adds `VDPAU` accelerated video decoding.
```shell
pacman -Syu mesa lib32-mesa vulkan-radeon lib32-vulkan-radeon libva-mesa-driver lib32-libva-mesa-driver mesa-vdpau lib32-mesa-vdpau
reboot
```

### [NVIDIA](https://wiki.archlinux.org/title/NVIDIA)
Set up the [NVIDIA mkinitcpio hook](https://wiki.archlinux.org/title/NVIDIA#pacman_hook) for pacman.

```shell
pacman -Syu nvidia nvidia-utils lib32-nvidia-utils nvidia-settings
```

For Wayland compositors, set the `modeset` kernel module parameter in GRUB.
| /etc/default/grub |
|:------------------|
|GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet nvidia_drm.modeset=1" |

```shell
reboot
```

Make sure that nvidia drivers are in use.
```shell
lspci -k | grep -B 2 nvidia
```

### [Intel](https://wiki.archlinux.org/title/Intel_graphics)
`mesa` is the DRI driver for 3D acceleration.  
`vulkan-intel` adds `Vulkan` support.  
`intel-media-driver` adds `VA-API` accelerated video decoding.
```shell
pacman -Syu mesa lib32-mesa vulkan-intel lib32-vulkan-intel intel-media-driver
reboot
```