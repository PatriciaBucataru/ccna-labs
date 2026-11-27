# Lab 01 - Configure Network Devices with SSH

Configure a router and switch for secure remote management via SSH, replacing Telnet.

## Topology
PC-A - S1 - R1

## Addressing
| Device | Interface | IP            | Mask            | Gateway     |
|--------|-----------|---------------|-----------------|-------------|
| R1     | G0/0/1    | 192.168.1.1   | 255.255.255.0   | -           |
| S1     | VLAN 1    | 192.168.1.11  | 255.255.255.0   | 192.168.1.1 |
| PC-A   | NIC       | 192.168.1.254 | 255.255.255.0   | 192.168.1.1 |

## Skills demonstrated
- Basic device hardening (hostname, domain, banner, encrypted passwords)
- RSA key generation (\`crypto key generate rsa\`)
- SSH server configuration on router and switch
- VTY lines with \`transport input ssh\` and \`login local\`
- Local user database authentication
- SSH client use from PC-A and router-to-router

## Files
- \`configure-network-devices-with-ssh.pkt\` - Packet Tracer topology
