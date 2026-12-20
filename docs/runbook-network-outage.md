# Runbook: network outage and troubleshooting

A runbook is a step-by-step guide for one situation: "something is broken, what do I do?". This one is for the enterprise campus in this repo. It was written after the three faults in section 09 of the [README](../README.md), so every step comes from something that really happened in this lab.

**Golden rule:** phpIPAM says what the network should be. The devices say what it is. Every fault is a difference between the two, so always compare them.

---

## 1. When to use this runbook

Use it when a user or a server cannot reach something: its gateway, another VLAN, or the internet. It covers the campus in this lab: VLANs 10, 20, 30, 40, 50, the two trunks, the routed links and the static routes.

## 2. What you need

- Console access to the five devices (CORE-L3, ACC-SW1, ACC-SW2, EDGE-R, ISP-SIM).
- A command prompt on the affected host.
- phpIPAM open. Use the **Search** tool for `10.10.0` to see all addresses, and the subnet page for masks and gateways.
- The plan: [VLSM table](../README.md#03--vlsm-address-plan) and the [config files](../configs/).

---

## 3. Step by step

### Step 0. Write down the symptom

Who is affected? What cannot reach what? Since when? Did anything change? One host, one VLAN, or everyone?

### Step 1. Check the host against phpIPAM

On the affected host run:

```
ipconfig
```

Compare **address, mask and gateway** with phpIPAM (the subnet page and the address register). Any difference is a finding.

| What you see | Likely cause | Lab example |
|---|---|---|
| Mask is not the one phpIPAM shows | Wrong mask on the host | Fault 1 |
| Gateway is not the one phpIPAM shows | Wrong gateway on the host | Fault 3 |
| Address is outside the subnet range | Wrong address or wrong VLAN port | |

> Do not trust ping alone. In Fault 1 every ping passed, and only the comparison with phpIPAM found the fault.

### Step 2. Ping the gateway

```
ping <gateway from phpIPAM>
```

- **Replies:** the host and the gateway can talk. Go to Step 4.
- **No replies:** go to Step 3.

### Step 3. Read who says "Destination host unreachable"

This one line tells you where the break is.

| The message comes from | It means | Go to |
|---|---|---|
| The host's own address (for example `Reply from 10.10.0.230`) | The host never found its gateway. The packet did not leave the host. | Step 5 (VLAN and trunk) or Step 1 (wrong gateway) |
| A router address (for example `Reply from 10.10.0.254`) | The packet reached that router, which has no route onward. | Step 6 (routes) |

> In this simulator Windows still prints "Lost = 0 (0% loss)" after "Destination host unreachable". Ignore the percentage and read the Reply lines.

### Step 4. Trace the path

```
tracert -d <destination>
```

Only routers and the Layer 3 switch appear. Layer 2 switches do not change the TTL, so they are never hops. In this lab a trace to 198.51.100.1 shows exactly 10.10.0.1, 10.10.0.250 and 198.51.100.1. A missing or extra hop means the path is not the planned one.

### Step 5. Check VLANs, trunks and SVIs

On the switch the host is plugged into, and on CORE-L3:

```
show vlan brief
show interfaces trunk
show ip interface brief | exclude unassigned
```

Check each of these:

1. **Access port in the right VLAN?** The host's port must be listed under the planned VLAN.
2. **Trunk allowed list correct?** Compare with the plan: the ACC-SW1 trunk carries 10,20,30 and the ACC-SW2 trunk carries 10,40,50.
3. **Check both ends of every trunk.** In Fault 2 only the CORE-L3 end was wrong, and the access switch still showed 10,40,50.
4. **Is the SVI up/up?** If a VLAN interface shows protocol `down`, no active port carries that VLAN (Fault 2).

### Step 6. Check routes

```
show ip route
ping <next hop>
```

Compare with the route table in the README: CORE-L3 default via 10.10.0.250, EDGE-R default via 10.10.0.254, EDGE-R 10.10.0.0/24 via 10.10.0.249, ISP-SIM 10.10.0.0/24 via 10.10.0.253. A missing return route makes ping fail even when the forward path works.

### Step 7. Fix, prove, record

1. Make the **smallest** change that fixes it. For a trunk, use `add` so the rest of the list stays:
   ```
   interface FastEthernet0/2
    switchport trunk allowed vlan add 40
   ```
2. Run the **same checks** that showed the fault, and confirm they now pass.
3. If the plan itself was wrong, correct phpIPAM too. phpIPAM keeps a **Changelog** tool, so the change is recorded.
4. Save the device config and update the file in `configs/`.
5. Write down what happened: symptom, cause, fix.

---

## 4. Quick symptom table

| Symptom | First check | Probable cause |
|---|---|---|
| Host reaches its own gateway but nothing else | `ipconfig`: gateway | Wrong default gateway (Fault 3) |
| Everything works but phpIPAM and `ipconfig` disagree | `ipconfig`: mask | Wrong mask, possibly hidden by proxy ARP (Fault 1) |
| One whole VLAN cannot reach its gateway | `show interfaces trunk` on both ends | VLAN missing from a trunk (Fault 2) |
| A VLAN interface shows protocol `down` | `show vlan brief`, `show interfaces trunk` | No active port carries the VLAN |
| Inside the campus is fine, the internet address fails | `show ip route` on CORE-L3, EDGE-R, ISP-SIM | Missing default or return route |

## 5. Real example from the build

While building the lab, the first ping from PC-OPS to SRV-1 failed. The cause was a typing slip on SRV-1: the default gateway was `10.10.0.255` and the plan says `10.10.0.225`. The `ipconfig` comparison with phpIPAM would have shown it at once. The screenshots of that moment are not part of this repo's 25 figures.

## 6. Command cheat sheet

| Where | Command | Use |
|---|---|---|
| Host | `ipconfig` | Address, mask, gateway |
| Host | `ping <ip>` | Reachability and TTL |
| Host | `arp -a` | Which physical address answers for which IP |
| Host | `tracert -d <ip>` | Hops, without name lookups |
| Switch or router | `show vlan brief` | VLANs and access ports |
| Switch | `show interfaces trunk` | Allowed VLAN lists |
| Switch or router | `show ip interface brief \| exclude unassigned` | Addresses and up/down state |
| Layer 3 device | `show ip route` | Route table |
| Any device | `show running-config interface <name>` | One interface only |
