# OpenNebula Virtual Router

The `Virtual Router` in OpenNebula is a solution to common problems regarding management of virtual networks. The solution itself consists of two parts: the `VRouter appliance` deployed as a set of virtual machines (which we are describing here), and some important logic implemented inside the core of OpenNebula (`oned`, `OneGate` and `OneFlow` components).

There are several functionalities `Virtual Router` brings:

- `DHCP4` a simple DHCP server implementation (if the usual contextualization doesn't work for you).
- `DNS` a DNS recursor (to provide DNS to isolated virtual networks).
- `HAProxy` a robust layer4 (TCP) reverse-proxy/load-balancing solution.
- `Keepalived/Failover` High-Availability for the `VRouter appliance` itself.
- `Keepalived/LVS` so called layer4 switching, a high-performance load-balancing solution.
- `NAT4` so you can enable your private virtual networks to reach the Internet.
- `Router4` to fine control routing between your virtual networks.
- `SDNAT4` a public to private, private to public IP address mapping (SNAT + DNAT).

