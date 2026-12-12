# 01 - Network lab (Cisco Packet Tracer)

## Topology

- 1 router (2911), 1 switch (2960), 3 PCs (HR, Sales, IT)
- PC-HR to SW1 Fa0/1, PC-Sales to Fa0/2, PC-IT to Fa0/3
- SW1 Gi0/1 to R1 Gi0/0 (trunk)

## IP plan

| Department | VLAN | Network | Gateway |
|---|---|---|---|
| HR | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Sales | 20 | 192.168.20.0/24 | 192.168.20.1 |
| IT | 30 | 192.168.30.0/24 | 192.168.30.1 |

## Build order

1. Apply `network/switch-sw1.txt` on SW1.
2. Apply `network/router-r1.txt` on R1 in small blocks.
3. Set every PC to DHCP.

## Verification

| Where | Command | Expect |
|---|---|---|
| Switch | `show vlan brief` | VLANs 10, 20, 30 with the right ports |
| Switch | `show interfaces trunk` | Gi0/1 listed as trunk |
| Router | `show ip interface brief` | Gi0/0 and .10/.20/.30 up/up with IPs |
| Router | `show running-config \| section dhcp` | Three pools, each with `network`, `default-router`, `dns-server` |
| Router | `show ip dhcp binding` | One lease per PC |
| PC | `ping <other VLAN PC>` | Replies (before the ACL) |

## ACL test

After applying `SALES_TO_IT`:

| From | To | Expected |
|---|---|---|
| Sales | IT | Fails (`Destination host unreachable`) |
| Sales | HR | Works |
| HR | IT | Works |

`show access-lists` shows match counters on the `deny` line. Keep that screenshot as proof.

Known limitation: IT to Sales also fails, because the return traffic from Sales is blocked by the same rule.
