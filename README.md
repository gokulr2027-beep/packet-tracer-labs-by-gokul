# Cisco Packet Tracer Networking Labs

A collection of 37 Cisco Packet Tracer (`.pkt`) labs covering device configuration, subnetting, routing, switching, VLANs and network services.

## Getting Started

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. Clone or download this repository.
3. Open any `.pkt` file in Packet Tracer.

## Labs

### Basics and Device Configuration (7)
| File | Topic |
|---|---|
| `End_Devices_Only_Lab.pkt` | Networking with end devices |
| `ICMP_Empty_Lab.pkt` | ICMP practice |
| `Basic_Router_Config_Lab.pkt` | Basic router configuration |
| `Router_Config_3_Router_Lab.pkt` | Configuration across 3 routers |
| `Switch_Config_Lab.pkt` | Basic switch configuration |
| `Switch_To_Switch_Lab.pkt` | Switch-to-switch connectivity |
| `Telnet_Lab.pkt` | Remote access using Telnet |

### Subnetting (7)
| File | Topic |
|---|---|
| `Single_Router_2_Subnet_Lab.pkt` | 2 subnets on a single router |
| `ClassA_Subnetting_6_Router_Lab.pkt` | Class A subnetting with 6 routers |
| `ClassA_Subnetting_RIP_Lab.pkt` | Class A subnetting with RIP |
| `ClassA_Subnetting_RIP_Lab_2.pkt` | Class A subnetting with RIP (second lab) |
| `ClassA_Subnetting_Static_Lab.pkt` | Class A subnetting with static routing |
| `ClassA_Subnetting_Static_Routes_Lab.pkt` | Class A subnetting with static routes |
| `ClassA_Subnetting_Static_Routes_Lab_2.pkt` | Class A subnetting with static routes (second lab) |

### Routing (8)
| File | Topic |
|---|---|
| `Static_Routing_3_Router_Lab.pkt` | Static routing with 3 routers |
| `Subnetting_RIP_Static_Lab.pkt` | Subnetting with RIP and static routing |
| `RIP_Dynamic_Routing_Lab.pkt` | Dynamic routing using RIP |
| `RIP_Default_Route_Lab.pkt` | RIP with a default route |
| `RIP_5_Router_Lab.pkt` | RIP with 5 routers |
| `Multi_Router_9_Lab.pkt` | 9-router network |
| `Multi_Router_9_Unconfigured_Lab.pkt` | 9-router network, unconfigured, for practice |
| `Router_2_Switch_Lab.pkt` | Router and switch topology |

### VLANs and VTP (8)
| File | Topic |
|---|---|
| `VLAN_Switch_Only_Lab.pkt` | VLANs on switches only |
| `VLAN_Trunk_2_Switch_Lab.pkt` | VLAN trunking between 2 switches |
| `InterVLAN_1_Switch_Lab.pkt` | Inter-VLAN routing with 1 switch |
| `VLAN_1_Switch_4_Router_RIP_Lab.pkt` | VLAN with 1 switch, 4 routers and RIP |
| `VLAN_2_Switch_4_Router_RIP_Lab.pkt` | VLAN with 2 switches, 4 routers and RIP |
| `VLAN_6_Router_Lab.pkt` | VLAN with 6 routers |
| `VTP_Switch_Lab.pkt` | VLAN Trunking Protocol (VTP) |
| `VTP_Switch_Lab_2.pkt` | VTP (second lab) |

### STP and EtherChannel (4)
| File | Topic |
|---|---|
| `Spanning_Tree_Lab.pkt` | Spanning Tree Protocol |
| `STP_5_Switch_Lab.pkt` | STP with 5 switches |
| `Large_Switch_STP_Lab.pkt` | STP in a larger switched network |
| `EtherChannel_Lab.pkt` | Link aggregation using EtherChannel |

### DHCP and Servers (3)
| File | Topic |
|---|---|
| `DHCP_Multi_Site_Lab.pkt` | DHCP across multiple sites |
| `Router_Server_RIP_Lab.pkt` | Routers and servers with RIP |
| `Router_Server_RIP_Small_Lab.pkt` | Smaller router, server and RIP topology |

## Useful Verification Commands

```
show ip interface brief
show ip route
show vlan brief
show interfaces trunk
show vtp status
show spanning-tree
show etherchannel summary
ping <destination-ip>
```

## Author

By Gokul R
   3-year computer Engineering
    Kabbadi_gokul_007
