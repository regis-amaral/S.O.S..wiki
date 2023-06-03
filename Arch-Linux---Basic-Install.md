### Configurar o teclado
```
loadkeys br-abtn2
```

### Conectar a um Wifi Oculto (notebook somente)
```
iwctl
station wlan0 connect-hidden NomeDaRede
```
ou
```
iwctl --passphrase SENHA station wlan0 connect-hidden NomeDaRede
```

### Atualizar a lista de pacotes
```
pacman -Syy
```

### Atualizar o relógio do sistema
```
timedatectl set-timezone "Europe/Amsterdam"
timedatectl
```

### Particionar o SSD

```
fdisk -l
fdisk /dev/nvme0n1
```

### Formatar o SSD
```
mkfs.btrfs -L sistema /dev/nvme0n1p1
```

### Montar o SSD

```
mount -o compress=zstd /dev/nvme0n1p1 /mnt/
```

### Install Essential Pack

```
pacstrap -K /mnt base linux linux-firmware vim nano
```

### FSTAB

```
genfstab -U /mnt >> /mnt/etc/fstab
```

### Chroot
```
arch-chroot /mnt
```

### Timezone

```
ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime
hwclock --systohc
```

### Location

Descomente alinha #pt_BR.UTF-8 no arquivo /etc/locale.gen

Em seguida execute os comandos:
```
locale-gen
echo LANG=pt_BR.UTF-8 > /etc/locale.conf
export LANG=pt_BR.UTF-8
```

### Configurar o nome da máquina
```
echo arch > /etc/hostname
```

### Hostfile
```
nano /etc/hosts
```
```
127.0.0.1	localhost
```

### Initramfs
```
mkinitcpio -P
```

### Root password
```
passwd
```

### GRUB
```
pacman -S grub
grub-install /dev/nvme0n1
grub-mkconfig -o /boot/grub/grub.cfg
```

### Adicionar usuário
```
pacman -S sudo
useradd -m regis
passwd regis
usermod -aG wheel,audio,video,storage regis
```
Execute ```EDITOR=nano visudo``` e descomente a linha #%wheel ALL=(ALL:ALL) ALL

### Desktop
```
pacman -S xorg networkmanager lxde lxdm nm-connection-editor network-manager-applet iwd
pacman -S xfce4-power-manager htop base-devel git wget pciutils usbutils 
systemctl enable NetworkManager
systemctl enable lxdm
```

### Finalizar
```
exit
umount /mnt
shutdown now
```

### Ajustes iniciais

```
timedatectl list-timezones
timedatectl set-timezone America/Sao_Paulo
sudo loadkeys br-abnt2
```

### Instalar o chrome
```
git clone https://aur.archlinux.org/google-chrome.git
cd google-chrome
makepkg -si
echo KEYMAP=br-abnt2 > /etc/vconsole.conf
localectl set-keymap --no-convert br-abnt2
```

### Ajustar o layout de teclado
```
echo "setxkbmap -model abnt2 -layout br" > ~/.xinitrc
```

### Login Automático
No arquivo /etc/lxdm/lxdm.conf descomentar e edite a linha do autologin para ```autologin=regis```

### Audio
```
sudo pacman -S pulseaudio pavucontrol dmidecode 
```