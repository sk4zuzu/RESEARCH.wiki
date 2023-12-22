# OpenNebula Virtual Router

## Glossary

| Term   |               | Meaning                              |
|--------|---------------|--------------------------------------|
| `DR`   | :arrow_right: | `Direct Routing`                     |
| `IPVS` | :arrow_right: | `IP Virtual Server`                  |
| `LB`   | :arrow_right: | `Load Balancer`                      |
| `LVS`  | :arrow_right: | `Linux Virtual Server`               |
| `NAT`  | :arrow_right: | `Network Address Translation`        |
| `NIC`  | :arrow_right: | `Network Interface Card`             |
| `NS`   | :arrow_right: | `Nameserver`                         |
| `VIP`  | :arrow_right: | `Virtual IP` or `Floating IP`        |
| `VM`   | :arrow_right: | `Virtual Machine`                    |
| `VNET` | :arrow_right: | `Virtual Network`                    |
| `VR`   | :arrow_right: | `Virtual Router`                     |
| `VRRP` | :arrow_right: | `Virtual Router Redundancy Protocol` |

## Introduction

The VR in OpenNebula is a solution to common problems regarding management of VNETs. The solution itself consists of two parts: the `VRouter Appliance` deployed as a set of VMs (which we describe here), then some crucial logic implemented inside the core of OpenNebula (`oned`, `OneGate` and `OneFlow` components).

There are several functionalities the VR brings:

