2. adding OpenStack
3. adding HPC Stack
4. running jobs


# Setting up HPC Stack

## Getting a managed hardware environment with MAAS

In order to get HPCStack working we need to setup MAAS (Metal as a Service) environment. That environment will provide resources for running jobs.

There are two main possibilities: installation on a hardware and a installation to virtual machines. For production usage better to choose first option but for testing or development kvm-based virtual installation will work fine.

For hardware installation of MAAS, please refer to [MAAS Installation manual](https://maas.ubuntu.com/docs/install.html)

For kvm-based virtual installation please follow next steps
### KVM host
Become ‘root’ or user with libvirt group membership
Install KVM and libvirt packages with

    apt-get install libvirt-bin libvirt0 qemu-kvm

### Networking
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

### MGMT/MAAS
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

### Setup NAT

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

## JUJU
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

### Installing OpenStack

### Create "management" VMs to deploy openstack components

Create mgmt0 VM:

* 2048 MB RAM

* 32GB of disk (6G SSD + 32G HDD - lvmcache)

* 1 cpu core

and add it into MAAS cluster: ./add_new_node.sh mgmt0

    + maas yu nodes new architecture=amd64/generic mac_addresses=52:54:00:20:21:20 autodetect_nodegroup=True hostname=mgmt0.
    maas power_type=virsh power_parameters={"power_address": "qemu+tls://hackmac.home/system", "power_pass": "", "power_id":
     "mgmt0"}
    Success.
    Machine-readable output follows:
    {
        "ip_addresses": [],
        "cpu_count": 0,
        "power_type": "virsh",
        "tag_names": [],
        "swap_size": null,
        "owner": null,
        "macaddress_set": [
            {
                "resource_uri": "/MAAS/api/1.0/nodes/node-73620f8c-8acc-11e5-abf2-52540056851a/macs/52%3A54%3A00%3A20%3A21%3A20/",
                "mac_address": "52:54:00:20:21:20"
            }
        ],
        "zone": {
            "resource_uri": "/MAAS/api/1.0/zones/default/",
            "name": "default",
            "description": ""
        },
        "hostname": "mgmt0.maas",
        "storage": 0,
        "system_id": "node-73620f8c-8acc-11e5-abf2-52540056851a",
        "boot_type": "fastpath",
        "memory": 0,
        "disable_ipv4": false,
        "status": 1,
        "power_state": "unknown",
            "routers": null,
            "pxe_mac": null,
            "netboot": true,
            "osystem": "",
            "substatus": 1,
            "architecture": "amd64/generic",
            "distro_series": "",
            "resource_uri": "/MAAS/api/1.0/nodes/node-73620f8c-8acc-11e5-abf2-52540056851a/"
        }



### Deploy  openldap-server and keystone components

Deploy "openldap-server" charm into the same node - mgmt0

    # juju deploy local:openldap-server  --repository=/var/lib/charms --to lxc:0
    WARNING making "/var/lib/charms/wily/openldap-server-charm/hooks/ldapdb-relation-joined" executable in charm
    Added charm "local:wily/openldap-server-0" to the environment.




Now, deploy openldap-server and keystone into the mgmt0 node but separate containers:

    # export JUJU_REPOSITORY=/var/lib/charms
    # juju deploy local:openldap-server --to lxc:0
    Added charm "local:trusty/openldap-server-0" to the environment.

    # juju deploy local:keystone --config ~/.juju/openstack-config.yaml --to lxc:0
    Added charm "local:trusty/keystone-0" to the environment.


Need to solve LXC container resolving issues here

    # maas yu ipaddresses reserve hostname=ldap0 requested_address=172.16.1.37
    172.16.1.37 is inside the dynamic range 172.16.1.10 to 172.16.1.99



Create mgmt1 VM for MySQL, RMQ, openstack-dashboard:

* 2048 MB RAM

* 32GB of disk (6G SSD + 32G HDD - lvmcache)

* 1 cpu core

and add it into MAAS cluster: ./add_new_node.sh mgmt1

Add the new node into Juju db:

    # juju add-machine mgmt1.maas
    created machine 2


### Deploy MySQL into LXC container on node "2" (mgmt1.maas)

    # juju deploy local:mysql --to lxc:2
    Added charm "local:trusty/mysql-326" to the environment.

Add relation mysql-keystone:

    # juju add-relation keystone mysql


### Deploy RabbitMQ into LXC container on node "2" (mgmt1.maas)

    # juju deploy local:rabbitmq-server --to lxc:2
    Added charm "local:trusty/rabbitmq-server-150" to the environment.


### Deploy 3 instances of Ceph

    # juju deploy --config ~/.juju/openstack-config.yaml --constraints 'tags=ceph' ceph -n 3
    Added charm "cs:trusty/ceph-42" to the environment.


### Deploy Nova Cloud Controller

    # juju deploy local:nova-cloud-controller -v --to lxc:0
    Added charm "local:trusty/nova-cloud-controller-501" to the environment.


where openstack-config.yaml is:

    nova-cloud-controller:
      network-manager: 'Neutron'
      quantum-security-groups: 'yes'
      neutron-external-network: Public_Network


and status of Nova Cloud Controller:

    # juju status nova-cloud-controller
    ...
    services:
      nova-cloud-controller:
        charm: local:trusty/nova-cloud-controller-501
        exposed: false
        service-status:
          current: blocked
          message: 'Missing relations: messaging, image, compute, identity, database'
          since: 15 Nov 2015 21:20:34+02:00
        relations:
          cluster:
          - nova-cloud-controller
        units:
          nova-cloud-controller/0:
            workload-status:
              current: blocked
              message: 'Missing relations: messaging, image, compute, identity, database'
              since: 15 Nov 2015 21:20:34+02:00
            agent-status:
              current: idle
              since: 15 Nov 2015 21:35:38+02:00
              version: 1.25.0
            agent-state: started
            agent-version: 1.25.0
            machine: 0/lxc/3
            open-ports:
            - 3333/tcp
            - 8773/tcp
            - 8774/tcp
            public-address: 172.16.1.43

Attach components to Nova Cloud Controller:

    # juju add-relation nova-cloud-controller mysql
    # juju add-relation nova-cloud-controller rabbitmq-server
    # juju add-relation nova-cloud-controller keystone


### Setting security lists
    # nova secgroup-create all_tcp "ALL TCP"
    # nova secgroup-list
    +--------------------------------------+---------+-------------+
    | Id                                   | Name    | Description |
    +--------------------------------------+---------+-------------+
    | ce9bd1cd-0609-4eba-be8b-53cfd4571cbd | all_tcp | ALL TCP     |
    | 8e86f2b9-5e86-4b26-bd8d-5cd069373c2b | default | default     |
    +--------------------------------------+---------+-------------+

    # nova secgroup-add-rule all_tcp tcp 1 65535 0.0.0.0/0
    ERROR: 404-{u'NeutronError': {u'message': u'Security group ce9bd1cd-0609-4eba-be8b-53cfd4571cbd does not exist', u'type': u'SecurityGroupNotFound', u'detail': u''}} (HTTP 404) (Request-ID: req-dcb0ea23-f41b-4348-8dc9-cb06fa96830e)


If you see errors as above - correct db

    # mysql -u neutron --password=$(cat /var/lib/mysql/mysql-neutron.passwd) neutron
    ERROR 1045 (28000): Access denied for user 'neutron'@'localhost' (using password: YES)

    mysql> grant all on neutron.* to neutron@`%` identified by 'PASSWORDHERE';
    Query OK, 0 rows affected (0.07 sec)

    mysql> flush privileges;
    Query OK, 0 rows affected (0.06 sec)


### Next, depoy Glance

    # juju deploy local:glance --config ~/.juju/openstack-config.yaml --to=lxc:0
    # juju add-relation glance ceph


need to add the link glance-keystone

### Deploy OpenStack Dashboard (Horizon)

    # juju deploy local:openstack-dashboard --to lxc:2
    Added charm "local:trusty/openstack-dashboard-34" to the environment.

    # juju add-relation openstack-dashboard keystone</td>


### Deploy neutron-api

Ok, it’s time to deploy neutron-api into the same container as nova-cloud-controller:

    # juju deploy neutron-api --to 0/lxc/3
    Added charm "cs:trusty/neutron-api-21" to the environment.

    # juju add-relation  neutron-api rabbitmq-server

    # juju add-relation  neutron-api mysql

    # juju add-relation  neutron-api keystone

Check neutron CLI

    root@nova-cloud-controller/0:~# . nova.rc
    root@nova-cloud-controller/0:~# neutron agent-list
    +--------------------------------------+--------------------+-------+-------+----------------+
    | id                                   | agent_type         | host  | alive | admin_state_up |
    +--------------------------------------+--------------------+-------+-------+----------------+
    | 72945348-c0c1-4186-8f1b-a59a2b7e39f4 | Open vSwitch agent | nova0 | :-)   | True           |
    | b5153123-71bb-4e77-8d14-ab51931df9ce | Open vSwitch agent | nova1 | :-)   | True           |
    +--------------------------------------+--------------------+-------+-------+----------------+


