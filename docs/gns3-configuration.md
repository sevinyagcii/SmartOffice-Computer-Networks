# GNS3 configuration notes

For an isolated OpenWrt 24.10.2 lab with br-lan/eth0 and unused eth2. Check interface names and firewall zone before applying.

## Network
```sh
uci show network
uci set network.lan.ipaddr='192.168.50.1'
uci set network.lan.netmask='255.255.255.0'
uci set network.lan2=interface
uci set network.lan2.device='eth2'
uci set network.lan2.proto='static'
uci set network.lan2.ipaddr='192.168.60.1'
uci set network.lan2.netmask='255.255.255.0'
uci commit network
/etc/init.d/network restart
ip addr show
```

## DHCP
```sh
uci set dhcp.lan.start='100'
uci set dhcp.lan.limit='100'
uci set dhcp.lan.leasetime='12h'
uci set dhcp.lan.ignore='0'
uci set dhcp.lan2=dhcp
uci set dhcp.lan2.interface='lan2'
uci set dhcp.lan2.start='100'
uci set dhcp.lan2.limit='100'
uci set dhcp.lan2.leasetime='12h'
uci set dhcp.lan2.ignore='0'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

## Firewall
Confirm firewall zone 0 is named lan and intra-zone forwarding is ACCEPT. Add the second interface once.
```sh
uci show firewall
uci add_list firewall.@zone[0].network='lan2'
uci commit firewall
/etc/init.d/firewall restart
```
This allows communication within the trusted lab zone, not departmental security isolation.

## Tests
Run `ip dhcp`, `show ip`, and `save` on each VPCS. Run `cat /tmp/dhcp.leases` on the router. From PC1 ping both gateways and all three peer PCs at their current IP addresses. Recorded result: 25/25 replies.
