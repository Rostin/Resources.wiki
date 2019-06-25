# Arch linux installation

## Installation
### Partitioning

* `fdisk -l`
* `cfdisk </dev/name>`

Choose **gpt ** from the list and create the following partitions:    





## Enabling wi-fi

### NetworkManager

* `nmcli d`
* `nmcli r wifi on`
* `nmcli d wifi list`
* `nmcli d wifi connect <name> password <password>`