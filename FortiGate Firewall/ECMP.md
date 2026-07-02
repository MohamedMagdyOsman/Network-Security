
**Equal-Cost Multi-Path (ECMP)** is a routing strategy that allows a FortiGate (FGT) firewall to **use multiple paths to the same destination** network. This enables **load balancing** and **redundancy** across multiple internet or private links.

# FortiGate ECMP (Equal-Cost Multi-Path) 

Allows a FortiGate firewall to use multiple paths with identical routing metrics to route traffic to the same destination. This enables link redundancy and bandwidth aggregation across multiple links (e.g., dual ISPs).

---

## 1. Core Requirements

For FortiGate to load-balance traffic using ECMP, the routes must share identical attributes:
* **Same Destination Network** (e.g., `0.0.0.0/0` for default routes)
* **Same Distance** (Administrative Distance)
* **Same Priority**

If any of these values differ, FortiGate will only use the best route and keep the others as backups.

---

## 2. ECMP Load Balancing Methods

FortiGate supports four algorithms to distribute traffic across ECMP links. 

### Source IP (Default)
* **How it works:** Traffic from the same source IP always uses the same path.
* **Best use case:** Standard environments where session persistence is required for applications.

### Source-Destination IP
* **How it works:** Traffic with the same source and destination IP pair uses the same path.
* **Best use case:** Balanced distribution when internal users frequently access diverse external servers.

### Weighted
* **How it works:** Traffic is distributed based on a manually assigned weight interface value.
* **Best use case:** Unequal bandwidth links (e.g., a 100Mbps link and a 50Mbps link).

### Spillover
* **How it works:** Routes traffic through a primary link until it reaches a bandwidth threshold, then spills over to the next link.
* **Best use case:** Capped or metered data connections.

---

## 3. Configuration Steps (CLI)

### Step 1: Configure the ECMP Algorithm
Change the global load-balancing method via the CLI:

```config
config system settings
    set v4-ecmp-mode [source-ip-based | weight-based | usage-based | source-dest-ip-based]
end
```
*(Note: `usage-based` refers to the Spillover method).*

### Step 2: Configure Static Routes
Create two or more routes with identical distance and priority:

```config
config router static
    edit 1
        set gateway 192.168.1.1
        set device "port1"
        set distance 10
        set priority 0
    next
    edit 2
        set gateway 192.168.2.1
        set device "port2"
        set distance 10
        set priority 0
    next
end
```

### Step 3: Configure Weights (Optional)
If using the `weight-based` method, assign weights to the interfaces:

```config
config system interface
    edit "port1"
        set weight 10
    next
    edit "port2"
        set weight 20
    next
end
```

---

## 4. Verification and Troubleshooting

### View Active ECMP Routes
Verify that both routes are active in the routing table:
```bash
get router info routing-table all
```
Look for multiple entries for the same destination subnet marked with a `*` symbol.

### View the Forwarding Table
Check the kernel routing table to ensure paths are programmed:
```bash
get router info kernel
```

### Check Active Sessions
Verify how traffic is currently distributed across sessions:
```bash
diagnose sys session list
```

---

## Lab

<img src="images/DMZ-Lab.png" alt="ECMP Lab Image" />

### Steps to build

1. Configure the interfaces on FGT
2. Add the two new routes to the routing table (static routing)
	* To increase the number of interfaces on FGT in pnetlab: `Right click on FGT > edit > Ethernet`
3. Configure the routers or use 2 old versions of FGT as routers
	* Configure  the interfaces
	* Add static routes
	* A policy to allow all the traffic to pass through the FGT


---

## Troubleshooting

### What if an interface on one of the routers goes down?

* The FGT will not be able to detect that the routers interface is down. To avoid this problem, we have to teach the FGT to detect all the path. 
* This is called **Link Health Monitor**
* This tells the FGT to continuously ping `8.8.8.8`. Now, if the interface of the router is down, the FGT will know and switch the traffic to the other router.
#### Configurations
```bash
config system link-monitor
	edit Voda-Link     # Name this as you want
		set server 8.8.8.8
		set protocol ping
		set srcintf port4
		set interval <20-360000> ms   # 500 is the default
	end
config system link-monitor
	edit We-Link     # Name this as you want
		set server 8.8.8.8
		set protocol ping
		set srcintf port5
		set interval <20-360000> ms   # 500 is the default
	end

# To verify 
config system link-monitor
	show
```

