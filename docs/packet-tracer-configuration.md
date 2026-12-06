# Packet Tracer reproduction notes

These are reconstruction notes based on the implemented lab, not a separately tested export of the running configuration.

## Switch0
```text
configure terminal
vlan 10
 name PERSONNEL
vlan 20
 name MANAGEMENT
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface gi0/1
 switchport mode trunk
end
```

## Office-R1
```text
configure terminal
hostname Office-R1
interface gi0/0
 no shutdown
interface gi0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gi0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface gi0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
exit
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp pool PERSONNEL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
exit
ip dhcp pool MANAGEMENT
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
exit
ip route 192.168.30.0 255.255.255.0 10.0.0.2
ip route 192.168.40.0 255.255.255.0 10.0.0.2
end
copy running-config startup-config
```

## Office-R2
```text
configure terminal
hostname Office-R2
interface gi0/0
 ip address 192.168.30.1 255.255.255.0
 no shutdown
interface gi0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
interface gi0/2
 ip address 192.168.40.1 255.255.255.0
 no shutdown
exit
ip dhcp excluded-address 192.168.30.1 192.168.30.10
ip dhcp excluded-address 192.168.40.1 192.168.40.10
ip dhcp pool OFFICE-B
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
exit
ip dhcp pool IOT-NETWORK
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
exit
ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.20.0 255.255.255.0 10.0.0.1
end
copy running-config startup-config
```

## IoT
Set the registration server to 192.168.30.2/24 with gateway 192.168.30.1. Enable IoT registration. Configure Home Gateway WAN as 192.168.40.2/24 with gateway 192.168.40.1 and LAN as 192.168.25.1/24. Connect the four wireless devices and register them with the remote server using a new lab-only account. Create the four conditions in the README. No original login information is included.

## Validation
Use `show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show ip route`, and `show ip dhcp binding`. Set PCs to DHCP and ping across subnets. Test IoT rules in the registration server interface.
