# Arch Linux System Installation #
Arch Linux is installed by booting the target computer to an Arch livecd image (typically on a flash drive), which includes all of the needed utilities to install the operating system onto the target drive. Note that these steps are tailored toward UEFI systems, and would need to be adjusted to boot on systems running in BIOS or CSM mode.

## Useful Links ##
- [Arch Linux Downloads](https://www.archlinux.org/download/)
- [Official Installation Guide](https://wiki.archlinux.org/index.php/Installation_guide)
- Components:
    - Network Manager: [netctl](https://wiki.archlinux.org/index.php/Netctl)
    - DHCP Client: [dhcpcd](https://wiki.archlinux.org/index.php/Dhcpcd)
    - Boot Loader: [systemd-boot](https://wiki.archlinux.org/index.php/Systemd-boot)

## Installation Steps ##
### Booting the Arch installer media ###
Use [Rufus](https://rufus.ie) to create a bootable USB flash drive with GPT partition scheme, for a UEFI target system. If prompted, choose to write the image in dd mode.

Internet access is required during installation. If using a wired connection, connect the ethernet cable to the machine before booting, and the machine will automatically receive an IP address via DHCP. If using wireless, see below for steps to connect once booted into the live media.

Connect the flash drive to the machine, and boot to the live media. Once booted, check that the system is booted in 64-bit UEFI mode using `cat /sys/firmware/efi/fw_platform_size`, which should return `64`.

### Connect to Wi-Fi

Newer installation medias use `iwctl` to configure Wi-Fi networks during setup.

List all devices:

`[iwd]# device list`

Scan for networks:

`[iwd]# station <device> scan`

List all available networks:

`[iwd]# station <device> get-networks`

Connect to a network:

`[iwd]# station <device> connect <ssid>`

If using an older installation media, instead run `wifi-menu` and follow the prompts to connect to the network.

Verify internet connectivity by pinging any site before proceeding.

### Update the system clock ###
```
timedatectl set-ntp true
timedatectl status
```

### Partition the drive ###
Display detected drives using `fdisk -l`.

With a standard SATA drive, the disk will typically be listed as `/dev/sda`, while NVME drives will typically be listed as `/dev/nvme0n1`. The steps below will use `/dev/sda` as an example, so adjust the following commands as needed.

Once finished, the drive should have four partitions with the following layout:
```
/dev/sda1  EFI System           1 GiB
/dev/sda2  Linux root (x86-64)  25 GiB (or more if enough space on drive)
/dev/sda3  Linux home           Remaining space
/dev/sda4  Linux swap           Variable - see below
```

Note that a swap partiton is optional. It is really only needed when the memory usage of the system is expected to exceed the amount of physical memory installed in the system. On systems with very little physical memory, 1-2 times the amount of memory is a typical recommendation. On systems with ample physical memory, this partition can be omitted from the following steps.

Use [fdisk](https://wiki.archlinux.org/index.php/Fdisk) to create the partitions interactively:
```
fdisk /dev/sda
```

For each partition:
- Enter `n` to create a new partition, then follow the prompts to define the size of the partition.
- Enter `t` to change the partition type, then enter the number for the desired partition type:
    - EFI System: `1`
    - Linux root (x86-64): `23`
    - Linux var: `45`
    - Linux home: `42`
    - Linux swap: `19`

Once finished, enter `p` to list the partition table and confirm that everything looks correct, then enter `w` to write changes to the disk and exit.

### Format the partitions ###
```
mkfs.fat -F 32 /dev/sda1
mkfs.ext4 /dev/sda2
mkfs.ext4 /dev/sda3
mkswap /dev/sda4
```

### Mount the partitions ###
```
mount /dev/sda2 /mnt
mount --mkdir /dev/sda1 /mnt/boot
mount --mkdir /dev/sda3 /mnt/home
swapon /dev/sda4
```

### Download a current pacman mirror list ###
```
curl "https://archlinux.org/mirrorlist/?country=US&protocol=https&ip_version=4&use_mirror_status=on" | cut -c2- > /etc/pacman.d/mirrorlist
```

### Install base packages ###
```
pacstrap /mnt base base-devel linux linux-firmware dhcpcd inetutils man-db man-pages netctl openssh vim git
```

### Generate fstab file ###
```
genfstab -U /mnt >> /mnt/etc/fstab
```
Verify the resulting file is correct.

### Chroot into the new system ###
```
arch-chroot /mnt
```

### Set the time zone and hardware clock ###
```
ln -sf /usr/share/zoneinfo/US/Eastern /etc/localtime
hwclock --systohc
```

### Configure localization ###
```
sed -i "s/^\#\(en_US\.UTF\-8.*$\)/\1/" /etc/locale.gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
locale-gen
```

### Configure the hostname ###
```
echo "hostname" > /etc/hostname
```

Add matching entries to `/etc/hosts`
```
127.0.0.1   localhost
::1         localhost
127.0.0.1   hostname.domain     hostname
```

### Use traditional interface names (eth0, wlan0, etc...) ###
```
ln -s /dev/null /etc/udev/rules.d/80-net-setup-link.rules
```

### Install wifi-menu dependencies ###
Only needed if wifi-menu will be used to configure wireless connections on the installed system.
```
pacman -S dialog wpa_supplicant
```

### Set root password
```
passwd
```

### Enable 32-bit packages ###
Edit `/etc/pacman.conf` and uncomment the `multilib` section, then run:
```
pacman -Syu
```

### Install Intel microcode updates ###
```
pacman -S intel-ucode
```

### Set up boot manager ###
```
bootctl --path=/boot install
```
Edit `/boot/loader/entries/arch.conf` to create a new loader entry for Arch, with the following contents:
```
title	Arch Linux
linux 	/vmlinuz-linux
initrd  /intel-ucode.img
initrd  /initramfs-linux.img
options root=/dev/sda2 rootfstype=ext4 rw add_efi_memmap
```
Edit `/boot/loader/loader.conf` with the following contents:
```
default arch
timeout 1
editor 1
```

### Reboot into the installed system ###
```
exit
umount -R /mnt
reboot
```

### Set up networking ###
If using a wired connection, copy one of the example profiles from `/etc/netctl/examples` to `/etc/netctl` and modify it as needed.

If using a wireless connection, run `wifi-menu -o` and follow the prompts to connect to the network and create the profile.

To connect to the configured network on startup, run:
```
netctl enable <profile>
netctl start <profile>
```

### Enable NTP service ###
```
timedatectl set-ntp true
```

### Create user account with sudo priviledges ###
Grant sudo priviledges to the `wheel` group by running `visudo` and uncommenting the associated line.
```
useradd -m -G wheel <username>
passwd <username>
```

### Desktop environment setup ###
Type `exit` to log out of the root account, then log in as the user that was just created. Follow the instructions in the [Post-Installation Setup](Arch-Post-Installation-Setup) to install the remaining packages and finish setting up the desktop environment.
