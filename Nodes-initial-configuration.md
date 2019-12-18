This the description of the different steps to install and configure the Expressobin nodes.

# Installation of the armbian image

Armbian's Expressobin page : [https://www.armbian.com/espressobin/](https://www.armbian.com/espressobin/)  
Flash the Armbian Bionic iso file on the microSD card with BalenaEtcher.  
Flash the u-boot update on the board if needed as explained on the above page.  
On the first boot, :

* Connect with a micro-usb cable as a serial connection (speed 115200) 
* Change the root password.
* Change the MAC address written in `/boot/boot.cmd` to an unique other one (we used the address on the board's label).
* Launch the command commented at the end of this file to regenerate the `/boot/boot.scr`.
* Change the DHCP option in `/etc/systemd/network/10-br0.network` to `ipv6`.
* Reboot.

All this can be done with the following commands where [MAC ADDRESS] is the chosen MAC address for the node:

TO BE TESTED

```
sed -i 's/setenv ethaddr "F0:AD:4E:03:64:7F"/setenv ethaddr "[MAC ADDRESS]"/' /boot/boot.cmd
mkimage -C none -A arm -T script -d /boot/boot.cmd /boot/boot.scr
sed -i 's/DHCP=ipv4/DHCP=ipv6/' /etc/systemd/network/10-br0.network
reboot
```

# What Ansible will do

* Configure chrony
* Configure `ansible` user
* Update & upgrade 
* Configure ssh server
* Configure network
* Install & configure k3s and ceph

