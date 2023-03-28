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


Luego de que lanzaron gpt4 logre esta observacion con el.


```shell
config
  address-object ipv4 Remote_Private_Network
    host-ip 10.253.253.0/24
  exit
  ike proposal IKE_Proposal
    encryption aes-256
    hash sha256
    dh-group group14
  exit
  ike policy IKE_Policy
    mode main
    proposal IKE_Proposal
    pre-shared-key ascii-text YOUR_PSK
  exit
  ike gateway IKE_Gateway
    address 200.87.192.36
    ike-policy IKE_Policy
    version ikev2
  exit
  ipsec proposal IPSEC_Proposal
    protocol esp
    encryption aes-256
    authentication sha256
  exit
  ipsec policy IPSEC_Policy
    proposal IPSEC_Proposal
    pfs disable
  exit
  ipsec vpn VPN_Tunnel
    ike-gateway IKE_Gateway
    ipsec-policy IPSEC_Policy
    bind-interface tunnel.1
  exit
exit
save config
```

La elección de una red privada depende de tus necesidades y de cuántos dispositivos necesitas en tu red. Una opción comúnmente utilizada para redes privadas es el rango de direcciones IP dentro de los bloques reservados para uso privado según el estándar RFC 1918. Estos bloques incluyen:

- 10.0.0.0/8 (10.0.0.0 - 10.255.255.255)
- 172.16.0.0/12 (172.16.0.0 - 172.31.255.255)
- 192.168.0.0/16 (192.168.0.0 - 192.168.255.255)

Una opción recomendada es utilizar una de las subredes dentro de estos rangos. Por ejemplo, puedes elegir una subred dentro del rango 10.0.0.0/8:

Si eliges utilizar la red privada 172.16.0.0/12, esto es lo que significa:

- La dirección de red es 172.16.0.0.
- El prefijo CIDR es /12, lo que indica que los primeros 12 bits son la parte de la red y los últimos 20 bits son para direcciones de host.
- La máscara de red (netmask) correspondiente a /12 es 255.240.0.0.
- El rango de direcciones IP para esta red privada es desde 172.16.0.1 hasta 172.31.255.254.
- La cantidad total de direcciones IP en este rango es 1,048,574 (2^20 - 2).

Este bloque es adecuado si necesitas una gran cantidad de direcciones IP para tus dispositivos internos. Sin embargo, es posible que no necesites un rango tan amplio para tu red interna. En su lugar, podrías seleccionar una subred más pequeña dentro de este rango, como 172.16.1.0/24, que te proporcionará 254 direcciones IP utilizables (172.16.1.1 - 172.16.1.254).

