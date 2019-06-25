# Arch linux installation

## Installation
### Partitioning

* `fdisk -l`
* `cfdisk </dev/name>`

Choose **gpt** from the list and create the following partitions:    
* boot 4GB
* root (I use 100GB)
* home (I use the rest of my storage space [500GB])



## Enabling wi-fi

### NetworkManager

* `nmcli d`
* `nmcli r wifi on`
* `nmcli d wifi list`
* `nmcli d wifi connect <name> password <password>`