### Deploy  Nova Compute

    # juju deploy --config ~/.juju/openstack-config.yaml  --constraints "tags=compute" nova-compute -n 2


    # juju add-relation nova-compute mysql
    # juju add-relation nova-compute glance
    # juju add-relation nova-compute rabbitmq-server
    # juju add-relation nova-compute nova-cloud-controller</td>

    # juju set nova-compute virt-type=lxc
    # juju set nova-compute libvirt-image-backend=rbd


### Deploy Neutron-OpenVSwitch

    # juju deploy local:neutron-openvswitch
    # juju add-relation neutron-openvswitch neutron-api


### Enabled embedded virtualization if you deploying to KVM-based cluster

    [http://kashyapc.com/2012/01/14/nested-virtualization-with-kvm-intel/](http://kashyapc.com/2012/01/14/nested-virtualization-with-kvm-intel/)

    # virsh  capabilities | virsh cpu-baseline /dev/stdin

    <cpu mode='custom' match='exact'>
      <model fallback='forbid'>SandyBridge</model>
      <vendor>Intel</vendor>
      <feature policy='require' name='invtsc'/>
      <feature policy='require' name='erms'/>
      <feature policy='require' name='smep'/>
      <feature policy='require' name='fsgsbase'/>
      <feature policy='require' name='rdrand'/>
      <feature policy='require' name='f16c'/>
      <feature policy='require' name='osxsave'/>
      <feature policy='require' name='pcid'/>
      <feature policy='require' name='pdcm'/>
      <feature policy='require' name='xtpr'/>
      <feature policy='require' name='tm2'/>
      <feature policy='require' name='est'/>
      <feature policy='require' name='smx'/>
      <feature policy='require' name='vmx'/>
      <feature policy='require' name='ds_cpl'/>
      <feature policy='require' name='monitor'/>
      <feature policy='require' name='dtes64'/>
      <feature policy='require' name='pbe'/>
      <feature policy='require' name='tm'/>
      <feature policy='require' name='ht'/>
      <feature policy='require' name='ss'/>
      <feature policy='require' name='acpi'/>
      <feature policy='require' name='ds'/>
      <feature policy='require' name='vme'/>
    </cpu>



    root@nova0:~# kvm-ok
    INFO: /dev/kvm exists
    KVM acceleration can be used


### Neutron issues

    <(neutron) net-create net192_168
    Created a new network:
    +---------------------------+--------------------------------------+
    | Field                     | Value                                |
    +---------------------------+--------------------------------------+
    | admin_state_up            | True                                 |
    | id                        | 958f4ad8-96fd-4e65-9d11-a89a61b78fef |
    | name                      | net192_168                           |
    | provider:network_type     | gre                                  |
    | provider:physical_network |                                      |
    | provider:segmentation_id  | 1                                    |
    | shared                    | False                                |
    | status                    | ACTIVE                               |
    | subnets                   |                                      |
    | tenant_id                 | 5e922435539c4999ad459bd939d27f71     |
    +---------------------------+--------------------------------------+

    (neutron) subnet-create --tenant-id 5e922435539c4999ad459bd939d27f71 --allocation-pool start=192.168.122.10,end=192.168.122.29 --no-gateway net192_168 192.168.122.0/24
    Network 958f4ad8-96fd-4e65-9d11-a89a61b78fef could not be found

    (neutron) net-list
    +--------------------------------------+------------+---------+
    | id                                   | name       | subnets |
    +--------------------------------------+------------+---------+
    | 958f4ad8-96fd-4e65-9d11-a89a61b78fef | net192_168 |         |
    +--------------------------------------+------------+---------+
    (neutron) subnet-create --tenant-id 5e922435539c4999ad459bd939d27f71 --allocation-pool start=192.168.122.10,end=192.168.122.29 --no-gateway net192_168 192.168.122.0/24
    Network 958f4ad8-96fd-4e65-9d11-a89a61b78fef could not be found



Well, after the fixing "neutron-api" - “mysql” and “neutron-api” - “nova-cloud-controller” links and fixing haproxy configuration issues on the shared LXC node, it possible to get Neutron CLI working:

    (neutron) subnet-create --tenant-id 5e922435539c4999ad459bd939d27f71 --allocation-pool start=192.168.122.10,end=192.168.122.29 --no-gateway net192_168 192.168.122.0/24
    Created a new subnet:
    +------------------+------------------------------------------------------+
    | Field            | Value                                                |
    +------------------+------------------------------------------------------+
    | allocation_pools | {"start": "192.168.122.10", "end": "192.168.122.29"} |
    | cidr             | 192.168.122.0/24                                     |
    | dns_nameservers  |                                                      |
    | enable_dhcp      | True                                                 |
    | gateway_ip       |                                                      |
    | host_routes      |                                                      |
    | id               | 8e2783c5-8cf9-4de8-bd7a-4323674e8916                 |
    | ip_version       | 4                                                    |
    | name             |                                                      |
    | network_id       | 15bd64b1-e56d-419c-8e18-fbb06cae515a                 |
    | tenant_id        | 5e922435539c4999ad459bd939d27f71                     |
    +------------------+------------------------------------------------------+


Enable Security Group management by Neutron

  # juju set neutron-api neutron-security-groups=true


And now, check first computing instance running

    <oot@nova1:~# virsh list --all
     Id    Name                           State
    ----------------------------------------------------
     2     instance-00000001              running


Instance console log:

![image alt text](image_0.png)

### Configure external network for compute nodes

http://docs.openstack.org/icehouse/install-guide/install/apt/content/neutron_initial-external-network.html

1. Create ext-net

<table>
  <tr>
    <td>neutron net-create ext-net --shared --router:external=True</td>
  </tr>
</table>


Created a new network:

+---------------------------+--------------------------------------+

| Field                     | Value                                |

+---------------------------+--------------------------------------+

| admin_state_up            | True                                 |

| id                        | 4fc8ae8b-c534-4e8c-9cfd-20726925542c |

| name                      | ext-net                              |

| provider:network_type     | gre                                  |

| provider:physical_network |                                      |

| provider:segmentation_id  | 2                                    |

| router:external           | True                                 |

| shared                    | True                                 |

| status                    | ACTIVE                               |

| subnets                   |                                      |

| tenant_id                 | 5e922435539c4999ad459bd939d27f71     |

+---------------------------+--------------------------------------+

2. Create sub-net which matches

<table>
  <tr>
    <td>neutron subnet-create ext-net --name ext-subnet \
  --allocation-pool start=192.168.2.60,end=192.168.2.89 \
  --disable-dhcp --gateway 192.168.2.1 192.168.2.0/24</td>
  </tr>
</table>


Created a new subnet:

+------------------+--------------------------------------------------+

| Field            | Value                                            |

+------------------+--------------------------------------------------+

| allocation_pools | {"start": "192.168.2.60", "end": "192.168.2.89"} |

| cidr             | 192.168.2.0/24                                   |

| dns_nameservers  |                                                  |

| enable_dhcp      | False                                            |

| gateway_ip       | 192.168.2.1                                      |

| host_routes      |                                                  |

| id               | 99e41051-a137-4776-9e7c-6000627fb75b             |

| ip_version       | 4                                                |

| name             | ext-subnet                                       |

| network_id       | 4fc8ae8b-c534-4e8c-9cfd-20726925542c             |

| tenant_id        | 5e922435539c4999ad459bd939d27f71                 |

+------------------+--------------------------------------------------+

Something wrong with integration of Neutron-API(server) with O-S infrastructure:

<table>
  <tr>
    <td>2015-11-21 12:08:14.821 21878 ERROR neutron.api.rpc.agentnotifiers.dhcp_rpc_agent_api [req-66e71f1b-ad6f-4cb3-80df-f25f2c048c02 None] Will not send event network_update_end for network 4fc8ae8b-c534-4e8c-9cfd-20726925542c: no agent available. Payload: {'network': {'status': u'ACTIVE', 'subnets': [u'99e41051-a137-4776-9e7c-6000627fb75b'], 'name': u'ext-net', 'provider:physical_network': None, 'admin_state_up': True, 'tenant_id': u'5e922435539c4999ad459bd939d27f71', 'provider:network_type': u'gre', 'router:external': True, 'shared': True, 'id': u'4fc8ae8b-c534-4e8c-9cfd-20726925542c', 'provider:segmentation_id': 2L}}
2015-11-21 12:13:11.356 21879 WARNING neutron.scheduler.l3_agent_scheduler [req-dc548a3c-ae4d-4789-87e0-8b4d439fbd85 None] No active L3 agents
2015-11-21 12:36:01.721 21879 WARNING neutron.scheduler.l3_agent_scheduler [req-c3c9289f-6717-4446-99c0-44178f911a17 None] No active L3 agents
2015-11-21 12:59:08.803 21878 WARNING keystoneclient.middleware.auth_token [-] Authorization failed for token
2015-11-21 12:59:08.804 21878 WARNING keystoneclient.middleware.auth_token [-] Authorization failed for token</td>
  </tr>
</table>


Well, it seems Quantum/Neutron Gateway is missed.

### Deploy [was: Quantum] Neutron Gateway

[https://jujucharms.com/quantum-gateway/trusty/10](https://jujucharms.com/quantum-gateway/trusty/10)

<table>
  <tr>
    <td># juju deploy quantum-gateway --to=lxc:0
# juju add-relation quantum-gateway mysql
# juju add-relation quantum-gateway rabbitmq-server
# juju add-relation quantum-gateway nova-cloud-controller</td>
  </tr>
</table>


Deployment of "quantum-gateway" failed:

<table>
  <tr>
    <td>services:
  quantum-gateway:
    charm: cs:trusty/quantum-gateway-18
    exposed: false
    service-status:
      current: blocked
      message: Charm has reached end-of-life. Please use neutron-gateway charm.
      since: 24 Nov 2015 20:35:56+02:00</td>
  </tr>
</table>


Let’s try to deploy Neutron Gateway instead

<table>
  <tr>
    <td># juju deploy neutron-gateway --to=lxc:0
Added charm "cs:trusty/neutron-gateway-7" to the environment.

# juju add-relation neutron-gateway mysql

# juju add-relation neutron-gateway rabbitmq-server
ERROR ambiguous relation: "neutron-gateway rabbitmq-server" could refer to "neutron-gateway:amqp rabbitmq-server:amqp"; "neutron-gateway:amqp-nova rabbitmq-server:amqp"

# juju add-relation neutron-gateway:amqp rabbitmq-server:amqp

# juju add-relation neutron-gateway nova-cloud-controller</td>
  </tr>
</table>


Set external (network) port:

<table>
  <tr>
    <td># juju set neutron-gateway ext-port=br-ex</td>
  </tr>
</table>


Well. Need to install Neutron Gateway on the dedicated MAAS node with "private" (eth0) and “public” (eth1) interfaces. Private -- private for MAAS.

<table>
  <tr>
    <td># juju add-machine --constraints="tags=neutron"
created machine 12

# juju ssh 12
# ovs-vsctl add-br br-ex
# ovs-vsctl add-port br-ex eth1
# ovs-vsctl show</td>
  </tr>
</table>


Add following block into the /etc/network/interfaces

<table>
  <tr>
    <td>auto eth1
iface eth1 inet manual
  up ifconfig $IFACE 0.0.0.0 up
  down ifconfig $IFACE down

# The OVS bridge interface
auto br-ex
iface br-ex inet static
  address 192.168.2.24
  network 192.168.2.0
  netmask 255.255.255.0
  broadcast 192.168.1.255
  gateway 192.168.2.1
  dns-search maas home
  dns-nameservers 172.16.1.253 192.168.1.2
</td>
  </tr>
</table>


## Redeploy Neutron-Gateway

<table>
  <tr>
    <td># juju add-machine --constraints="tags=neutron"
created machine 12

# juju deploy neutron-gateway --to=12

# juju add-relation neutron-gateway:amqp rabbitmq-server:amqp
# juju add-relation neutron-gateway mysql
# juju add-relation neutron-gateway nova-cloud-controller
# juju add-relation neutron-gateway neutron-api

# juju set neutron-gateway ext-port=br-ex</td>
  </tr>
</table>


Juju / neutron-gateway charm failed to configure br-ex interface:

<table>
  <tr>
    <td>2015-11-24 23:55:07 INFO juju-log Creating bridge br-ex
2015-11-24 23:55:07 INFO juju-log Adding port br-ex to bridge br-ex
2015-11-24 23:55:07 INFO config-changed ovs-vsctl: cannot create a port named br-ex because a bridge named br-ex already exists
2015-11-24 23:55:07 INFO config-changed Traceback (most recent call last):
2015-11-24 23:55:07 INFO config-changed   File "/var/lib/juju/agents/unit-neutron-gateway-1/charm/hooks/config-changed", line 358, in <module>
2015-11-24 23:55:07 INFO config-changed     hooks.execute(sys.argv)
2015-11-24 23:55:07 INFO config-changed   File "/var/lib/juju/agents/unit-neutron-gateway-1/charm/hooks/charmhelpers/core/hookenv.py", line 704, in execute
2015-11-24 23:55:07 INFO config-changed     self._hooks[hook_name]()
2015-11-24 23:55:07 INFO config-changed   File "/var/lib/juju/agents/unit-neutron-gateway-1/charm/hooks/charmhelpers/core/host.py", line 393, in wrapped_f
2015-11-24 23:55:07 INFO config-changed     f(*args, **kwargs)
2015-11-24 23:55:07 INFO config-changed   File "/var/lib/juju/agents/unit-neutron-gateway-1/charm/hooks/config-changed", line 141, in config_changed
2015-11-24 23:55:07 INFO config-changed     configure_ovs()
2015-11-24 23:55:07 INFO config-changed   File "/var/lib/juju/agents/unit-neutron-gateway-1/charm/hooks/neutron_utils.py", line 762, in configure_ovs
2015-11-24 23:55:07 INFO config-changed     add_bridge_port(EXT_BRIDGE, ext_port_ctx['ext_port'])
2015-11-24 23:55:07 INFO config-changed   File "/var/lib/juju/agents/unit-neutron-gateway-1/charm/hooks/charmhelpers/contrib/network/ovs/__init__.py", line 44, in add_bridge_port
2015-11-24 23:55:07 INFO config-changed     name, port])
2015-11-24 23:55:07 INFO config-changed   File "/usr/lib/python2.7/subprocess.py", line 540, in check_call
2015-11-24 23:55:07 INFO config-changed     raise CalledProcessError(retcode, cmd)
2015-11-24 23:55:07 INFO config-changed subprocess.CalledProcessError: Command '['ovs-vsctl', '--', '--may-exist', 'add-port', 'br-ex', u'br-ex']' returned non-zero exit status 1
2015-11-24 23:55:07 ERROR juju.worker.uniter.operation runhook.go:107 hook "config-changed" failed: exit status 1
</td>
  </tr>
