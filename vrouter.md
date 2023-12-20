# OpenNebula Virtual Router

The `Virtual Router` in OpenNebula is a solution to common problems regarding management of virtual networks. The solution itself consists of two parts: the `VRouter appliance` deployed as a set of virtual machines (which we describe here), and some crucial logic implemented inside the core of OpenNebula (`oned`, `OneGate` and `OneFlow` components).

There are several functionalities `Virtual Router` brings:

- [`Keepalived/Failover`](#keepalivedfailover) High-Availability for the `VRouter appliance` itself.
- `Router4` to fine control routing between your virtual networks.
- `NAT4` so you can enable your private virtual networks to reach the Internet.
- `HAProxy` a robust layer4 (TCP) reverse-proxy/load-balancing solution.
- `Keepalived/LVS` so called layer4 switching, a high-performance load-balancing solution.
- `SDNAT4` a public to private, private to public IP address mapping (SNAT + DNAT).
- `DHCP4` a simple DHCP server implementation (if the usual contextualization doesn't work for you).
- `DNS` a DNS recursor (to provide DNS to isolated virtual networks).

## TL;DR

Upon creation a `Virtual Router` is just a resource in OpenNebula it doesn't perform any networking tasks, you must instantiate `VRouter appliance` virtual machines to make anything happen.

## Keepalived/Failover
