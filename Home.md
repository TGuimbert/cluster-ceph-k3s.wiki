Welcome to the cluster-ceph-k3s wiki!

We are a team of two working for a month on an university project (IMT Lille Douai in France).

The goal of this lab is to set a working environment with a cluster of Ceph and a cluster k3s using Ansible and IPv6. To do so, the university provided five Espressobin cards (single-board computers) with HDD and SSD to use as Ceph storage drive as well as small unmanaged switches. 

We decided to make a master-slave architecture, where we would choose a board to command the others. This master would also be the gateway between the IPv4 network of the university and the IPv6 network of our lab. To do so we installed a DHCPv6, a NAT64 and a DNS64 service. This installation is detailed on the wiki. 

Then we needed to do the basic configuration on the cards as they needed a little setup to be connected to the network and to update them.

We installed Ansible on the master. This board would configure the slaves to be used as a cluster of Ceph and k3s. This master would also be the central node of the clusters. 

Please note that all the configurations that we did is made to work on our equipment. We do not expect it to work in any other environment without some changes. 