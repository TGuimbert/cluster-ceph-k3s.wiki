* Configure IPv4 and IPv6 interfaces 
* Configure radv 
* Configure DHCPv6
* Configure NAT64
* Configure DNS64

# Device installation

1. Flash the armbian iso on the micro SD card using BalenaEtcher.
2. Boot the Expressobin with the micro SD card.
3. Update the configuration to change the MAC address (see the configuration of the nodes).
4. Remove the Ethernet ports from the bridge br0 in the `/etc/systemd/network/` files, configure the wan interface to use a static IPv4 and configure the lan0 interface to use a static IPv6 address.
  * Delete the `Bridge` line in the `/etc/systemd/network/10-*.network` files.
  * Add `auto wan inet dhcp` at the end of the `/etc/network/interfaces` file.
6. Disable the NTP synchronization with the command `timedatectl set-ntp false` then change the date and time manually with the command `date`
7. Update and upgrade
8. Install `ntpdate radv isc-dhcpserver`
9. Create the systemd service master-setup that add the DNS servers to the `/etc/resolv.conf` and launch an `ntpdate`.
10. Configure `/etc/radvd.conf`.
11. Enable and start `radvd`
12. Configure `/etc/dhcp/dhcpd6.conf`
13. Disable and stop `isc-dhcp-server` 
14. Enable and start `isc-dhcp-server6`





# Ansible steps

* Playbook that use the root account to configure a new user : `ansible`
  * Connect with the root account
  * Add user `ansible` with home directory and included in the group `sudo`
  * Set the password for the user `ansible`
* Use ssh-copy-id to enable public key authentication
* Playbook that use the `ansible` account:
  * Disable root and password authentication on ssh (sshd_config)
  * Update and upgrade apt
  * Install ceph and k3s

Multiple playbooks? (General configuration, Ceph and k3s)


