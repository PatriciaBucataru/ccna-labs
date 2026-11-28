# Lab 03 - Configure Automated Security Features

Compare manual router hardening (R1) against Cisco AutoSecure (R3) and contrast the resulting configurations.

## Topology
PC-A -> S1 -> R1 -> R2 -> R3 -> S3 -> PC-C

## Skills demonstrated
- Manual router hardening: password policies, SSH v2, VTY privilege 15, encrypted enable secret
- AutoSecure one-command hardening (`auto secure`)
- Disabling unused services (CDP, finger, HTTP, BOOTP, source routing, gratuitous ARP)
- Per-interface hardening (`no ip redirects`, `no ip proxy-arp`, `no ip unreachables`, `no ip directed-broadcast`, `no ip mask-reply`)
- AAA local authentication (`aaa new-model`, `aaa authentication login`)
- Login brute-force protection (`login block-for`)
- uRPF anti-spoofing (`ip verify unicast source reachable-via rx`)

## Files
- `configure-automated-security-features.pkt` - Packet Tracer topology