<!-- # Live Environment Setup -->
## Connect Installation Medium to Internet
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

## Update System Clock
```shell
timedatectl set-timezone "America/New_York"
```

## Update Keyring
In case the ISO is out of date.
```shell
pacman -Sy archlinux-keyring
```

---

<!-- # Arch Linux System Installation -->
## Disk Partitioning and Formatting
```shell
fdisk -l
fdisk /dev/the_disk_to_be_partitioned
```

| Mount point | Partition | Partition Type | Size of Choice |
|-------------|-----------|----------------|----------------|
| /mnt/boot   | /dev/*efi_system_partition* | EFI system partition (type 1) | 1GB                     |
| \[SWAP\]    | /dev/*swap_partition*       | Linux Swap (type 19)          | x1 or x.5 System RAM    |
| /mnt        | /dev/*root_partition*       | Linux x86-64 root (type 23)   | Remainder of the device |

[ext4](https://wiki.archlinux.org/title/Ext4) is an old, but stable, filesystem.  
[Btrfs](https://wiki.archlinux.org/title/Btrfs)
 and [Bcachefs](https://wiki.archlinux.org/title/Bcachefs)
 are CoW filesystems that support snapshotting, and may be desired instead.
```shell
mkfs.fat -F 32 /dev/efi_system_partition -n GRUB
mkswap /dev/swap_partition -L SWAP
mkfs.ext4 /dev/root_partition -L ARCH
```

Mount the filesystems into the live environment to generate the fstab and
 install Arch Linux.
```shell
mount /dev/root_partition /mnt
mount --mkdir /dev/efi_system_partition /mnt/boot
swapon /dev/swap_partition
```

---
LVM stuffs
```shell
lvmdiskscan
pvcreate <block_device>
vgcreate arch <block_device>
vgdisplay
lvcreate -C -L SIZE arch -n swap
lvcreate -L SIZE arch -n os
lvcreate -l 100%FREE arch -n home
lvdisplay

add lvm2 to mkinitcpio.conf
pacman -S lvm2 (runs mkinitcpio -P)
```
---

## System Installation
Install Arch Linux.
```shell
pacstrap -K /mnt base linux linux-firmware
```

Copy systemd-networkd configuration files.
```shell
cp /etc/systemd/network/* /mnt/etc/systemd/network/.
```

Generate fstab based on mounted filesystems. Check that the fstab is correct!
```shell
genfstab -U /mnt >> /mnt/etc/fstab
```

## Chroot
The next few sections depend on being chrooted into the mounted filesystem.
```shell
arch-chroot /mnt
```

### System/CLI Applications
```shell
pacman -Syu sudo vim git stow
pacman -Syu base-devel pacman-contrib networkmanager ufw man-db man-pages texinfo wget curl w3m tmux unzip openssh
```

### Configuration
Change configuration files, like `/etc/pacman.conf` to add the multilib repo, enable parallel downloads, etc.

Set up time.
> `<Region>` and `<City>` are dependent on location.
```shell
ln -sf /usr/share/zoneinfo/<Region>/<City> /etc/localtime
hwclock --systohc
```

Edit `/etc/locale.gen` and uncomment `en_US.UTF-8 UTF-8` and other desired locales  
Then generate locales.
```shell
locale-gen
```

Create `/etc/locale.conf` with `LANG=en_US.UTF-8` in it.

Create `/etc/hostname` with a desired hostname in it.

Create a password for root.
```shell
passwd
```

### Bootloader Installation and Configuration
Install the appropriate ucode package for the CPU.
```shell
pacman -Syu amd-ucode
```
**OR**
```shell
pacman -Syu intel-ucode
```

Install bootloader packages.
```shell
pacman -Syu grub efibootmgr
```

To dual-boot Windows, install `os-prober`.
```shell
pacman -Syu os-prober
``` 

Install bootloader.
```shell
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=arch
```

To dual-boot Windows, edit `/etc/default/grub` to include `GRUB_DISABLE_OS_PROBER=false`

Generate bootloader configuration.
```shell
grub-mkconfig -o /boot/grub/grub.cfg
```

NOTE: This will not capture Windows because arch-chroot does not allow direct access to disks. You will run this command once booted into the actual OS and the Windows boot device is mounted.

### Exit the Chroot and Boot Arch Linux
```shell
exit
reboot
```