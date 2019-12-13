* Configure IPv4 and IPv6 interfaces 
* Configure radv 
* Configure DHCPv6
* Configure NAT64
* Configure DNS64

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


