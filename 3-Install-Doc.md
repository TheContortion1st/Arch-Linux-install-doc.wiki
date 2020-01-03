# Install-doc

Enough from the clown, let's start doing. 

## Disk-Preparation

First of all we wipe the disk to erase all traces of any past data. 
There are a fair amount of ways and tools to do so, so I won't describe them here in detail. 

Lenovo has a tool within the security section of its UEFI to securely wipe the disk. 
More ways are described in the [Arch Wiki](https://wiki.archlinux.org/index.php/Dm-crypt/Drive_preparation). 

## Disable secure boot

Yeah sure, this documentation includes secure boot for linux and it is possible to keep secure boot enabled and sign the Archiso bootloader first, but it is way easier to simply disable secure boot for now, so do it. Later on I show how to sign your final bootloaders for secure boot. 

## Create the Arch-ISO install media

I prefer a USB-Key. If you come from Windows use [rufus](https://rufus.ie/) to copy the [Arch ISO](https://www.archlinux.org/download/) to your USB-Key, otherwise simply use dd. 
The Arch Wiki has a great how-to create your own [USB flash installation media](https://wiki.archlinux.org/index.php/USB_flash_installation_media). 

## Boot into live environment

After creating the stick, boot from it. This requires to turn off secure boot for most modern Laptops that have had Windows installed (which is the case for probably all Windows preinstalled machines). 

### Change keyboard layout and connect to internet
loadkeys de-latin1      # german keyboard layout ( "y" = "z" and "-" = "ß")
wifi-menu               # dialog for connecting to nearby wifi if ethernet is not an option

### Create partitions and filesystems

First of all, 99% of my doc comes from the [Arch Wiki](https://wiki.archlinux.org/) directly, thanks to it and especially the part [Encrypting an entire system](https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_an_entire_system#Btrfs_subvolumes_with_swap).

So let's start with creating the partitions.
I use fdisk to comfortably create my three needed partitions: efi, data and swap.
Since I have a nvme-ssd installed, the commands follow my own system specs.

`fdisk /dev/nvme0n1`      # commands within fdisk are found with `m`, it's quite intuitive

* create new gpt-partitiontable for UEFI-boot (`g`)
* 1st partition = EFI System, 550MiB (`n` > 'Enter' > 'Enter' > `+550M` > 'Enter' > `t` > `1`)
* 2nd partition = Linux filesystem, (Size of RAM + 2GB) for encrypted swap (`n` > 'Enter' > 'Enter' > `+16G` > 'Enter' > `t` > `19`)

**(NOTE:** `+16G` = (16GiB - 2GiB (for integrated Graphics on Lenovo ThinkPad E495)) + 2 GiB **)**
* 3rd partition = Linux filesystem, rest of space available (`n` > 'Enter' > 'Enter' > 'Enter' > 'Enter')
`p` to show the changes to the disk

If you feel comfortable with your job you can type `w` to write the changes to the disk.
**(NOTE: This will delete the old partition table and partitions, any old data is most likely lost.)** 

## Create Filesystems to our new fresh partitions

EFI has to be FAT32 and for our data-partition I use btrfs.

mkfs.fat -F32 -n EFI /dev/nvme0n1p1 (/dev/sda1 on non-nvme) # EFI system partition, must not be encrypted!
mkfs.btrfs -l btrfs_main /dev/nvme0n1p3 (/dev/sda3 on non-nvme) # encrypted Btrfs-partition homing root, home and .snapshots

## Encrypt the cryptroot partition; NOTE: GRUB only supports luks1 as of dec2019! The default for cryptsetup, using cryptsetup wit
hout type is already luks2
cryptsetup -v --type luks1 --cipher aes-xts-plain64 --key-size 256 --hash sha256 --iter-time 2000 --use-urandom --verify-passphras
e luksFormat /dev/nvme0n1p3
        # encrypt the 3rd partition with given parameters, note: for GRUB compatibility it must be type luks1, since GRUB does not
 support luks2 as of december 2019
        # you will be prompted twice for a password

##now open the encrypted partition and mount it to create the subvolumes:
cryptsetup open /dev/nvme0n1p3 cryptroot        # this opens the encrypted device; cryptroot is the device-mapper name, device wil
l further occur as /dev/mapper/cryptroot
        # you will be prompted for passphrase

mount /dev/mapper/cryptroot /mnt                # this will mount the decrypted device to /mnt

## create subvolumes on /mnt, at least root and home:
btrfs subvolume create /mnt/@                   # this will be the root-subvolume
btrfs subvolume create /mnt/@home               # this will be the home-subvolume
btrfs subvolume create /mnt/@snapshots          # guess what... this will contain our snapshots later

## create the mount-points and mount the subvolumes
mount -o compress=lzo,subvol=@ /dev/mapper/cryptroot /mnt
mkdir /mnt/home
mount -o compress=lzo,subvol=@home /dev/mapper/cryptroot /mnt/home
mkdir /mnt/.snapshots
mount -o compress=lzo,subvol=@home /dev/mapper/cryptroot /mnt/.snapshots

## now we can install our packages into root
pacstrap /mnt base base-devel efibootmgr grub-efi-x86_64 cryptsetup btrfs-progs bash-completion vim dkms git linux-headers mesa xf86-video-amdgpu dialog amd-ucode linux linux-firmware dosfstools netctl
        # these packages where chosen for my lenovo e495 and depend on the hardware and the overall setup

## modify mkinitcpio.conf for encryption
vim /etc/mkinitcpio.conf

        # examples will follow

## format USB-Stick for cryptkey
fdisk /dev/sdb
        # format as fat32 (you will need "dosfstools")
## create Filesystem 
mkfs.fat -F32 -n CRYPTUSB /dev/sdb1
## create mount-point and mount
mkdir /mnt/CRYPTUSB
mount /dev/sdb1 /mnt/CRYPTUSB

## create key for nvme0n1p3 and write it onto the stick
dd bs=512 count=4 if=/dev/random of=/mnt/CRYPTUSB/crypto_keyfile iflag=fullblock
## permit the readability only to root
chmod 600 /mnt/CRYPTUSB/crypto_keyfile
## add the Keyfile to the LUKS-Keys for nvme0n1p3
cryptsetup luksAddKey /dev/nvme0n1p3 /mnt/CRYPTUSB/crypto_keyfile

## modify GRUB to handle encrypted devices and unlock the cryptroot with given Keyfile
vim /etc/default/grub
        # example will follow

## install GRUB
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=arch_grub --recheck --debug
        # control for errors, this is one crucial step

## genreate the grub-menu-entries
grub-mkconfig -o /boot/grub/grub.cfg
        # control again for errors, as this is the next crucial step

## useful tool for handling pacman-mirrors: reflector, see examples

## set root-password
passwd

## configure encrypted swap, it will not support hibernation or suspend to disk in this scenario
## create a small partition on swappartition just for creating a persistent UUID and/or LABEL for the following swap, which will be recreated and reencrypted on every bootup
mkfs.ext2 -L cryptswap /dev/nvme0n1p2 1M        # note, the 1M indicates, that this partition is just 1MiB, leaving enough space for swap behind it

## if /dev/nvme0n1p2 was accidentally encrypted with LUKS, the LUKS-header has to be wiped first
head -c 1052672 /dev/urandom > /dev/nvme0n1p2
sync

## then recreate the small LABEL or UUID-placeholder

## uncomment line "swap" in /etc/crypttab
# place example of /etc/crypttab here

## modify the fstab for the new cryptswap
# place example of /etc/fstab here

## finally generate the initramfs with modified mkinitcpio.conf
mkinitcpio -p linux

        # look for errors as this is crucial