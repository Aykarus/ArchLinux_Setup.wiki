# Welcome to the ArchLinux_Setup wiki!

## HOW TO SETUP!
Here is a download link to the Arch iso file as well as the official installation guide
>[Download](https://www.archlinux.org/download/)

>[Official Guide](https://wiki.archlinux.org/index.php/installation_guide)

### Firstly you want to connect to the internet.
You can do this through a wired or wireless connection.

#### Wired.
1. Connect through Ethernet
2. Try to ping any site
3. Use `$dhcpcd` command if issues occur
4. Over all this should be a simple process

#### WIFI.
*note: for this i will be using wifi-menu
1. Install the dialog dependency using
`$sudo pacman -S dialog`
2. Run 
`$wifi-menu`

### Set Time
use `timedatectl set-ntp true`


### Partitions
For this you can use `fdisk` but I prefer to use `cfdisk` as it is a graphical way of partitioning your drives. partition your drives however you like but i will make one swap and one large drive for everything. 