</table>


## Hints

### When you need to enable libvirt-bin to listen on TCP socket

<table>
  <tr>
    <td>/etc/systemd/system/libvirt-bin.service.d/override.conf

[Service]
Type=notify
Environment=LIBVIRTD_ARGS=-l KRB5_KTNAME=/etc/libvirt/libvirt.keytab</td>
  </tr>
</table>


### How to add "posixAccount" attributes into Keystone’s user LDAP object

1. Prepare LDIF file:

<table>
  <tr>
    <td>dn: cn=65a5d6126c2442d08329011f635a60ce,ou=Users,dc=openstack,dc=org
changetype: modify
add: uid
uid: yu
-
add: homeDirectory
homeDirectory: /home/yu
-
add: objectClass
objectClass: posixAccount
-
add: uidNumber
uidNumber: 10001
-
add: gidNumber
gidNumber: 100</td>
  </tr>
</table>


2. Use ldapmodify command

<table>
  <tr>
    <td># ldapmodify -H ldapi:/// -D cn=admin,dc=openstack,dc=org -w PASSWORD -f ./add_uid-gid.ldif</td>
  </tr>
</table>


### Dynamic DNS updates support for Juju in MAAS environment

Need to change user under which BIND is running from "bind" to “maas”:

1. Edit /etc/default/bind

