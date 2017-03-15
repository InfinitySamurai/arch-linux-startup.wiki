## Things to do after base Arch is installed

### Get networking working
* find interface names
```
    ip addr show
```
* turn on the correct one 
```
    ip link set enp6s0 up
```
* turn on and enable for startup the networking demons
```
    systemctl start systemd-networkd.system
    systemctl start systemd-resolved.system
    systemctl enable systemd-networkd.system
    systemctl enable systemd-resolved.system
```
* create/edit /etc/systemd/networkd/50-wires.network
```
    [Match]
    Name=enp6s0
    [Network]
    Address=192.168.1.2
    Gateway=192.168.1.1
```
* Update mirrors to be better sorted
```
    cp /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.backup
    rankmirrors -n 10 /etc/pacman.d/mirrorlist.backup > /etc/pacman.d/mirrorlist
```
* install video drivers
```
    sudo pacman -S nvidia
```
* install gnome and xorg-server
```
    sudo pacman -S xorg-server gnome
```
* create new user
```
    useradd -m russell
    passwd russell
```
* configure nvidia
```
    sudo nvidia-xconfig
```
* enable the gdm service for gnome
```
    systemctl enable gdm.service
```

* Install yaourt
```
git clone https://aur.archlinux.org/package-query.git
cd package-query
makepkg -si
cd ..
git clone https://aur.archlinux.org/yaourt.git
cd yaourt
makepkg -si
```