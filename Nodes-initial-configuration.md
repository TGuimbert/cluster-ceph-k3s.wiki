This the description of the different steps to install and configure the Expressobin nodes.

On the first boot, :

* Connect with a micro-usb cable as a serial connection (speed 115200) 

# Installation of the armbian image

Armbian's Expressobin page : [https://www.armbian.com/espressobin/](https://www.armbian.com/espressobin/)  
Flash the Armbian Bionic iso file on the microSD card with BalenaEtcher.  
Flash the u-boot update on the board if needed as explained on the above page and the command : 
```
bubt flash-image-ddr3-1g-2cs-1000_800.bin spi usb
env default -a
setenv fdt_addr 0x6000000
setenv kernel_addr 0x7000000
setenv loadaddr 0x8000000
setenv initrd_size 0x2000000
setenv initrd_addr 0x1100000
setenv scriptaddr 0x6d00000
setenv initrd_image uInitrd
setenv image_name Image
setenv boot_targets 'usb sata mmc1 mmc0'
setenv boot_prefixes '/ /boot/'
setenv bootcmd_mmc0 'setenv devnum 0; setenv boot_interface mmc; run scan_dev_for_boot;'
setenv bootcmd_mmc1 'setenv devnum 1; setenv boot_interface mmc; run scan_dev_for_boot;'
setenv bootcmd_sata 'setenv devnum 0; scsi scan; scsi dev 0; setenv boot_interface scsi; run scan_dev_for_boot;'
setenv bootcmd_usb 'setenv devnum 0; usb start;setenv boot_interface usb; run scan_dev_for_boot;'
setenv bootcmd 'for target in ${boot_targets}; do run bootcmd_${target}; done'
setenv scan_dev_for_boot 'for prefix in ${boot_prefixes}; do echo ${prefix};run boot_a_script; done'
setenv boot_a_script 'ext4load ${boot_interface} ${devnum}:1 ${scriptaddr} ${prefix}boot.scr;source ${scriptaddr};'
saveenv
# Including this line to make sure saveenv is executed.
```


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
sed -i 's/Bridge=br0//' /etc/systemd/network/10-lan0.network
sed -i 's/Bridge=br0//' /etc/systemd/network/10-lan1.network
sed -i 's/Bridge=br0//' /etc/systemd/network/10-wan.network
rm /etc/systemd/network/10-br0.network
rm /etc/systemd/network/10-br0.netdev
echo -e "auto lan0\niface lan0 inet6 dhcp" >> /etc/network/interfaces
systemctl disable systemd-networkd-wait-online.service 
reboot
```

# What Ansible will do

* Configure chrony
* Configure `ansible` user
* Update & upgrade 
* Configure ssh server
* Configure network
* Install & configure k3s and ceph

