- Check cell settings by cell command
```bash
$ cell
```

- Start ONOS
```bash
$ ok clean
```

- In ONOS console, start proxyarp and fwd app
```
onos> app activate org.onosproject.proxyarp
onos> app activate org.onosproject.sdnip
```

- Push SDN-IP network config
```bash
$ onos-netcfg $OC1 sdndstw-sdnip.json
```

Next: [Start mininet topology](https://github.com/sdnds-tw/SDN-IP-Example-VM/wiki/Start-mininet-topology)