- [`Keepalived/Failover`](#keepalivedfailover) High-Availability for the `VRouter Appliance` itself.
- [`Router4`](#router4) to fine control routing between your virtual networks.
- [`NAT4`](#nat4) so you can enable your private virtual networks to reach the Internet.
- [`HAProxy`](#haproxy) a robust layer4 (TCP) reverse-proxy/load-balancing solution.
- [`Keepalived/LVS`](#keepalivedlvs) so called layer4 switching, a high-performance load-balancing solution.
- [`SDNAT4`](#sdnat4) a public to private, private to public IP address mapping (SNAT + DNAT).
- [`DNS`](#dns) a DNS recursor (to provide DNS to isolated virtual networks).
- [`DHCP4`](#dhcp4) a simple DHCP server implementation (if the usual contextualization doesn't work for you).

## TL;DR

Upon creation a VR is just a resource in OpenNebula, it doesn't perform any networking-related errands by itself, you must instantiate `VRouter Appliance` virtual machines to make anything happen. Here's a procedure to get you started:

1. Download the `VRouter Appliance`:

```shell
```

2. Adjust the VM template to meet your needs:

```shell
```

3. Create VR instances:

```shell

```

## Keepalived/Failover

VRRP in Keepalived requires a stable network (preferably private), at least one network interface (NIC) and at least one `virtual_router_id` to operate. You can create 0, 1 or multiple `VRouter Appliance` instances, they are all attached to exactly the same VNETs and have exactly the same VM template contents (including the `CONTEXT` section).

:warning: **NOTE**: If you want to update multiple, existing VR instances, you have to do it one-by-one.

Upon instantiation OpenNebula (in addition to VM template contents) injects additional contextualization variables:

- `VROUTER_ID` just the id in OpenNebula's database to identify the VR.
- `VROUTER_KEEPALIVED_ID` it's the corresponding `virtual_router_id` used by VRRP.
- `ETHx_VROUTER_IP` a floating IP attached (if requested) to a specific NIC (for example `eth0`).

| Parameter                             | Default                        | Description                                         |
|---------------------------------------|--------------------------------|-----------------------------------------------------|
| `VROUTER_ID`                          | none                           | VR ID in OpenNebula database                        |
| `VROUTER_KEEPALIVED_ID`               | none                           | ID used as **virtual_router_id** (`1-255`)          |
| `VROUTER_KEEPALIVED_PASSWORD`         | none                           | Global VR password (`max 8 characters`)             |
| `ETHx_VROUTER_IP`                     | none                           | VIP for ethX                                        |
| `ETHx_VROUTER_MANAGEMENT`             | none                           | Set ethX a management interface (`YES/NO`)          |
| `ONEAPP_VROUTER_ETHx_VIP<0-9>`        | none                           | Extra VIPs for ethX                                 |
|                                       |                                |                                                     |
| `ONEAPP_VNF_KEEPALIVED_INTERFACES`    | all NICs                       | List of managed NICs (`<[!]ethX> ...`)              |
| `ONEAPP_VNF_KEEPALIVED_PASSWORD`      | VROUTER_KEEPALIVED_PASSWORD    | Global VR password (`max 8 characters`)             |
| `ONEAPP_VNF_KEEPALIVED_PRIORITY`      | `100`                          | Global VR numerical priority                        |
| `ONEAPP_VNF_KEEPALIVED_VRID`          | VROUTER_KEEPALIVED_ID          | ID used as **virtual_router_id** (`1-255`)          |
| `ONEAPP_VNF_KEEPALIVED_INTERVAL`      | `1`                            | Global advertising interval (`seconds`)             |
| `ONEAPP_VNF_KEEPALIVED_ETHx_PASSWORD` | ONEAPP_VNF_KEEPALIVED_PASSWORD | VR password for ethX (`max 8 characters`)           |
| `ONEAPP_VNF_KEEPALIVED_ETHx_PRIORITY` | ONEAPP_VNF_KEEPALIVED_PRIORITY | VR numerical priority for ethX                      |
| `ONEAPP_VNF_KEEPALIVED_ETHx_VRID`     | ONEAPP_VNF_KEEPALIVED_VRID     | ID used as **virtual_router_id** for ethX (`1-255`) |
| `ONEAPP_VNF_KEEPALIVED_ETHx_INTERVAL` | ONEAPP_VNF_KEEPALIVED_INTERVAL | Advertising interval for ethX (`seconds`)           |

## Router4

| Parameter                       | Default  | Description                               |
|---------------------------------|----------|-------------------------------------------|
| `ONEAPP_VNF_ROUTER4_ENABLED`    | `NO`     | Enable/Disable Router function (`YES/NO`) |
| `ONEAPP_VNF_ROUTER4_INTERFACES` | all NICs |  List of routed NICs (`<[!]ethX> ...`)    |

## NAT4

| Parameter                        | Default | Description                                            |
|----------------------------------|---------|--------------------------------------------------------|
| `ONEAPP_VNF_NAT4_ENABLED`        | `NO`    | Enable/Disable NAT function (`YES/NO`)                 |
| `ONEAPP_VNF_NAT4_INTERFACES_OUT` | no NICs | **Mandatory**: Outgoing NICs for NAT (`<[!]ethX> ...`) |

## HAProxy

| Parameter                                     | Default | Description                                                       |
|-----------------------------------------------|---------|-------------------------------------------------------------------|
| `ONEAPP_VNF_HAPROXY_ENABLED`                  | `NO`     | Enable/Disable HAProxy function (`YES/NO`)                       |
| `ONEAPP_VNF_HAPROXY_ONEGATE_ENABLED`          | `NO`     | Enable/Disable dynamic backends via OneGate (`YES/NO`)           |
| `ONEAPP_VNF_HAPROXY_INTERFACES`               | all NICs | List of NICs to listen on (`<[!]ethX> ...`)                      |
| `ONEAPP_VNF_HAPROXY_REFRESH_RATE`             | `30`     | Refresh rate between updates of the pool of backends (`seconds`) |
|                                               |          |                                                                  |
| `ONEAPP_VNF_HAPROXY_LB[0-9]_IP`               | none     | **Mandatory**: Load balanced IP address                          |
| `ONEAPP_VNF_HAPROXY_LB[0-9]_PORT`             | none     | **Mandatory**: IP port to specify connection                     |
| `ONEAPP_VNF_HAPROXY_LB[0-9]_SERVER[0-9]_HOST` | none     | Backend address (`IP or hostname`)                               |
| `ONEAPP_VNF_HAPROXY_LB[0-9]_SERVER[0-9]_PORT` | none     | Backend port                                                     |
|                                               |          |                                                                  |
| `ONEGATE_HAPROXY_LB[0-9]_IP`                  | none     | **Mandatory**: The load balanced IP address                      |
| `ONEGATE_HAPROXY_LB[0-9]_PORT`                | none     | **Mandatory**: The load balanced IP port                         |
| `ONEGATE_HAPROXY_LB[0-9]_SERVER_HOST`         | none     | Backend address (`IP or hostname`)                               |
| `ONEGATE_HAPROXY_LB[0-9]_SERVER_PORT`         | none     | Backend port                                                     |

```dosini
CONTEXT = [
  ...
  ONEAPP_VROUTER_ETH0_VIP0 = "10.2.11.200", # Override the first VIP statically.

  ONEAPP_VNF_HAPROXY_ENABLED         = "YES",
  ONEAPP_VNF_HAPROXY_ONEGATE_ENABLED = "YES", # Enable "dynamic" load-balancing.

  ONEAPP_VNF_HAPROXY_LB0_IP   = "<ONEAPP_VROUTER_ETH0_VIP0>", # Interpolate the first VIP.
  ONEAPP_VNF_HAPROXY_LB0_PORT = "80",
  ...
]
```

```shell
onegate vm update --data "ONEGATE_HAPROXY_LB0_IP=<ONEAPP_VROUTER_ETH0_VIP0>" # Interpolate the first VIP.
onegate vm update --data "ONEGATE_HAPROXY_LB0_PORT=80"
onegate vm update --data "ONEGATE_HAPROXY_LB0_SERVER_HOST=172.20.0.104"
onegate vm update --data "ONEGATE_HAPROXY_LB0_SERVER_PORT=8080"
```

## Keepalived/LVS

| Parameter                               | Default        | Description                                                          |
|-----------------------------------------|----------------|----------------------------------------------------------------------|
| `ONEAPP_VNF_LB_ENABLED`                 | `NO`           | Enable/Disable LB function (`YES/NO`)                                |
| `ONEAPP_VNF_LB_ONEGATE_ENABLED`         | `NO`           | Enable/Disable dynamic real servers via OneGate (`YES/NO`)           |
| `ONEAPP_VNF_LB_INTERFACES`              | all NICs       | List of NICs to listen on (`<[!]ethX> ...`)                          |
| `ONEAPP_VNF_LB_REFRESH_RATE`            | `30`           | Refresh rate between updates of the pool of real servers (`seconds`) |
| `ONEAPP_VNF_LB_FWMARK_OFFSET`           | `10000`        | Default starting firewall mark for LVS/IPVS                          |
|                                         |                |                                                                      |
| `ONEAPP_VNF_LB[0-9]_IP`                 | none           | **Mandatory**: Load balanced IP address                              |
| `ONEAPP_VNF_LB[0-9]_PORT`               | none           | **Mandatory**: IP port to specify connection                         |
| `ONEAPP_VNF_LB[0-9]_PROTOCOL`           | `UDP`          | IP protocol to specify connection (`TCP or UDP`)                     |
| `ONEAPP_VNF_LB[0-9]_METHOD`             | `NAT`          | LVS/IPVS method (`NAT or DR`)                                        |
| `ONEAPP_VNF_LB[0-9]_SCHEDULER`          | `wlc`          | LVS/IPVS scheduler                                                   |
| `ONEAPP_VNF_LB[0-9]_SERVER[0-9]_HOST`   | none           | Real server address (`IP or hostname`)                               |
| `ONEAPP_VNF_LB[0-9]_SERVER[0-9]_PORT`   | none           | Real server port                                                     |
| `ONEAPP_VNF_LB[0-9]_SERVER[0-9]_WEIGHT` | `1`            | Real server weight                                                   |
| `ONEAPP_VNF_LB[0-9]_SERVER[0-9]_ULIMIT` | `0` (disabled) | Real server upper limit on connections                               |
| `ONEAPP_VNF_LB[0-9]_SERVER[0-9]_LLIMIT` | `0` (disabled) | Real server lower limit on connections                               |
|                                         |                |                                                                      |
| `ONEGATE_LB[0-9]_IP`                    | none           | **Mandatory**: The load balanced IP address                          |
| `ONEGATE_LB[0-9]_PORT`                  | none           | **Mandatory**: The load balanced IP port                             |
| `ONEGATE_LB[0-9]_SERVER_HOST`           | none           | Real server address (`IP or hostname`)                               |
| `ONEGATE_LB[0-9]_SERVER_PORT`           | none           | Real server port                                                     |
| `ONEGATE_LB[0-9]_SERVER_WEIGHT`         | `1`            | Real server weight                                                   |
| `ONEGATE_LB[0-9]_SERVER_ULIMIT`         | `0` (disabled) | Real server upper limit on connections                               |
| `ONEGATE_LB[0-9]_SERVER_LLIMIT`         | `0` (disabled) | Real server lower limit on connections                               |

```dosini
CONTEXT = [
  ...
  ONEAPP_VROUTER_ETH0_VIP0 = "10.2.11.200", # Override the first VIP statically.

  ONEAPP_VNF_LB_ENABLED         = "YES",
  ONEAPP_VNF_LB_ONEGATE_ENABLED = "YES", # Enable "dynamic" load-balancing.

  ONEAPP_VNF_LB0_IP        = "<ONEAPP_VROUTER_ETH0_VIP0>", # Interpolate the first VIP.
  ONEAPP_VNF_LB0_PORT      = "80",
  ONEAPP_VNF_LB0_PROTOCOL  = "TCP",
  ONEAPP_VNF_LB0_METHOD    = "NAT",
  ONEAPP_VNF_LB0_SCHEDULER = "rr", # "Round-robin".
  ...
]
```

```shell
onegate vm update --data "ONEGATE_LB0_IP=<ONEAPP_VROUTER_ETH0_VIP0>" # Interpolate the first VIP.
onegate vm update --data "ONEGATE_LB0_PORT=80"
onegate vm update --data "ONEGATE_LB0_SERVER_HOST=172.20.0.104"
onegate vm update --data "ONEGATE_LB0_SERVER_PORT=8080"
```

## SDNAT4

| Parameter                        | Default | Description                                                                  |
|----------------------------------|---------|------------------------------------------------------------------------------|
| `ONEAPP_VNF_SDNAT4_ENABLED`      | `NO`    | Enable/Disable SNAT/DNAT function (`YES/NO`)                                 |
| `ONEAPP_VNF_SDNAT4_INTERFACES`   | none    | **Mandatory**: List of NICs among which to detect mappings (`<[!]ethX> ...`) |
| `ONEAPP_VNF_SDNAT4_REFRESH_RATE` | `30`    | Refresh rate between updates of the mapping rules (`seconds`)                |

## DNS

| Parameter                         | Default  | Description                                                                      |
|-----------------------------------|----------|----------------------------------------------------------------------------------|
| `ONEAPP_VNF_DNS_ENABLED`          | `NO`     | Enable/Disable DNS function (`YES/NO`)                                           |
| `ONEAPP_VNF_DNS_INTERFACES`       | all NICs | List of NICs to listen on (`<[!]ethX> ...`)                                      |
| `ONEAPP_VNF_DNS_MAX_CACHE_TTL`    | `3600`   | Maximum caching time (`seconds`)                                                 |
| `ONEAPP_VNF_DNS_USE_ROOTSERVERS`  | `YES`    | Use root name servers directly (`YES/NO`)                                        |
| `ONEAPP_VNF_DNS_NAMESERVERS`      | none     | List of upstream NSs to forward queries to (`<IP>[@<PORT>] ...`)                 |
| `ONEAPP_VNF_DNS_UPSTREAM_TIMEOUT` | `1128`   | Upstream NS connection timeout (`milliseconds`)                                  |
| `ONEAPP_VNF_DNS_ALLOWED_NETWORKS` | none     | Client networks from which is allowed to make queries (`<network>/<prefix> ...`) |
| `ONEAPP_VNF_DNS_TCP_DISABLED`     | `NO`     | Enable/Disable service over TCP (`YES/NO`)                                       |
| `ONEAPP_VNF_DNS_UDP_DISABLED`     | `NO`     | Enable/Disable service over UDP (`YES/NO`)                                       |

## DHCP4

| Parameter                           | Default  | Description                                                       |
|-------------------------------------|----------|-------------------------------------------------------------------|
| `ONEAPP_VNF_DHCP4_ENABLED`          | `NO`     | Enable/Disable DHCP4 function (`YES/NO`)                          |
| `ONEAPP_VNF_DHCP4_INTERFACES`       | all NICs | List of NICs to listen on (`<[!]ethX> ...`)                       |
| `ONEAPP_VNF_DHCP4_AUTHORITATIVE`    | `YES`    | Server authoritativity (`YES/NO`)                                 |
| `ONEAPP_VNF_DHCP4_LEASE_TIME`       | `3600`   | DHCP lease time (`seconds`)                                       |
| `ONEAPP_VNF_DHCP4_DNS`              | none     | Default nameservers (`IP address`)                                |
| `ONEAPP_VNF_DHCP4_GATEWAY`          | none     | Default gateway (`IP address`)                                    |
| `ONEAPP_VNF_DHCP4_MAC2IP_ENABLED`   | `YES`    | Enable/Disable MAC-to-IP translation (`YES/NO`)                   |
| `ONEAPP_VNF_DHCP4_MAC2IP_MACPREFIX` | `02:00`  | 2-bytes OpenNebula MAC prefix for MAC-to-IP translation           |
|                                     |          |                                                                   |
| `ONEAPP_VNF_DHCP4_ETHx`             | none     | Custom interface subnet/pool range (`<CIDR>:<start IP>-<end IP>`) |
| `ONEAPP_VNF_DHCP4_ETHx_DNS`         | none     | Custom interface pool DNS (`<IP> ...`)                            |
| `ONEAPP_VNF_DHCP4_ETHx_GATEWAY`     | none     | Custom interface pool gateway (`<IP> ...`)                        |
| `ONEAPP_VNF_DHCP4_ETHx_MTU`         | none     | Custom interface pool MTU option (`number`)                       |