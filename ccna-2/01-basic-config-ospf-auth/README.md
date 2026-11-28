\# Lab 01 - Basic Device Configuration and OSPF Authentication



Build a 3-router OSPF network and secure OSPF adjacencies with SHA256 key-chain authentication.



\## Topology

PC-A -> S1 -> R1 -> R2 -> R3 -> S3 -> PC-C



\## Addressing

| Device | Interface | IP            | Mask              | Gateway     |

|--------|-----------|---------------|-------------------|-------------|

| R1     | G0/0/0    | 10.1.1.1      | 255.255.255.252   | N/A         |

| R1     | G0/0/1    | 192.168.1.1   | 255.255.255.0     | N/A         |

| R2     | G0/0/0    | 10.1.1.2      | 255.255.255.252   | N/A         |

| R2     | G0/0/1    | 10.2.2.2      | 255.255.255.252   | N/A         |

| R3     | G0/0/0    | 10.2.2.1      | 255.255.255.252   | N/A         |

| R3     | G0/0/1    | 192.168.3.1   | 255.255.255.0     | N/A         |

| PC-A   | NIC       | 192.168.1.3   | 255.255.255.0     | 192.168.1.1 |

| PC-C   | NIC       | 192.168.3.3   | 255.255.255.0     | 192.168.3.1 |



\## Skills demonstrated

\- Multi-router OSPF configuration with passive interfaces

\- Key chain configuration (`key chain`, `key-string`, `cryptographic-algorithm`)

\- SHA256 HMAC authentication on OSPF interfaces (`ip ospf authentication key-chain`)

\- Forcing OSPF reconvergence (`clear ip ospf process`)

\- Verifying authentication with `show ip ospf interface`



\## Files

\- `device-config-and-ospf-authentication.pkt` - Packet Tracer topology

