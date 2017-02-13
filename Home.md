## Welcome to the arch-linux-startup wiki!


### Steps taken to setup Arch


* Set keyboard config 
```
    echo "KEYMAP=uk" >> /etc/vconsole.conf
```
* Turn off dhcp (just for VM)
```
    systemctl stop dhcpcd@<tab>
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
* Create the filesystem
```
    mkfs.ext4 /dev/sda
```
* Mount the filesystem
```
    mount /dev/sda
```
* Mount a boot system (not sure what this is)
```
    mkdir /mnt/boot
    mount /dev/sda /mnt/boot
```
* Install base packages
```
    pacstrap /mnt base
```