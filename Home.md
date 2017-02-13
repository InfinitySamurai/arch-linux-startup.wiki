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
```
* ALT: Update manually
```
    timedatectl set-timezone Australia/Melbourne
```