<table>
  <tr>
    <td># run resolvconf?
RESOLVCONF=no

# startup options for the server
OPTIONS="-u maas"</td>
  </tr>
</table>


2. Change ownership of logs and some of configurations files

<table>
  <tr>
    <td>chown -R maas /etc/bind/maas  /var/log/named /var/cache/bind</td>
  </tr>
</table>


3. Generate DNS key for Dynamic DNS updates

<table>
  <tr>
    <td># dnssec-keygen -a hmac-md5 -b 128 -n USER dhcpupdate
# cat /etc/bind/Kdhcpupdate.+157+59759.key
dhcpupdate. IN KEY 0 3 157 QRM7cszzpXvNGySD9NMQaw==</td>
  </tr>
</table>


4. Modify /etc/bind/named.conf.local, add references to the generated DNS key

<table>
  <tr>
    <td>//
// Do any local configuration here
//

// Consider adding the 1918 zones here, if they are not used in your
// organization
//include "/etc/bind/zones.rfc1918";

acl my_ns {
    127.0.0.1;
    172.16.1.254;
    172.16.1.253;
    192.168.2.11;
    192.168.2.1;
};
include "/etc/bind/dhcpupdate.key";

include "/etc/bind/maas/named.conf.maas";

...</td>
  </tr>
