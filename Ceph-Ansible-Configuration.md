You are supposed to just launch the site.yml playbook associated with your inventory. 

To do so : 
copy your inventory.ini into the ceph-ansible folder and add at least a monitor and a grafana server as in the inventory.ini.sample present in the git. 
Then launch this command to start the installation of Ceph : 
`ansible-playbook -i inventory.ini site.yml`

For the moment the installation return an error code. We have created a issues on the Ceph-Ansible githup repository watch for any updates : 

https://github.com/ceph/ceph-ansible/issues/4916

As the Ceph installation didn't work, we kept going installing k3s. 