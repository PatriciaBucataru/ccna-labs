# Lab 04 - Configure OSPF Authentication (MD5)

Secure OSPF routing updates with MD5 authentication across all area 0 routers.

## Topology
PC-A -> S1 -> R1 -> R2 -> R3 -> S3 -> PC-C

## Skills demonstrated
- Enabling area-wide OSPF authentication (`area 0 authentication message-digest`)
- Per-interface MD5 key configuration (`ip ospf message-digest-key 1 md5`)
- Applying the key on both interfaces of a transit router (R2)
- Verifying MD5 authentication state (`show ip ospf interface`)

## Files
- `configure-ospf-authentication.pkt` - Packet Tracer topology