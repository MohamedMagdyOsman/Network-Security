
1. Create VLANs on the switch
```text
Switch # configure terminal
Switch(config) # vlan 10
Switch(config-vlan) # name Sales
Switch(config-vlan) # exit
Switch(config) # vlan 20
Switch(config-vlan) # name IT
Switch(config-vlan) # end
```
2. Assign link type and VLAN id for each interface
```text
Switch # configure terminal
Switch(config) # interface fastEthernet 0/1
Switch(config-if) # switchport mode access
Switch(config-if) # switchport access vlan 10
Switch(config-if) # exit
Switch(config) # interface fastEthernet 0/2
Switch(config-if) # switchport mode access
Switch(config-if) # switchport access vlan 20
Switch(config-if) # end
```
3. Verify your work 
```text
Switch # show vlan brief
Switch # show interfaces status
```
4. Define the truck ports
```text
Switch # configure terminal
Switch(config) # interface gigabitEthernet 0/1
Switch(config-if) # switchport trunk encapsulation dot1q
Switch(config-if) # switchport mode trunk
```
5. Define allowed VLANs to pass through the truck port
```text
Switch(config-if) # switchport trunk allowed vlan 10,20
Switch(config-if) # end
```
6. Create the virtual interfaces on the router and assign IPs and VLAN ids
```text
Router # configure terminal
Router(config) # interface gigabitEthernet 0/0
Router(config-if) # no shutdown
Router(config-if) # exit
Router(config) # interface gigabitEthernet 0/0.10
Router(config-subif) # encapsulation dot1Q 10
Router(config-subif) # ip address 10.0.10.1 255.255.255.0
Router(config-subif) # exit
Router(config) # interface gigabitEthernet 0/0.20
Router(config-subif) # encapsulation dot1Q 20
Router(config-subif) # ip address 10.0.20.1 255.255.255.0
Router(config-subif) # end
```




---


### VLAN using multi-layer swtich


1. Create VLANs on the Multilayer Switch
```text
Switch # configure terminal
Switch(config) # vlan 10
Switch(config-vlan) # name Sales
Switch(config-vlan) # exit
Switch(config) # vlan 20
Switch(config-vlan) # name Marketing
Switch(config-vlan) # end
```
2. Assign Link Type and VLAN ID for Each Interface
```text
Switch # configure terminal
Switch(config) # interface fastEthernet 0/1
Switch(config-if) # switchport mode access
Switch(config-if) # switchport access vlan 10
Switch(config-if) # exit
Switch(config) # interface fastEthernet 0/2
Switch(config-if) # switchport mode access
Switch(config-if) # switchport access vlan 20
Switch(config-if) # end
```
3. Verify Your Work
```text
Switch # show vlan brief
Switch # show interfaces status
```

4. Define the Trunk Ports

_(Note: This is used if you are connecting this Multilayer Switch to another downstream Layer 2 switch)._
```text
Switch # configure terminal
Switch(config) # interface gigabitEthernet 0/1
Switch(config-if) # switchport trunk encapsulation dot1q
Switch(config-if) # switchport mode trunk
```

5. Define Allowed VLANs to Pass Through the Trunk Port
```text
Switch(config-if) # switchport trunk allowed vlan 10,20
Switch(config-if) # end
```

6. Enable IP Routing and Create Virtual Interfaces (SVIs) for Routing
```text
Switch # configure terminal
Switch(config) # ip routing
Switch(config) # interface vlan 10
Switch(config-if) # ip address 10.0.10.1 255.255.255.0
Switch(config-if) # no shutdown
Switch(config-if) # exit
Switch(config) # interface vlan 20
Switch(config-if) # ip address 10.0.20.1 255.255.255.0
Switch(config-if) # no shutdown
Switch(config-if) # end
```



---



