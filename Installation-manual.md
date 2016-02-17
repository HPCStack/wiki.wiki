2. adding OpenStack
3. adding HPC Stack
4. running jobs


#Setting up HPC Stack

##Getting a managed hardware environment with MAAS 

In order to get HPCStack working we need to setup MAAS (Metal as a Service) environment. That environment will provide resources for running jobs. 

There are two main possibilities: installation on a hardware and a installation to virtual machines. For production usage better to choose first option but for testing or development kvm-based virtual installation will work fine. 

For hardware installation of MAAS, please refer to [MAAS Installation manual](https://maas.ubuntu.com/docs/install.html)

For kvm-based virtual installation please follow next steps
###KVM host
Become ‘root’ or user with libvirt group membership 
Install KVM and libvirt packages with

    apt-get install libvirt-bin libvirt0 qemu-kvm

###Networking
Add one more network to kvm, create xml file with this content (use different MAC and(or) bridge name if you wish)

    <network connections='2'>
      <name>pvtnet</name>
      <uuid>b5510e2d-ad32-494c-ac50-f3b806917417</uuid>
      <bridge name='virbr100' stp='on' delay='0'/>
      <mac address='52:54:00:8c:2b:e1'/>
    </network>

Define network and start it

    virsh net-define /path/to/net.xml
    virsh net-start pvtnet
    virsh net-autostart pvtnet

###MGMT/MAAS
Download mini.iso from Ubuntu 
 http://archive.ubuntu.com/ubuntu/dists/trusty-updates/main/installer-amd64/current/images/netboot/mini.iso

Start installation of mgmt node with command below, be sure to give enough disk space for mgmt node, as it will store MAAS images 

    virt-install -n mgmt -r 2048 --disk /var/lib/libvirt/images/mgmt.img,bus=virtio,size=15 -c images/mini.iso --network network=default,model=virtio --network network=pvtnet,model=virtio

Connect with VNC and install ‘Basic Server’ with all defaults. 

After installation complete, login into ‘mgmt’ node and start MAAS install sequence


   apt-get update
   apt-get upgrade
   apt-get install maas

After installation complete, configure initial MAAS admin password with:
maas-region-admin createadmin

Set secondary interface
/etc/network/interfaces
   auto eth1
   iface eth1 inet static
   address 172.16.1.1
   netmask 255.255.255.0

###Setup NAT

    iptables -t nat -A POSTROUTING -s 172.16.1.0/24 -d 0/0 -j MASQUERADE
    iptables-save
    sysctl net.ipv4.ip_forward=1

Login to MAAS web gui and configure base system
First, go to Cluster configuration and instruct MAAS to run DNS/DHCP for eth1 interface which is connected to ‘pvtnet’. Set DNS zone name

![](https://github.com/HPCStack/wiki/blob/master/image_0.png)

Then, go to Images and select at least one image - latest Ubuntu LTS in our case and Apply changes, let MAAS download it from network

![](https://github.com/HPCStack/wiki/blob/master/image_1.png)

Let’s prepare power control system for KVM+MAAS. Those guys require a way to control power state of cluster guests, as MAAS runs also in gues VM, ssh+qemu protocol will be used for this. To do so, create user ‘maas’ on host system, then give shell to user ‘maas’ on mgmt system become that user with su - maas and run ssk-keygen. Put generated id_rsa.pub to authorized_keys on host system in ‘maas’ homedir. Check that ‘maas’ user on mgmt node can ssh passwordless to host system (192.168.122.1 by default). 
VM Nodes
Here we will create nodes and commission them to MAAS. Let’s create first one, go to host system and run

    virt-install -n node1 -r 2048 --disk /var/lib/libvirt/images/node2.img,bus=virtio,size=4 --network --network=pvtnet,model=virtio --pxe --graphics vnc,listen=0.0.0.0 --noautoconsole  -v
    virsh stop node1
    virsh domiflist node1
    Interface  Type       Source     Model       MAC
    -------------------------------------------------------
    vnet2      network    pvtnet     rtl8139     52:54:00:86:18:27



Edit node with virsh edit node1 and ensure that boot order set correctly - network first:

    <boot dev='network'/>
    <boot dev='hd'/>

Grab MAC address and go to MAAS web console Nodes section. Press Add node there
![](https://github.com/HPCStack/wiki/blob/master/image_2.png) 
Fill all values noted. Power ID is libvirt node name and Power address is that ssh account we created in previous step. Press Add node.

If all is ok, MAAS will commission node and node will appear in Nodes section. To add more robust debugging for KVM, press gear icon on main MAAS page and scroll down to Global Kernel Parameters. Add there 


    console=ttyS0,115200
This will help to debug running MAAS nodes with virsh console <nodename>

Also in you press on node on main screen you will get some logs of operations. 

To add more nodes clone node1 with virt-clone -o node1 -n nodeN --auto-clone and go over Add node procedure

##JUJU
When you have at least one node controlled with MAAS it’s possible to run Juju orchestration, goto ‘mgmt’ node and install juju there with

    apt-get install juju juju-quickstart

To boostrap juju we need MAAS API key, on MAAS gui go to Preferences in pull-down menu under your username and in section MAAS keys copy or generate new and copy API key.

Create file ~/.juju/enviroments.yaml
with such content

    environments:
      maas:
        type: maas
        maas-server: 'http://localhost:80/MAAS'
        maas-oauth: 'paste-your-API-key-here'
        admin-secret: just-any-secret
        default-series: precise


run 

    juju bootstrap


during this process juju will acquire one node in MAAS and deploy it with own charm. You can monitor this process with querying juju status. Once bootstrapping done, check that juju status reports one node running. Deploy and expose juju-gui on that node with

    juju deploy juju-gui --to 0
    juju expose juju-gui

We adding --to here to instruct juju to use already acquired node. During deployment check juju status if you are interesting in details

### Docker and Flannel

It is possible to deploy docker-core bundle charms and get docker nodes. In this case, MAAS will provide resources, Juju orchestrate resources, install and give access to nodes running docker, Flannel works as a SDN and connect all docker instances on different hosts.

First, install bzr

    apt-get install bz

and checkout docker-core bundle with

    bzr branch lp:~lazypower/charms/bundles/docker-core/bundle

then run 

    juju quickstart bundle/bundles.yaml

After installation complete, you will be able to run docker, by default, you will get two dockerized nodes in cluster, check access them with 

    juju ssh docker/0 docker ps
You should see empty docker process list 

### Installing HPCStack software

HPCStack can be installed separately or by bundle. As we are in active development, better to install each piece separately. All components are charms, so installation is very simple. In order to use long running containers (LXC) with JUJU, there is good to have a DDNS patch for announcing LXC's to MAAS DNS, SLURM require hostnames and if you need to run for test on large scale, containers are good choice. Refer to <https://github.com/HPCStack/wiki/wiki/DynamicDNS-updates-support-by-MAAS>

SLURM used as base scheduler, install it to first node with:

     juju deploy cs:~speransky/trusty/slurm-llnl-1

Then add as more units you want. 
     juju add-unit slurm-llnl -n 10
*juju ssh* to any unit and check output of '''sinfo''' command, you should see something like this:


     ubuntu@node2:~$ sinfo
     PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
     allnodes*    up   infinite      11   idle node[2,7-10,19-23]

if all is ok, try to run something simple using *srun*:

     srun -N 2 hostname

Expect something like this:

     ubuntu@node2:~$ srun -N 2 hostname
     node2
     node7

Then install OpenMPI, again, it can be installed with charm. Both OpenMPI and SLURM can co-exist on one node, to installing OpenMPI you can use *--to* flag specifying to which node it can be installed. 

     juju deploy cs:~speransky/trusty/openmpi-0

To test OpenMPI run MPI hello_c program from test suite:

     ubuntu@node2:~$ srun -N 2 mpirun -np 2 hello_c 
     --------------------------------------------------------------------------
     Hello, World.  I am 1 of 2
     Hello, World.  I am 0 of 2
     --------------------------------------------------------------------------
     Hello, World.  I am 0 of 2
     Hello, World.  I am 1 of 2

There is one more charm - IOR - which is a classic HPC tool to measure filesystem benchmark. You can also install it and test shared filesystem(s) speed:

     https://jujucharms.com/u/speransky/ior/trusty/0





 