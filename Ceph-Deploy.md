pip install ceph-deploy

* Add hostnames in /etc/hosts (optional)
* run ceph-deploy purge (follow old pst) 

```ceph-deploy purge master node1 node2 node3 node4 && ceph-deploy purgedata master node1 node2 node3 node4 && ceph-deploy forgetkeys && rm ceph.*``` 

* ceph-deploy new localhost
* ceph-deploy install localhost node1 node2 node3 node4
* ceph-deploy new master 
* ceph-deploy mon create-initial
* ceph-deploy admin master 
* ceph-deploy mgr create master

*make file system

* osd create 

