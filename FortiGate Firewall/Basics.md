
### Packet Flow in FortiGate

1. Ingress                 ⏩ The incoming port is up, has an IP address, etc
2. Routing                ⏩ Check the routing table and where to forward this packet
3. Policy                   ⏩ Match one policy or match the implicit deny policy 
4. Security Profiles   ⏩ AV, Web filter, etc
5. NAT                      ⏩ Do SNAT or DNAT
6. Egress                  ⏩ Physically transmit the packet out of the exit interface


### FGT initial configurations

1. Change the device hostname
```bash
config system global
	set hostname My-FortiGate
end
```
2. Configure the interfaces
```bash
config system interface 
	edit port1 
		set mode static 
		set ip 192.168.1.100 255.255.255.0 
		set role wan 
	next 
	edit port2 
		set mode static 
		set ip 10.0.0.1 255.255.255.0 
		set role lan 
	next 
end
```
3. Set default route
```bash
config router static 
	edit 1 
		set gateway 192.168.1.1 
		set device port1 
	next 
end
```
4. One port as a management port to access it through GUI
```bash
config system interface
    edit port3
        set mode static
        set ip 192.168.1.200 255.255.255.0
        set allowaccess https http ping ssh
        set role mgmt
    next
end
```


