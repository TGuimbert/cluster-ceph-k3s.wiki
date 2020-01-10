# Ansible installation 

1. Add the following line to /etc/apt/sources.list: 
`deb http://ppa.launchpad.net/ansible/ansible/ubuntu trusty main`
2. Then install Ansible using the following commands : 
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 93C4A3FD7BB9C367
sudo apt update
sudo apt install ansible
```
/!\ Warning : we used an another Internet connection than the University one because we couldn't reach the repository. 

# Create ansible user on master node 

Use the following commands : 
`useradd -m -s /bin/bash -g sudo ansible`

`passwd ansible` and type password by default we used `ansible` as first-setup script will push this password on the nodes. 

Add `ansible` to the sudoers using visudo, at the end of the document add 
`ansible ALL=(ALL) NOPASSWD: ALL`

# Using the first-setup.yml playbook
This playbook will : 
- add an ansible user on nodes 
- activate ssh connection (key logging)
- disable other ssh connections (root & password)
- Configure cluster network 
- apt update & upgrade

1. Connect on master as ansible user 
2. Clone this git
3. Install pip3 via apt and install python3 isc-dchp-leases module via pip3 install 
* Install pip3 with `sudo apt install python3-pip`

* Install a python module to read Dhcp leases : 
`pip3 install setuptools`
`pip3 install isc_dhcp_leases`
4. Execute the dynamic-inventory.py to create an inventory which contains all the nodes.  
5. Use `ssh-keygen` to generate ssh key for ansible user. 
6. Run the `first-setup.yml` playbook 
`ansible-playbook -i inventory.ini first-setup.yml --user root --ask-pass` 
/!\ Sometimes ansible is tricky and won't succeed to connect as root, so you may need to launch a ping command before to enable the ssh connection. Use this command for example :
`ansible -i inventory.ini all --user root --ask-pass -m ping`

 
