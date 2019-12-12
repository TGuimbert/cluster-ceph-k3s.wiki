This the description of the different steps to install and configure the Expressobin nodes.

# Installation of the armbian image

Armbian's Expressobin page : [https://www.armbian.com/espressobin/](https://www.armbian.com/espressobin/)  
Flash the Armbian Bionic iso file on the microSD card with BalenaEtcher.  
Flash the u-boot update on the board if needed as explained on the above page.  
On the first boot, :

* Change the root password.
* Change the MAC address written in `/boot/boot.cmd` to an unique other one (we used the address on the board's label).
* Launch the command commented at the end of this file to regenerate the `/boot/boot.scr`.
* Change the DHCP option in `/etc/systemd/network/10-br0.network` to `ipv6`.
* Reboot.

All this can be done with the following commands :

`mkimage -C none -A arm -T script -d /boot/boot.cmd /boot/boot.scr`

