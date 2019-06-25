# Arch linux installation

## Installation
### Partitioning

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

### Mounting root and home
* `mount <root> /mnt`
* `mkdir /mnt/home`
* `mount <home> /mnt/home` 
* `lsblk` to list mounting points

### Installation

* `pacstrap -i /mnt base base-devel`
* `genfstab -U -p /mnt >>/mnt/etc/fstab`
* `arch-chroot /mnt /bin/bash`
* `nano /etc/locale.gen` Find your language and uncomment
* `locale-gen`
* `ln -sf /usr/share/zoneinfo/Europe/London /etc/localtime`
* `hwclock --systohc --utc`
* `echo <pcName> > /etc/hostname`
* `nano /etc/hosts` here add `127.0.1.1 localhost.localdomain <pcName>`


## Enabling wi-fi

### NetworkManager

* `nmcli d`
* `nmcli r wifi on`
* `nmcli d wifi list`
* `nmcli d wifi connect <name> password <password>`