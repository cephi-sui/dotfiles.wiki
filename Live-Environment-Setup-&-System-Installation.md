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
| /mnt        | /dev/*root_partition*       | Linux x86-64 root (23)         | At least 32GiB          |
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
```shell
mkfs.fat -F 32 </dev/efi_system_partition> -n GRUB
mkfs.ext4 </dev/root_partition> -L ARCH
mkfs.ext4 </dev/home_partition> -L HOME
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
pacstrap -K /mnt base linux linux-firmware vim
```

Copy systemd-networkd configuration files.
```shell
cp /etc/systemd/network/* /mnt/etc/systemd/network/.
```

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
|ParallelDownloads = 5 |
|[multilib] <br>Include = /etc/pacman.d/mirrorlist |

#### Time
> `<Region>` and `<City>` are dependent on location.
```shell
ln -sf /usr/share/zoneinfo/<Region>/<City> /etc/localtime
hwclock --systohc
```

#### Locale
Edit `/etc/locale.gen` and uncomment `en_US.UTF-8 UTF-8` and other desired locales.
| /etc/locale.gen |
|:----------------|
|en_US.UTF-8 UTF-8|

Generate locales.
```shell
locale-gen
```

Create `/etc/locale.conf` with default locale.
| /etc/locale.conf |
|:-----------------|
|LANG=en_US.UTF-8  |

Create `/etc/hostname` with a desired hostname in it.

#### Optional: LVM Configuration
| /etc/mkinitcpio.conf |
|:---------------------|
|HOOKS=(base udev autodetect microcode modconf kms keyboard keymap block **lvm2** filesystems fsck) |

Installing the lvm2 userspace tools will automatically run `mkinitcpio -P`.
```shell
pacman -Syu lvm2
```

### Root User Configuration
Create a password for root.
```shell
passwd
```

### Primary User Configuration
Configure the main user.
```shell
useradd -m <username>
passwd <username>
```

Add user to sudoers, either through adding the user or uncommenting the
 wheel/sudo group lines and then adding the user to the group.
```shell
visudo
```

### System and CLI Application Installation
```shell
pacman -Syu sudo git stow
git clone https://github.com/cephi-sui/dotfiles /home/<username>/.files
cd !$install
./install_cli.sh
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

Install bootloader.
```shell
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=arch
```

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