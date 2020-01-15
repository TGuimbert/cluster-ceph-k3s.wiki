* MAC collision (hwaddress in interfaces)
* MAC collision during boot (change in /boot/boot.cmd and compilation)
* Internet access (no university network in the lab and unable to share connections with computers)
* Unable to update repositories (wrong time, no timezone and unable to get ntp working)
  * Unable to use NTP (manual change to update the packages)
* Radvd configuration (difference between DHCPv6 stateless and statefull)
* Tayga configuration
* Sometimes Vim has corrupted informations in his logs files to reset it use : `rm -f ~/.viminfo`
* /!\ If you start all the workers nodes at the same time and they are powered by the same electrical outlet as the master node could suffer low voltage and have SD card issue or Network issue
* Issues of using an ipv6 network for Ceph and k3s configuration. The lack of information make the configuration of theses two applications very difficult. 
* Sometimes the networking service present on the armbian card would not restart well and failed, to work around it connect to the card using ssh and its Link-Local Address and restart the service using `systemctl restart networking`
* During this project our master SD card corrupted at least twice. So it's very important to make backups of the SD cards frequently. We used Win32 Disk imager while connected our SD card on a Windows computer. Then we could rewrite the card from the img backup. 
