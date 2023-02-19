chrome-extension://gphandlahdpffmccakmbngmbjnjiiahp/https://kb.hillstonenet.com/en/wp-content/uploads/2016/08/IKEv2-IPsec-VPN-in-StoneOS.pdf

```bash
ikev2 proposal "proposalv2"
exit 
ikev2 ipsec-proposal "proposalv2.1"
exit
ikev2 peer "peerv2" 
    interface ethernet0/1
    match-peer "181.188.128.236" 
    ikev2-proposal "proporsalv2"
    local-id fqdn "servisofts.com"
    ikev2-profile "v2" 
        remote id fqdn "ganadero.com"
        remote key test123
        traffic-selector src subnet 192.168.1.0/24
        traffic-selector dst subnet 192.168.2.0/24
    exit
exit
tunnel ipsec "servisofts.com" ikev2 sa-index 1 
    ikev2-peer "peerv2"
    ipsec-proposal "proposalv2"
    auto-connect
exit
interface ethernet0/0 local
    zone "trust" 
    ip address 192.168.1.12 55.255.255.0
    manage ssh
    manage ping
    manage snmp
    manage https
exit
interface ethernet0/1
    zone "untrust" 
    ipaddress 10.86.207.213 255.255.255.0 
    manage ping 
    manage ssh
    manage https
exit
interface tunnel1
    zone "untrust"
    tunnelikev2 "v2" 
exit
ip vrouter "trust-vr" 
    ip route 0.0.0.0/0 10.86.207.1
    ip route 192.168.2.0/24 "tunnel1"
exit
```