# CCNA 2 Command Reference

## OSPF authentication - SHA256 (key chain)

key chain NetAcad
key 1
key-string NetSeckeystring
cryptographic-algorithm hmac-sha-256

interface g0/0/0
ip ospf authentication key-chain NetAcad


## OSPF authentication - MD5 (simpler/older)

router ospf 1
area 0 authentication message-digest

interface g0/0/0
ip ospf message-digest-key 1 md5 MD5pa55


## Force OSPF reconvergence

clear ip ospf process


## Role-based CLI (parser views)

aaa new-model
enable secret cisco12345
enable view root view (prompts for enable secret)

parser view admin1
secret admin1pass
commands exec include all show
commands exec include all config terminal
commands exec include all debug

parser view admin2
secret admin2pass
commands exec include all show

parser view tech
secret techpasswd
commands exec include show version
commands exec include show interfaces
commands exec include show ip interface brief
commands exec include show parser view

enable view admin1 switch into a view
show parser view current view
no parser view <name> delete a view


## AutoSecure (automated hardening)

auto secure

Interactively disables: finger, pad, udp/tcp small servers, cdp, bootp, http, source routing, gratuitous arp.
Per-interface: `no ip redirects`, `no ip proxy-arp`, `no ip unreachables`, `no ip directed-broadcast`, `no ip mask-reply`.
Also configures: AAA (`aaa new-model`, `aaa authentication login local_auth local`), login block-for, logging timestamps, uRPF.

## Verification

show ip ospf interface g0/0/0 look for "Cryptographic authentication" or "Message digest"
show running-config | section ospf
show running-config | section view
show parser view