\# Lab 02 - Configure Secure Passwords and SSH



Harden a router and switch with password policies and SSH access, then disable unused switch ports.



\## Topology

PC-A -> SW1 -> RTA



\## Addressing

| Device | Interface | IP          | Mask            | Gateway    |

|--------|-----------|-------------|-----------------|------------|

| RTA    | G0/0/0    | 172.16.1.1  | 255.255.255.0   | N/A        |

| SW1    | VLAN 1    | 172.16.1.2  | 255.255.255.0   | 172.16.1.1 |

| PC-A   | NIC       | 172.16.1.10 | 255.255.255.0   | 172.16.1.1 |



\## Skills demonstrated

\- Enforcing minimum password length (`security passwords min-length`)

\- Encrypting plaintext passwords (`service password-encryption`)

\- Local user authentication with secret

\- RSA key generation and SSH v1.99/v2 enablement

\- Brute-force protection (`login block-for ... attempts ... within ...`)

\- VTY hardening (`transport input ssh`, `exec-timeout`, `login local`)

\- Disabling unused switch ports with `interface range`



\## Files

\- `configure-secure-passwords-and-ssh.pkt` - Packet Tracer topology

