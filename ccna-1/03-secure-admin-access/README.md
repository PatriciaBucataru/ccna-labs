# Lab 03 - Configure Secure Administrative Access

Build a 3-router OSPF network, harden R1 and R3 with layered password security, and enable SSH for remote administration.

## Topology
PC-A -> S1 -> R1 -> R2 -> R3 -> S3 -> PC-C

## Addressing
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

## Skills demonstrated
- OSPF single-area routing with passive interfaces
- Enable secret, console, aux, and VTY password configuration
- Password encryption (`service password-encryption`) and comparing type 5 vs type 7 hashes
- Enhanced user accounts (`username ... secret ...`, `login local`)
- Privilege levels (1 vs 15) and their effect on CLI access
- RSA key pair generation and SSH v2 enforcement
- SSH timeout and authentication retry hardening
- Verification of routing and SSH connectivity between PCs and routers

## Files
- `configure-secure-administrative-access.pkt` - Packet Tracer topology
