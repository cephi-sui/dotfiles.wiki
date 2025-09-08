<!-- # System Setup -->
## Networking
Enable firewall and networking.
```shell
systemctl enable --now firewalld NetworkManager systemd-resolved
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

## Time Synchronization
```shell
systemctl enable --now systemd-timesyncd
```

## Out-Of-Memory Daemon
```shell
systemctl enable --now systemd-oomd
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

Edit `/etc/xdg/reflector/reflector.conf` to prefer faster, closer mirrors.
| /etc/xdg/reflector/reflector.conf |
|:----------------------------------|
| `--country "United States"` |
| `--sort rate`               |

## Bluetooth
```shell
pacman -Syu bluez bluez-utils && systemctl enable --now bluetooth
```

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
| `GRUB_DISABLE_OS_PROBER=false` |

Mount the partition containing the Windows bootloader and run this command. <br>
It should have output stating that Windows was found.
```shell
grub-mkconfig -o /boot/grub/grub.cfg
```

## Graphics
### [AMD](https://wiki.archlinux.org/title/AMDGPU)
`mesa` is the DRI driver for 3D acceleration. <br>
`vulkan-radeon` adds `Vulkan` support. <br>
`libva-mesa-driver` adds `VA-API` accelerated video decoding. <br>
```shell
pacman -Syu mesa lib32-mesa vulkan-radeon lib32-vulkan-radeon libva-mesa-driver lib32-libva-mesa-driver
```

Optional: `mesa-vdpau` adds `VDPAU` accelerated video decoding.
```shell
pacman -Syu mesa-vdpau lib32-mesa-vdpau
```

Set the `amdgpu.vm_update_mode=3` kernel parameter for AMD Radeon 7000 series. <br>
This seems to fix a rare page fault issue when playing specific games.
| /etc/default/grub |
|:------------------|
| `GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet amdgpu.vm_update_mode=3"` |

```shell
grub-mkconfig -o /boot/grub/grub.cfg
reboot
```

### [NVIDIA](https://wiki.archlinux.org/title/NVIDIA)
Before you forget, set up the [NVIDIA mkinitcpio hook](https://wiki.archlinux.org/title/NVIDIA#pacman_hook) for pacman.

Install NVIDIA drivers.
```shell
pacman -Syu nvidia nvidia-utils lib32-nvidia-utils nvidia-settings
```

For Wayland compositors, set the `modeset` kernel module parameter in GRUB.
| /etc/default/grub |
|:------------------|
| `GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet nvidia_drm.modeset=1"` |

```shell
grub-mkconfig -o /boot/grub/grub.cfg
reboot
```

Make sure that nvidia drivers are in use.
```shell
lspci -k | grep -B 2 nvidia
```

### [Intel](https://wiki.archlinux.org/title/Intel_graphics)
`mesa` is the DRI driver for 3D acceleration. <br>
`vulkan-intel` adds `Vulkan` support. <br>
`intel-media-driver` adds `VA-API` accelerated video decoding.
```shell
pacman -Syu mesa lib32-mesa vulkan-intel lib32-vulkan-intel intel-media-driver
reboot
```
