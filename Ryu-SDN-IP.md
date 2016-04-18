To use Ryu SDN-IP:

First, [start SDN-IP topology](https://github.com/sdnds-tw/SDN-IP-Example-VM/wiki/Start-mininet-topology)

Second, start ryu applications by using ryu-manager:
```bash
$ ryu-manager --observe-links arp_proxy.py fwd_bgp.py sdn_ip.py
```

After Ryu SDN-IP started, we can see it received iBGP from speakers and change best path.
```
best path changed:
remote_as: 65113
route_dist: None
prefix: 192.168.4.0/24
nexthop: 192.168.3.11
label: None
is_withdraw: False

best path changed:
remote_as: 65113
route_dist: None
prefix: 192.168.5.0/24
nexthop: 192.168.2.11
label: None
is_withdraw: False
```

Also, we can [test](https://github.com/sdnds-tw/SDN-IP-Example-VM/wiki/Test-SDN-IP) it.