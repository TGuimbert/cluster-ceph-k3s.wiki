* Configure IPv4 and IPv6 interfaces 
* Configure radv 
* Configure DHCPv6
* Configure NAT64
* Configure DNS64

# Device installation

1. Flash the armbian iso on the micro SD card using BalenaEtcher.
2. Boot the Expressobin with the micro SD card.
3. Update the configuration to change the MAC address
4. Remove the Ethernet ports from the bridge br0 in the `/etc/systemd/networkd/` files.
5. Configure the wan interface to use a static IPv4
6. Change the date and time manually with the command `date`
7. Update and upgrade
8. Configure the lan0 interface with a static IPv6
9. 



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


