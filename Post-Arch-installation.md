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