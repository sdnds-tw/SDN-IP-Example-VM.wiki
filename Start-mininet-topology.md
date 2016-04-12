- Start demo mininet
```bash
$ # Use Quagga as BGP speaker
$ ./sdnip_quagga.py
```

```bash
$ # Use GoBGP as BGP speaker
$ ./sdnip_gobgp.py
```

There should be 4 OpenFlow switch, 1 TOR switch, 4 hosts for BGP router and 2 hosts

![SDNIP Topology](https://raw.githubusercontent.com/sdnds-tw/SDN-IP-Example-VM/master/screenshots/SDNIP-Topology.jpg)

Next: [Test SDN-IP](https://github.com/sdnds-tw/SDN-IP-Example-VM/wiki/Test-SDN-IP)