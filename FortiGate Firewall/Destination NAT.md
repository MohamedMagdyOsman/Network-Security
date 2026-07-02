
## Destination NAT (DNAT) in FortiGate

**Destination Network Address Translation (DNAT)** changes the destination IP address of incoming packets. In Fortinet FortiGate firewalls, this is primarily configured using **Virtual IPs (VIPs)**. It allows external users to access services hosted on a private internal network.

## How DNAT Works on FortiGate

1. An external client sends a packet to a public IP on the FortiGate.
2. The FortiGate matches the traffic against a Virtual IP (VIP) rule.
3. The FortiGate translates the public destination IP to a private internal IP.
4. The firewall policy checks for permission and forwards the packet.

---

## Configuration Steps

## 1. Create a Virtual IP (VIP)

Define the translation mapping from the external IP to the internal IP.

- Go to **Policy & Objects > Virtual IPs**.
- Click **Create New > Virtual IP**.
- Configure the following settings:
    - **Name:** `Internal_Web_Server`
    - **Interface:** Select your WAN interface (e.g., `wan1`).
    - **External IP Address/Range:** Enter your public IP (e.g., `203.0.113.50`).
    - **Mapped IP Address/Range:** Enter the internal private IP (e.g., `10.0.1.50`).
    - **Port Forwarding:** Enable this to restrict traffic to specific ports (e.g., External Port `80` to Map Port `80`).

## 2. Create the Firewall Policy

A VIP does not automatically allow traffic. You must create a policy to permit it.

- Go to **Policy & Objects > Firewall Policy**.
- Click **Create New**.
- Configure the policy settings:
    - **Incoming Interface:** Your WAN interface (e.g., `wan1`).
    - **Outgoing Interface:** Your internal interface (e.g., `lan`).
    - **Source:** `all` (or restricted external IPs).
    - **Destination:** Select the VIP object created in Step 1 (`Internal_Web_Server`).
    - **Service:** Select the allowed service (e.g., `HTTP`).
    - **Action:** `ACCEPT`.
    - **NAT:** Leave this disabled (disabled VIP NAT applies DNAT automatically without altering the source IP).

---

## CLI Configuration Example

You can also configure DNAT using the FortiGate command-line interface:

```bash
# Configure the Virtual IP
config firewall vip
    edit "Internal_Web_Server"
        set extip 203.0.113.50
        set mappedip "10.0.1.50"
        set extintf "wan1"
        set portforward enable
        set extport 80
        set mappedport 80
    next
end

# Configure the Firewall Policy
config firewall policy
    edit 10
        set name "Allow_External_Web_Traffic"
        set srcintf "wan1"
        set dstintf "lan"
        set srcaddr "all"
        set dstaddr "Internal_Web_Server"
        set action accept
        set schedule "always"
        set service "HTTP"
    next
end
```

---

## Key Troubleshooting Commands

Run these commands in the FortiGate CLI to troubleshoot DNAT issues:

- Check the NAT translation table:  
    `diagnose firewall iplope list`
- Capture real-time packet traces:  
    `diagnose sniper packet any 'host 203.0.113.50 and port 80' 4`
- Debug the firewall policy matching:  
    `diagnose debug flow filter daddr 10.0.1.50`  
    `diagnose debug flow trace start 100`  
    `diagnose debug enable`

---

## Lab 

<img src="images/DNAT-Lab.png" />

### Steps to build the lab

#### Web server configuration
* Press `ctrl + alt + shift` to open onscreen keyboard. The windows server admin password is `Test123`
* Open **server manager** to install the web server.
* Give the server an IP address from `local server > IPv4 assigned..`
* From `manage > add roles and features`
* Then, `next > next > Select web server (IIS)` and continue the installation

#### FortiGate Configurations
* Configure the interfaces 
* From `policy & objects > VIPs > create new`, map the public IP to private IP
* Create the firewall policy