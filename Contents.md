# Contents

* [Disk-Preparation](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#disk-preparation)
* [Disable secure boot](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#disable-secure-boot)
* [Create Arch-ISO install media](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#create-arch-iso-install-media)
* [Boot into live environment](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#boot-live-environment)
  * [Change keyboard layout and connect to internet](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#change-keyboard-layout-and-connect-to-internet)
  * [Create partitions and filesystems](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#create-partitions-and-filesystems) 
  * [Encrypt data partition](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#encrypt-data-partition)
  * [Format partitions](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#format-partitions)
  * [Create subvolumes within device-mapper](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#create-subvolumes-within-device-mapper)
    * [Open encrpyted container and name it](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#open-encrpyted-container-and-name-it)
    * [Create subvolumes](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#create-subvolumes)
    * [Create mount-points and mount subvolumes](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#create-mount-points-and-mount-subvolumes)
  * [Install packages into root-subvolume](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#install-packages-into-root-subvolume)
  * [Follow steps on the Arch Linux Install Guide](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#follow-steps-on-the-arch-linux-install-guide)
  * [Modify mkinitcpio.conf for encryption](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#modify-mkinitcpioconf-for-encryption)

***

  * [Setup USB-key for decrypting data-partition](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#setup-usb-key-for-decrypting-data-partition)
    * [Create mount-point for the key and mount it](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#create-mount-point-for-the-key-and-mount-it)
    * [Create keyfile for cryptroot and write it onto stick](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#create-keyfile-for-cryptroot-and-write-it-onto-stick)
      * [Permit readability only to root](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#permit-readability-only-to-root)
    * [Add keyfile to a LUKS-keyslot](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#add-keyfile-to-a-luks-keyslot)

***

  * [Modify GRUB for encryption and to unlock cryptroot with keyfile](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#modify-grub-for-encryption-and-to-unlock-cryptroot-with-keyfile)
  * [Install GRUB-EFI-application to ESP](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#install-grub-efi-application-to-esp)
  * [Generate GRUB](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#generate-grub)
  * [Set root password](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#set-root-password)

***

* [Encrypted swap partition](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#encrypted-swap-partition)
  * [Hibernation or not?](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#hibernation-or-not)
  * [Create encrypted swap partition without hibernation or suspend-to-disk](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#create-encrypted-swap-partition-without-hibernation-or-suspend-to-disk)
    * [Recreate LABEL or UUID-placeholder](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#recreate-label-or-uuid-placeholder)
  * [Modify crypttab](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#modify-crypttab)
  * [Modify fstab for cryptswap](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#modify-fstab-for-cryptswap)

***

  * [Finally generate initramfs with modified mkinitcpio.conf](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#finally-generate-initramfs-with-modified-mkinitcpio.conf)
  * [Reboot system and boot from hard-disk](https://github.com/TheContortion1st/Arch-Linux-install-doc/wiki/Install-Doc#reboot-system-and-boot-from-hard-disk)


* Configuring Secure Boot

* Installing KDE Plasma, sddm, i3-gaps, picom, rofi, py3status


