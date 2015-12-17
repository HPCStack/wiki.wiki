# How to modify MAAS configuration and template files to support Dynamic DNS updates in .maas zone

Juju in the MAAS environment can deploy services into containers, but containers have no back- and forth-resolving configured:
  * LXC containers get IP-addressed assigned by DHCP,
  * MAAS by itself handles static IP-address assignment for "nodes" it controls

## What to configure
Mark which points to configure

###  Edit /etc/maas/templates/dns/named.conf.template

and add 'journal' parameter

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
### DHCP dynamic update doesn't work due to "journal out of sync with zone" issue:

in /var/log/syslog:

    Nov 18 01:54:50 maas-ctl dhcpd: DHCPDISCOVER from 00:16:3e:cb:5b:56 via eth1
    Nov 18 01:54:51 maas-ctl dhcpd: DHCPOFFER on 172.16.1.37 to 00:16:3e:cb:5b:56 (juju-machine-0-lxc-0-ldap0) via eth1
    Nov 18 01:54:51 maas-ctl dhcpd: DHCPREQUEST for 172.16.1.37 (172.16.1.253) from 00:16:3e:cb:5b:56 (juju-machine-0-lxc-0-ldap0) via eth1
    Nov 18 01:54:51 maas-ctl dhcpd: DHCPACK on 172.16.1.37 to 00:16:3e:cb:5b:56 (juju-machine-0-lxc-0-ldap0) via eth1
    Nov 18 01:54:51 maas-ctl dhcpd: Unable to add forward map from juju-machine-0-lxc-0-ldap0.maas to 172.16.1.37: SERVFAIL

in /var/log/named/named.stat:

    18-Nov-2015 01:54:35.745 general: error: zone maas/IN: journal rollforward failed: journal out of sync with zone
    18-Nov-2015 01:54:35.745 general: error: zone maas/IN: not loaded due to errors.

#### How to fix

   http://blog.christosoft.de/2015/06/bind9-journal-rollforward-failed-debian-wheezy/

## Next issue - hostname of the LXC container:

    lxc.utsname = juju-trusty-lxc-template


Template used to create this container: 

    /usr/share/lxc/templates/lxc-ubuntu-cloud

Parameters passed to the template:

    --debug --userdata /var/lib/juju/containers/juju-trusty-lxc-template/cloud-init \
    --hostid juju-trusty-lxc-template -r trusty \
    -T https://localhost:17070/environment/357acbdf-1b1d-4124-804e-ee41f795e901/images/lxc/trusty/amd64/ubuntu-14.04-server-cloudimg-amd64-root.tar.gz

For additional config options, please look at lxc.container.conf(5)


Reload "maas" zone:

    $ rndc -c /etc/bind/maas/rndc.conf.maas reload maas
    rndc: 'reload' failed: dynamic zone

## Where to fix the code: MAAS "DNS privisioning-server"
Modify  /usr/lib/python2.7/dist-packages/provisioningserver/dns/actions.py:

     89 def bind_reload_zone(zone_name):
     94     cmd = None
     95     try:
     96         cmd = 'freeze'; execute_rndc_command((cmd, zone_name))
     97         cmd = 'reload'; execute_rndc_command((cmd, zone_name))
     98         cmd = 'thaw'; execute_rndc_command((cmd, zone_name))
     99     except CalledProcessError as exc:
    100         maaslog.error("Reloading BIND zone %r failed on %s: %s",
    101                       zone_name, cmd, exc)


"rndc reload" fails when SOA serial number for "maas" zone is out of sync:

    $ rndc -c /etc/bind/maas/rndc.conf.maas reload maas
    rndc: 'reload' failed: out of range

### how to fix "out of range" issue

    $ rm /var/cache/bind/*.jnl
    $ rndc -c /etc/bind/maas/rndc.conf.maas reload maas
    zone reload successful