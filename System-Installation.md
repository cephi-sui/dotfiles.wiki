<!-- # Live Environment Setup -->
## Connect Installation Medium to the Internet
Connect to the Internet using the interactive `iwctl` command.
```shell
iwctl
```

> `<device>` and `<SSID>` are dependent on the device list and desired network.
```shell
device list
station <device> scan
station <device> get-networks
station <device> connect <SSID>
quit
```

Check that the connection is up.
```shell
ping archlinux.org
```

## Update Keyring
In case the ISO is out of date.
```shell
pacman -Sy archlinux-keyring
```

<!-- # Arch Linux System Installation -->
## Disk Setup
```shell
fdisk -l
fdisk </dev/the_disk_to_be_partitioned>
```
### Disk Partitioning

#### Option 1) Physical Partitions
| Mount point | Partition | Partition Type | Size of Choice |
|-------------|-----------|----------------|----------------|
| /mnt/boot   | /dev/*efi_system_partition* | EFI system partition (uefi, 1) | 1GiB                    |
| /mnt        | /dev/*root_partition*       | Linux x86-64 root (23)         | At least 128GiB         |
| /mnt/home   | /dev/*home_partition*       | Linux home (42)                | Remainder of the device |

#### Option 2) Logical Partitions
| Mount point | Partition | Partition Type | Size of Choice |
|-------------|-----------|----------------|----------------|
| /mnt/boot   | /dev/*efi_system_partition* | EFI system partition (uefi, 1) | 1GiB                    |
|             | /dev/*lvm_partition*        | Linux LVM (lvm, 44)            | Remainder of the device |

Create physical volume.
```shell
pvcreate </dev/lvm_partition>
```
Create volume group on physical volume.
```shell
vgcreate <vg_name> </dev/lvm_partition>
```
Create logical volumes in volume group.
```shell
lvcreate -L <root_size_in_GiB>G <vg_name> -n root
lvcreate -l 100%FREE <vg_name> -n home
```
Check status.
```shell
lvmdiskscan
pvdisplay
vgdisplay
lvdisplay
```

### Filesystem Formatting
By default, ext4 reserves 5% of the filesystem's blocks for root processes. <br>
Only ~50GiB are required for this purpose, so `<reserved_block_%>` can be lowered to meet this target.
```shell
mkfs.fat -F 32 </dev/efi_system_partition> -n GRUB
mkfs.ext4 </dev/root_partition> -L ARCH
mkfs.ext4 -m <reserved_block_%> </dev/home_partition> -L HOME
```

Mount the filesystems into the live environment to generate the fstab and
 install Arch Linux.
```shell
mount </dev/root_partition> /mnt
mount --mkdir </dev/efi_system_partition> /mnt/boot
mount --mkdir </dev/home_partition> /mnt/home
```

### Configure Swap File
```shell
mkswap --size <swap_size_in_GiB>G --file /mnt/swapfile
```

```shell
swapon /mnt/swapfile
```

## System Installation
Install Arch Linux.
```shell
pacstrap -K /mnt base linux linux-firmware linux-headers
```

Install utilities.
```shell
pacstrap -K /mnt e2fsprogs firewalld networkmanager vim w3m tmux
```

> Optional: Install onboard audio firmware with `pacstrap -K sof-firmware`

Generate fstab based on mounted filesystems.
```shell
genfstab -U /mnt >> /mnt/etc/fstab
```

## Chroot
The next few sections depend on being chrooted into the mounted filesystem.
```shell
arch-chroot /mnt
```

### Configuration
#### Pacman
Edit `/etc/pacman.conf` with desired settings.
| /etc/pacman.conf |
|:-----------------|
| `ParallelDownloads = 5` |
| `[multilib]`<br>`Include = /etc/pacman.d/mirrorlist` |

#### Time
> `<Region>` and `<City>` are dependent on location.
```shell
ln -srf /usr/share/zoneinfo/<Region>/<City> /etc/localtime
hwclock --systohc
```

#### Locale
Edit `/etc/locale.gen` and uncomment `en_US.UTF-8 UTF-8` and other desired locales.
| /etc/locale.gen |
|:----------------|
| `en_US.UTF-8 UTF-8` |

Generate locales.
```shell
locale-gen
```

Create `/etc/locale.conf` with default locale.
| /etc/locale.conf |
|:-----------------|
| `LANG=en_US.UTF-8` |

Create `/etc/hostname` with a desired hostname in it.
| /etc/hostname |
|:--------------|
| `<hostname>` |

#### Optional: LVM
Add the lvm2 module to `/etc/mkinitcpio.conf`.
| /etc/mkinitcpio.conf |
|:---------------------|
| `HOOKS=(base udev autodetect microcode modconf kms keyboard keymap block lvm2 filesystems fsck)` |

Installing the lvm2 userspace tools will automatically run `mkinitcpio -P`.
```shell
pacman -Syu lvm2
```

#### Root User
Create a password for root.
```shell
passwd
```

### Bootloader Installation and Configuration
Install the appropriate ucode package for the CPU. <br>
`pacman -Syu amd-ucode` **OR** `pacman -Syu intel-ucode`

Install bootloader packages.
```shell
pacman -Syu grub efibootmgr
```

Install bootloader.
```shell
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=arch
```

Modify bootloader configuration.
| /etc/default/grub |
|:--------------|
| `GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet splash nowatchdog"` |

> Optional: Add the `amdgpu.vm_update_mode=3` kernel parameter for AMD Radeon 7000 series and higher.

Generate bootloader configuration.
```shell
grub-mkconfig -o /boot/grub/grub.cfg
```

## Exit Chroot and Boot Arch Linux
```shell
exit
reboot
```
