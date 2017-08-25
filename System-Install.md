# System Install
This page describes the steps necessary to setup a system from scratch

# Table Of Contents
- [Setup](#setup)
- [Disk Prep](#disk-prep)
- [Install Base](#install-base)
- [System Prep](#system-prep)

# Setup
First [download and create an Arch installation ISO](https://wiki.archlinux.org/index.php/USB_flash_installation_media). Then boot from the USB and perform the following actions.

- Connect to internet
    - Run `wifi-menu` and input wifi network information
    - Wait 5 seconds, then run `ping google.com` to see if we are connected to the internet
- Update system clock
    - Run `timedatectl set-ntp true`
    - Check status with `timedatectl status`

# Disk Prep
This section contains instructions for preparing an encrypted disk. While still in the Arch ISO USB:

- Identify partition to install system
    - List disks and partitions with `fdisk -l` or `lsblk -f`
    - Remember the `/dev/sdXY` name of the partition, instructions will contain the placeholder value `sdXY`
- Securely erase the partition
    - Run `cryptsetup open --type plain /dev/sdXY container --key-file /dev/random` to create a temporary dm-crypt container in our partition
    - Erase the contents of this temporary dm-crypt container with `dd if=/dev/zero of=/dev/mapper/container status=progress bs=1M`
    - Close temporary container with `cryptsetup close container`
- Create a dm-crypt luks container
    - Create a new permanent dm-crypt luks container with `cryptsetup -y -v luksFormat /dev/sdXY`
    - Open the new container with `cryptsetup open /dev/sdXY cryptroot`
    - Make an ext4 partition inside the dm-crypt container with `mkfs.ext4 /dev/mapper/cryptroot`
    - Mount the dm-crypt container with `mount /dev/mapper/cryptroot /mnt`
- Mount the boot partition
    - Create a mount point in our root file system with `mkdir /mnt/boot` 
    - Mount the boot partition with `mount /dev/sdXZ /mnt/boot
        - Where `/dev/sdXZ` is your boot partition

# Install Base
This section install the base package contents onto your new system. Complete the following actions:

- Select best mirrors
    - Edit the `/etc/pacman.d/mirrorlist` file on the Arch ISO USB
    - This file is a list of all pacman package mirror servers, sorted by speed when the Arch ISO was created
    - Reorganize it so the top 10 mirrors in your country are at the top despite what their score is
- Install base packages
    - With the command `pacstrap /mnt base base-devel`
        - If your boot partition already has a file named `vmlinuz-linux` at the root, remove this file before running the command
        - As pacstrap will attempt to replace this file
- Fstab
    - Generate an fstab file for the newly installed system with `genfstab -U /mnt >> /mnt/etc/fstab`

# System Prep
This section describes the actions needed to prep a system for independent boot:

- Chroot into your new system
    - With the command `arch-chroot /mnt`
    - Run all other commands from this section in this arch-chroot session
- Set timezone
    - With `ln -sf /usr/share/zoneinfo/Region/City /etc/localtime`
        - So for me its `ln -sf /usr/share/zoneinfo/America/New_York /etc/localtime` right now
    - Make sure the system clock is up to date with `hwclock --systohc`
- Locale setup
    - Edit the `/etc/locale.gen` file and uncomment the line that says `en_US.UTF-8 UTF-8`
    - Then run `locale-gen`
    - Then in `/etc/locale.conf` set `LANG=en_US.UTF-8`