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

`passwd ansible` and type password. 

# Create the first playbook
This playbook will : 
- add an ansible user on nodes 
- activate ssh connection (key logging)
- disable other ssh connections (root & password)
- (Configure network) 
- apt update & upgrade

1. Connect on master as ansible user 
2. Clone this git
3. Create an inventory which contains all the nodes.  
4. Use `ssh-keygen` to generate ssh key for ansible user. 
5. Run the `first-setup.yml` playbook 
`ansible-playbook -i inventory.ini first-setup.yml --user root --ask-pass` 
/!\ Sometimes ansible is tricky and won't succeed to connect as root, so you may need to launch a ping command before to enable the ssh connection. Use this command for example :
`ansible -i cluster-ceph-k3s/inventory.ini nodes --user root --ask-pass -m ping`

 