</table>


5. Modify some MAAS templates

    1. - /etc/maas/templates/dns/zone.template

<table>
  <tr>
    <td>; Zone file modified: {{modified}}.
; Note that the modification time of this file doesn't reflect
; the actual modification time.  MAAS controls the modification time
; of this file to be able to force the zone to be reloaded by BIND.
$TTL    300
@   IN    SOA {{domain}}. nobody.example.com. (
              {{serial}} ; serial
              600 ; Refresh
              1800 ; Retry
              604800 ; Expire
              300 ; TTL
              )

            IN  NS  {{domain}}.
            IN KEY 0 3 157 QRM7cszzpXvNGySD9NMQaw==

{{for type, directive in generate_directives.items()}}
{{for iterator_values, rdns, hostname in directive}}
$GENERATE {{iterator_values}} {{rdns}} IN {{type}} {{hostname}}
{{endfor}}
{{endfor}}

{{for type, mapping in mappings.items()}}
{{for item_from, item_to in mapping}}
{{item_from}} IN {{type}} {{item_to}}
{{endfor}}
{{endfor}}</td>
  </tr>
</table>


    2. - /etc/maas/templates/dns/named.conf.template

<table>
  <tr>
    <td>include "{{named_rndc_conf_path}}";

# Zone declarations.
{{for zone in zones}}
zone "{{zone.zone_name}}" {
    type master;
    file "{{zone.target_path}}";
    journal "/var/cache/bind/{{zone.zone_name}}.jnl";
    allow-update { key dhcpupdate.; };
    allow-transfer { my_ns; };
};
{{endfor}}

