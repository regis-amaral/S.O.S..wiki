### Aplicações Desktop Básicas
```
pacman -S xorg networkmanager lxde lxdm nm-connection-editor network-manager-applet iwd
pacman -S xfce4-power-manager htop base-devel git wget pciutils usbutils 
systemctl enable NetworkManager
systemctl enable lxdm
```

### Instalar o Chrome
```
git clone https://aur.archlinux.org/google-chrome.git
cd google-chrome
makepkg -si
```

### Login Automático (opcional)

No arquivo /etc/lxdm/lxdm.conf descomentar e edite a linha para ```autologin=regis```

### Áudio
```
sudo pacman -S pulseaudio pavucontrol dmidecode 
```

### Fim

```
reboot
```