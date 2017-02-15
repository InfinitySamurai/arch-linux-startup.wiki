## Welcome to the arch-linux-startup wiki!


### Steps taken to setup Arch

#### Warning - file system shouldn't take up everything otherwise grub loader won't work
* run cfdisk to assign 4 partitions: 
   * root (for core files, 20G)
   * swap space (2XRam amount)
   * bootloader (1Mb)
   * Home filesystem (the rest)
* Set keyboard config 
```
    echo "KEYMAP=uk" >> /etc/vconsole.conf
```
* Check time and date is correct through internet
```
    timedatectl set-ntp true
    timedatectl status
```
* ALT: Update manually
```
    timedatectl set-timezone Australia/Melbourne
```
* List available partitions
```
    fdisk -l
```
* Create the filesystems
```
    mkfs.ext4 /dev/sda1
    mkfs.ext4 /dev/sda5
```
* Create swap space
```
    mkswap /dev/sda2
    swapon /dev/sda2
```
* Mount the filesystems
```
    mount /dev/sda1 /mnt
    mkdir /mnt/home
    mount /dev/sda5 /mnt/home
```
* Install base packages
```
    pacstrap /mnt base
```
* Do something, I don't know what this is (adds some information to the file system for mounting?) and verify
```
    genfstab -U /mnt >> /mnt/etc/fstab
    cat /mnt/etc/fstab
```
* Change to root of the newly created system
```
    arch-chroot /mnt
```
* Update new filesystems time
```
    ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
```
* Set hardware clock to the systems to clock
```
    hwclock --systohc
```
* Uncomment lines in `/etc/locale.gen` for en_US and en_AU for UTF-8
* Then generate the locales or something
```
    locale-gen
```
* Create a hostname
```
    echo "hostname" >> /etc/hostname
```
* Add hostname to hosts as well
```
    echo "127.0.0.1 <hostname>.localdomain localhost" >> /etc/hosts
```
* Set root password with passwd
* install grub package
* install intel-ucode
* set grub target and update config
```
    grub-install --target=i386-pc /dev/sda
    grub-mkconfig -o /boot/grub/grub.cfg
```