# Access control for recursive queries.
#  See named.conf.options.inside.maas
# for the directives used on this ACL.
acl "trusted" {
{{for trusted_network in trusted_networks}}
    {{trusted_network}};
{{endfor}}
    localnets;
    localhost;
};</td>
  </tr>
</table>


    3. - /etc/maas/templates/dhcp/dhcpd.conf.template

<table>
  <tr>
    <td># WARNING: Do not edit /etc/maas/dhcpd.conf yourself.  MAAS will overwrite any
# changes made there.
#
# Instead, edit /etc/maas/templates/dhcp/dhcpd.conf.template and your changes
# will be present whenever MAAS rewrites the DHCP configuration.  Update and save
# the cluster's configuration in MAAS to trigger an update to this file.
#-- added by shisha
## https://wiki.debian.org/DDNS
ddns-updates on;
ddns-update-style interim;
use-host-decl-names on;
allow client-updates;
update-static-leases   on;
# ignore                 client-updates;
key dhcpupdate {
        algorithm hmac-md5;
        secret "QRM7cszzpXvNGySD9NMQaw==";
};
zone maas. {
        primary 127.0.0.1;
        key dhcpupdate;
}
zone 1.16.172.in-addr.arpa. {
        primary 127.0.0.1;
        key dhcpupdate;
}
#-- end of shisha code
…
</td>
  </tr>
