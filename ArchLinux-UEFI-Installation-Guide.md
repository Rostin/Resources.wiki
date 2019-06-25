# Arch linux installation

## Partitioning

* `fdisk -l`
* `cfdisk </dev/name>`

Choose **gpt** from the list and create the following partitions:    
* boot 4GB
* root (I use 100GB)
* home (I use the rest of my storage space [500GB])

Next we need to format the newly created partitions, replace <> with storage space location    
* `fdisk -l`
* `mkfs.fat -F32 <boot>`
* `mkfs.ext4 <root>`
* `mkfs.ext4 <home>`

## Mounting root and home
* `mount <root> /mnt`
* `mkdir /mnt/home`
* `mount <home> /mnt/home` 
* `lsblk` to list mounting points

## Installation

* `pacstrap -i /mnt base base-devel`
* `genfstab -U -p /mnt >>/mnt/etc/fstab`
* `arch-chroot /mnt /bin/bash`
* `nano /etc/locale.gen` Find your language and uncomment
* `locale-gen`
* `ln -sf /usr/share/zoneinfo/Europe/London /etc/localtime`
* `hwclock --systohc --utc`
* `echo <pcName> > /etc/hostname`
* `nano /etc/hosts` here add `127.0.1.1 localhost.localdomain <pcName>`
* `127.0.1.1` can be replaced with static ip address
* `pacman -S networkmanager`
* `systemctl enable NetworkManager`
* `passwd` type your root password
* `pacman -S grub efibootmgr`
* `mkdir /boot/efi`
* `mount <efi?boot> /boot/efi`
* `lsblk` check mounting point
* `grub-install --target=x86_64-efi --bootloader-id=GRUB --efi-directory=/boot/efi`
* `grub-mkconfig -o /boot/grub/grub.cfg`
* `mkdir /boot/efi/EFI/BOOT`
* `cp /boot/efi/EFI/GRUB/grubx64.efi /boot/efi/EFI/BOOT/BOOTX64.EFI`
* `nano /boot/efi/startup.nsh` and add    
`bcf boot add 1 fs0:\EFI\GRUB\grubx64.efi "My GRUB bootloader"`    
`exit`     
* `exit`
* `umount -R /mnt`
* `reboot` and unplug installation drive
* Login with `root` and your root password
* `useradd -m -g users -G wheel -s /bin/bash <username>`
* `passwd <username>` and create password
* `EDITOR=nano visudo` and uncomment `%wheel ALL=(ALL) ALL`
* `exit`
* login as `<username>`
* `sudo pacman -S pulseaudio pulseaudio-alsa xorg xorg-xinit` choose option depending on GPU
* I choose to install plasma-desktop
* `echo "exec startkde" > ~/.xinitrc`
* `sudo pacman -S plasma-desktop`
* `sudo pacman -S konsole dolphin firefox kate`
* `sudo pacman -S sddm`
* `sudo systemctl enable sddm.service`
* `reboot`
* If sddm doesn't start, make sure to force dedicated GPU from BIOS.
* Sometimes Nvida might require a system sleep to give it time to load.

## Thing to do after installation

### Install LTS kernel

* Check current kernel with `umane -r`
* `sudo pacman -S linux-lts`
* `sudo grub-mkconfig -o /boot/grub/grub.cfg`
* Reboot and check which kernel is in use with `uname -r`
* `sudo pacman -Rs linux` to remove non-lts kernel

### Install Microcode

* `sudo pacman -S intel-ucode`
* `sudo grub-mkconfig -o /boot/grub/grub.cfg`
* For AMD processors install linux-firmware package.

### Disable GRUB delay

* Add the following to `/etc/default/grub`:
* `# achieve the fastest possible boot:`
* `GRUB_FORCE_HIDDEN_MENU="true"`
* Then put file 31_hold_shift to /etc/grub.d/.
* The file is available in the repository

* Make it executable, and regenerate the grub configuration:    
* `sudo chmod a+x /etc/grub.d/31_hold_shift`
* `sudo grub-mkconfig -o /boot/grub/grub.cfg`

### Install some key packages

* `sudo pacman -S adobe-source-sans-pro-fonts aspell-en enchant gst-libav gst-plugins-good icedtea-web jre8-openjdk languagetool libmythes mythes-en pkgstats ttf-anonymous-pro ttf-bitstream-vera ttf-dejavu ttf-droid ttf-gentium ttf-liberation ttf-ubuntu-font-family`
* `sudo pacman -S alsa-utils`
* `sudo alsamixer`
* `sudo pacman -S kmix` if you want a graphical interface to change sound level

### Set up firewall

* `sudo pacman -S ufw`
* `sudo ufw enable`
* `sudo ufw status verbose`
* `sudo systemctl enable ufw.service`
* Reboot and check status again

### Optimize pacman's database access speeds

* `sudo pacman-optimize`

###  Check for errors

* `sudo systemctl --failed`
* `sudo journalctl -p 3 -xb`




## Enabling wi-fi

### NetworkManager

* `nmcli d`
* `nmcli r wifi on`
* `nmcli d wifi list`
* `nmcli d wifi connect <name> password <password>`

## C++ Development environment

* `sudo pacman -S clang`
* `sudo pacman -S lldb`
* `sudo pacman -S g++`
* `sudo pacman -S gdb`
* `sudo pacman -S git`
* `sudo pacman -S cmake`

## Desktop Environments 

### xfce
* `"exec startxfce4"`
* `sudo pacman -S xfce4`

### gnome
* `"exec gnome-session"`
* `sudo pacman -S gnome`

### cinnamon
* `"exec cinnamon-session"`
* `sudo pacman -S cinnamon`

### mate
* `"exec mate-session"`
* `sudo pacman -S mate`

### unity
* `"exec unity"`
* Unity installation is tricky - see Arch Linux Wiki

### Budgie
* `"export XDG_CURRENT_DESKTOP=Budgie:GNOME"`
* `"exec budgie-desktop"`
* `sudo pacman -S budgie-desktop`

### openbox
* `"exec openbox-session"`
* `sudo pacman -S openbox`

### i3
* `"exec i3"`
* `sudo pacman -S i3`

### awesome
* `"exec awesome"`
* `sudo pacman -S awesome`

### deepin
* `"exec startdde"`
* `sudo pacman -S deepin`

### LXDE
* `"exec startlxde"`
* `sudo pacman -S lxde`
