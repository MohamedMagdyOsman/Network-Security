

## 1. Overview 

* **Stands for:** Spanning Tree Protocol
* **Core Purpose**: Prevents Layer 2 loops and broadcast storms in redundant network topologies.
* **Standard**: Originally IEEE 802.1D; modernized as Rapid STP (RSTP, IEEE 802.1w).
* **The Problem**: Layer 2 Ethernet headers lack a Time-to-Live (TTL) field. Unchecked packets loop infinitely.
* **The Solution**: Mathematically maps the network, selects a single active path, and dynamically blocks redundant links.
* **Failover Capability**: Automatically unblocks backup links if a primary link or switch fails.

---

## 2. STP Topology Visual Concepts

### Active Logical Topology (Loop-Free)

The STP algorithm disables redundant paths, leaving a single loop-free tree structure:
```text
       [ Root Bridge ]
        /           \
   (Forward)     (Forward)
      /               \
[ Switch B ] =====X===== [ Switch C ]
                (Blocked)
```

<img src="images/STP.jpg" />

### The 4 Interface Port States
Port progression ensures a loop is not created during topology convergence:
```text
  [ Blocking ] ---> [ Listening ] ---> [ Learning ] ---> [ Forwarding ]
  (Drops Data)      (Clears MAC)       (Builds MAC)       (Sends Data)
```

---

## 3. The STP Algorithm (Step-by-Step Execution)

The STP protocol converges the network topology through four ordered election processes:

### Step 1: Elect One Root Bridge
* Every network switch can have only **one** Root Bridge.
* The election relies on the **Bridge ID (BID)**, which consists of `Priority + MAC Address`.
* The default priority = 32768
* The switch with the **lowest Bridge ID** wins the election.

### Step 2: Elect Root Ports (RP)
* Every **Non-Root Switch** must choose exactly **one** Root Port.
* This port represents the path with the lowest cumulative **Root Path Cost** back to the Root Bridge.

| Link speed        | STP cost |
| :---------------- | :------: |
| 10 mbps    (Eth)  |   100    |
| 100 mbps  (Feth)  |    19    |
| 1 gbps       (Ga) |    4     |
| 10 gbps           |    2     |

### Step 3: Elect Designated Ports (DP)
* Every individual **Network Segment (Collision Domain/Link)** must have exactly **one** Designated Port.
* The port on the segment that provides the lowest path cost back to the Root Bridge is elected.
* All active ports residing directly on the Root Bridge automatically default to Designated Ports.

### Step 4: Transition Remaining Ports to Blocking (Non-Designated Ports)
* Any active switch interface that fails to earn a Root Port or Designated Port designation is classified as a **Non-Designated Port**.
* These specific ports are placed into a **Blocking State**.
* Blocking ports drop user data traffic but continue to listen to incoming STP control packets (BPDUs).

---

## 4. Port Election Tie-Breakers
If costs or metrics match identically during calculations, switches resolve ties using this precise order of criteria:
1. **Lowest Root Bridge ID**: Favors the switch with the best path to the supreme root.
2. **Lowest Root Path Cost**: Selects the interface providing the shortest topological distance.
3. **Lowest Sender Bridge ID**: Favors the neighboring switch that holds the lower physical MAC/Priority.
4. **Lowest Sender Port ID**: Resolves internal multi-link ties using the neighbor's internal interface priority and index (e.g., `128.1` beats `128.2`).


