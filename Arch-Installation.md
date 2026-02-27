# Arch Linux Installation

Arch Linux is installed by booting the target computer to an Arch livecd image (typically on a flash drive), which includes all of the needed utilities to install the operating system onto the target drive. Note that these steps are tailored toward UEFI systems, and would need to be adjusted to boot on systems running in BIOS or CSM mode.

## Useful Links
- [Arch Linux Downloads](https://www.archlinux.org/download/)
- [Official Installation Guide](https://wiki.archlinux.org/index.php/Installation_guide)
- Components:
    - Network Manager: [NetworkManager](https://wiki.archlinux.org/title/NetworkManager)
    - Boot Loader: [systemd-boot](https://wiki.archlinux.org/index.php/Systemd-boot)

## Installation Steps

### Booting the Arch installer media
Internet access is required during installation. If using a wired connection, connect the ethernet cable to the machine before booting, and the machine will automatically receive an IP address via DHCP. If using wireless, see below for steps to connect once booted into the live media.

Connect the flash drive to the machine, and boot to the live media. Once booted, check that the system is booted in 64-bit UEFI mode using `cat /sys/firmware/efi/fw_platform_size`, which should return `64`.

### Start tmux session
It is recommended to run the remaining steps in tmux in case output needs to be scrolled back for review.

Default tmux keys for copy mode:

`C-b` then `[` enters copy mode. `Esc` exits copy mode.

In copy mode, `space` starts a selection and `enter` copies the selection.

### Connect to Wi-Fi

Run `iwctl` to configure Wi-Fi networks during setup.

List all devices:

`[iwd]# device list`

Scan for networks:

`[iwd]# station <device> scan`

List all available networks:

`[iwd]# station <device> get-networks`

Connect to a network:

`[iwd]# station <device> connect <ssid>`

Verify internet connectivity by pinging any site before proceeding.

### Full system encryption (optional)
Follow [Encrypting an entire system](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system#LVM_on_LUKS) if drive encryption is desired. Remember to use the LVM volumes created by this guide when creating filesystems below.

### Partition the drive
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
- Enter `t` to change the partition type, then enter the number for the desired partition type: (verify numbers as these can change over time)
    - EFI System: `1`
    - Linux root (x86-64): `23`
    - Linux var: `45`
    - Linux home: `42`
    - Linux swap: `19`

Once finished, enter `p` to list the partition table and confirm that everything looks correct, then enter `w` to write changes to the disk and exit.

### Format the partitions
```
mkfs.fat -F 32 /dev/sda1
mkfs.ext4 /dev/sda2
mkfs.ext4 /dev/sda3
mkswap /dev/sda4
```

### Mount the partitions
```
mount /dev/sda2 /mnt
mount --mkdir /dev/sda1 /mnt/boot
mount --mkdir /dev/sda3 /mnt/home
swapon /dev/sda4
```

### Run the first setup script
```
curl -L https://pkg.stiles.dev/arch-install.sh | bash -
```

### Chroot into the new system
```
arch-chroot -S /mnt
```

### Clone system dotfiles and run system bootstrap
```
alias sysyadm="sudo -E yadm --yadm-dir /etc/yadm --yadm-data /usr/share/yadm"
sysyadm clone --no-checkout --no-bootstrap -w / https://github.com/stilesdev/dotfiles-system
sysyadm checkout /
sysyadm bootstrap
sysyadm remote set-url origin "git@github.com:stilesdev/dotfiles-system.git"
```

### Finish encrypted setup
If using encrypted drives, finish [configuring mkinitcpio and systemd-boot](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system#Configuring_mkinitcpio_3).

### Reboot into the installed system
```
exit
umount -R /mnt
reboot
```

### Enable NTP service
```
timedatectl set-ntp true
```
