* MAC collision (hwaddress in interfaces)
* MAC collision during boot (change in /boot/boot.cmd and compilation)
* Internet access (no university network in the lab and unable to share connections with computers)
* Unable to update repositories (wrong time, no timezone and unable to get ntp working)
  * Unable to use NTP (manual change to update the packages)
* Radvd configuration (difference between DHCPv6 stateless and statefull)
* Tayga configuration
* Sometimes Vim has corrupted informations in his logs files to reset it use : `rm -f ~/.viminfo`
* /!\ If you start all the workers nodes at the same time and they are powered by the same electrical outlet as the master node could suffer low voltage and have SD card issue or Network issue