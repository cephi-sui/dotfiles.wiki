# Sunshine

> `/etc/pacman.conf`
```
[lizardbyte]
SigLevel = Optional
Server = https://github.com/LizardByte/pacman-repo/releases/latest/download
```

```shell
sudo pacman -Syu lizardbyte/sunshine
```

```shell
sudo setcap cap_sys_admin+p $(readlink -f $(which sunshine))
```

```shell
systemctl --user enable --now sunshine
```

```shell
sudo firewall-cmd --add-port --permanent 47984/tcp
sudo firewall-cmd --add-port --permanent 47989/tcp
sudo firewall-cmd --add-port --permanent 47990/tcp
sudo firewall-cmd --add-port --permanent 48010/tcp
sudo firewall-cmd --add-port --permanent 47998/udp
sudo firewall-cmd --add-port --permanent 47999/udp
sudo firewall-cmd --add-port --permanent 48000/udp
```