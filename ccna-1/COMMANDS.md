# CCNA 1 Command Reference

## Mode navigation
| Command | Effect |
|---------|--------|
| `enable` | user -> privileged (`>` becomes `#`) |
| `configure terminal` | privileged -> global config |
| `exit` | back one level |
| `end` | back to privileged |
| `copy running-config startup-config` | save config |

## Basic device setup

hostname R1
no ip domain-lookup
ip domain-name netsec.com
banner motd $Unauthorized access!$
service password-encryption


## Interfaces

interface g0/0/1
ip address 192.168.1.1 255.255.255.0
no shutdown
interface vlan 1
ip default-gateway 192.168.1.1
interface range f0/2-24, g0/2
shutdown


## Passwords

enable secret cisco12345
security passwords min-length 10
line console 0
password ciscoconpa55
login
exec-timeout 5 0
logging synchronous
line vty 0 15
transport input ssh
login local


## Local users

username admin secret Adm1nP@55
username admin privilege 15 secret cisco12345


## SSH

crypto key zeroize rsa
crypto key generate rsa
ip ssh version 2
ip ssh time-out 90
ip ssh authentication-retries 2


## Login hardening

login block-for 180 attempts 4 within 120


## OSPF

router ospf 1
network 192.168.1.0 0.0.0.255 area 0
passive-interface g0/0/1


## Verification

show running-config
show ip interface brief
show ip route
show ip ospf neighbor
show ip ssh
show users
show running-config | include X
show running-config | section vty


## Testing

telnet 10.1.1.1
ssh -l admin 192.168.1.1
ping 10.1.1.2
ping 10.1.1.2 repeat 10