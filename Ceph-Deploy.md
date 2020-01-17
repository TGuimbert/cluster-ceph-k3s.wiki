This page is sill in construction follow the guide on https://docs.ceph.com/docs/master/start/quick-ceph-deploy/

pip install ceph-deploy

* run ceph-deploy purge (follow old pst) 

```ceph-deploy purge master node1 node2 node3 node4 && ceph-deploy purgedata master node1 node2 node3 node4 && ceph-deploy forgetkeys && rm ceph.*``` 


modify ceph.conf to have good master ip and cluster network

* ceph-deploy install master node1 node2 node3 node4

* ceph-deploy new master

* ceph-deploy mon create-initial

* ceph-deploy gatherkeys master 



(
* ceph-deploy admin master 
* ceph-deploy mgr create master) 

install lvm2 via apt 

* ceph-deploy disk zap node1 /dev/sda  

* ceph-deploy osd create --data /dev/sda node1  