</table>


### Fix AppArmor issue for the new QEMU 2.4.1 package

<table>
  <tr>
    <td># tail /var/log/libvirt/qemu/mgmt2.log
…
Domain id=9 is tainted: high-privileges
Failed to open module: /usr/lib/x86_64-linux-gnu/qemu/block-dmg.so: failed to map segment from shared object
char device redirected to /dev/pts/14 (label charserial0)
qemu: terminating on signal 15 from pid 3558
2015-11-24 21:42:46.329+0000: shutting down

# dpkg -S /usr/lib/x86_64-linux-gnu/qemu/block-dmg.so
qemu-block-extra:amd64: /usr/lib/x86_64-linux-gnu/qemu/block-dmg.so

[78530.219138] audit: type=1400 audit(1448403599.763:86): apparmor="DENIED" operation="file_mmap" profile="libvirt-bc8617f6-e94d-4ec2-962d-648bcaab99c6" name="/usr/lib/x86_64-linux-gnu/qemu/block-dmg.so" pid=27308 comm="qemu-system-x86" requested_mask="m" denied_mask="m" fsuid=0 ouid=0</td>
  </tr>
</table>


How to fix:

1. edit /etc/apparmor.d/abstractions/libvirt-qemu

<table>
  <tr>
    <td>  # for curl
  /usr/lib/x86_64-linux-gnu/qemu/block-curl.so rm,

  # for dmg
  /usr/lib/x86_64-linux-gnu/qemu/block-dmg.so rm,</td>
  </tr>
</table>


2. Restart AppArmor

<table>
  <tr>
    <td># /etc/init.d/apparmor restart</td>
  </tr>
</table>


Connect to Nova instance serial console (ttyS1 in the guest OS)

<table>
  <tr>
    <td># virsh console instance-00000006  --devname serial1
Connected to domain instance-00000006
Escape character is ^]

login as 'cirros' user. default password: 'cubswin:)'. use 'sudo' for root.
cirros login: cirros
Password:
$ id
uid=1000(cirros) gid=1000(cirros) groups=1000(cirros)
$ tty
/dev/ttyS1</td>
  </tr>
</table>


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
