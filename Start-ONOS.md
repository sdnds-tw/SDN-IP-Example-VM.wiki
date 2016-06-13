Check cell settings by cell command
```bash
$ cell sdnds-tw
ONOS_CELL=sdnds-tw
OCI=10.0.2.15
OC1=10.0.2.15
OCN=10.0.2.15
ONOS_APPS=drivers,openflow
ONOS_GROUP=root
ONOS_SCENARIOS=/root/onos/tools/test/scenarios
ONOS_USER=root
ONOS_USE_SSH=true
ONOS_WEB_PASS=sdndstw
ONOS_WEB_USER=sdndstw
```
- IPs of `OCI`, `OC1` and `OCN` are depend on your configuration on VM instances

Start ONOS
```bash
$ ok clean
```

In ONOS console, start proxyarp and fwd app
```
onos> app activate org.onosproject.proxyarp
onos> app activate org.onosproject.sdnip
```

Push SDN-IP network config
```bash
$ onos-netcfg $OCI sdndstw-sdnip.json
```

Next: [Start mininet topology](https://github.com/sdnds-tw/SDN-IP-Example-VM/wiki/Start-mininet-topology)