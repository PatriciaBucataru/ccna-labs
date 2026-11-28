\# Lab 02 - Configure Administrative Roles



Create role-based CLI views on routers to grant different privilege levels to different admins.



\## Topology

PC-A -> S1 -> R1 -> R2 -> R3 -> S3 -> PC-C



\## Skills demonstrated

\- Enabling AAA (`aaa new-model`)

\- Root view access (`enable view`)

\- Creating parser views (`parser view`)

\- Assigning view-specific commands (`commands exec include`)

\- Three-tier admin model: `admin1` (full), `admin2` (show-only), `tech` (limited show)

\- Verifying active view (`show parser view`)

\- Understanding IOS auto-adding parent commands when a specific subcommand is allowed



\## Files

\- `configure-administrative-roles.pkt` - Packet Tracer topology

