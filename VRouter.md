[//]: # ( vim: set wrap : )

# ASD

# OpenNebula Virtual Router

## Glossary

| Term   | Meaning                               |
|--------|---------------------------------------|
| `AR`   | `Address Range`                       |
| `DHCP` | `Dynamic Host Configuration Protocol` |
| `DR`   | `Direct Routing`                      |
| `IPVS` | `IP Virtual Server`                   |
| `LB`   | `Load Balancer`                       |
| `LVS`  | `Linux Virtual Server`                |
| `MAC`  | `Medium Access Control`               |
| `NAT`  | `Network Address Translation`         |
| `NIC`  | `Network Interface Card`              |
| `NS`   | `Nameserver`                          |
| `SN`   | `Subnet`                              |
| `VIP`  | `Virtual IP` or `Floating IP`         |
| `VM`   | `Virtual Machine`                     |
| `VNET` | `Virtual Network`                     |
| `VR`   | `Virtual Router`                      |
| `VRRP` | `Virtual Router Redundancy Protocol`  |

## Introduction

The VR in OpenNebula is a solution to common problems regarding management of VNETs. The solution itself consists of two parts: the `Service Virtual Router` deployed as a set of VMs (which we describe here), then some crucial logic implemented inside the core of OpenNebula (`oned`, `OneGate` and `OneFlow` components).

There are several featurealities the VR brings:

- [`Keepalived/Failover`](#keepalivedfailover) High-Availability for the `Service Virtual Router` itself.
- [`Router4`](#router4) to fine control routing between your virtual networks.
- [`NAT4`](#nat4) so you can enable your private virtual networks to reach the Internet.
- [`HAProxy`](#haproxy) a robust layer4 (TCP) reverse-proxy/load-balancing solution.
- [`Keepalived/LVS`](#keepalivedlvs) so called layer4 switching, a high-performance load-balancing solution.
- [`SDNAT4`](#sdnat4) a public to private, private to public IP address mapping (SNAT + DNAT).
- [`DNS`](#dns) a DNS recursor (to provide DNS to isolated virtual networks).
- [`DHCP4`](#dhcp4) a DHCP server implementation (if the usual contextualization doesn't work for you).

## TL;DR

Upon creation a VR is just a resource in OpenNebula, it doesn't perform any networking-related errands by itself, you must instantiate `Service Virtual Router` virtual machines to make anything happen. Here's a procedure to get you started:

1. Download the `Service Virtual Router`:

   ```shell
   $ onemarketapp export 'Service Virtual Router' vr1 --datastore default
   IMAGE
       ID: 0
   VMTEMPLATE
       ID: 0
   ```

2. Adjust the VM template to meet your needs:

   ```shell
   $ onetemplate update vr1
   ...
   ```

3. Create the VR:

   ```shell
   $ onevrouter create <<'EOF'
   NAME = "vr1"
   NIC = [
     NETWORK = "public",
     FLOATING_IP = "YES",
     FLOATING_ONLY = "YES" ]
   NIC = [
     NETWORK = "private",
     FLOATING_IP = "YES",
     FLOATING_ONLY = "NO" ]
   EOF
   ID: 0
   ```

4. Create VR instances:

   ```shell
   $ onevrouter instantiate vr1 vr1 --multiple 2
   ...
   ```

## OpenRC

Each feature of the VR is represented by an OpenRC service. There are two types of such services, some are one-shot line `NAT4`,
and others are daemons like `SDNAT4` or `HAProxy`.

To list all running services:

```shell
$ rc-status
Runlevel: default
 keepalived                                       [  started  ]
 one-failover                                     [  started  ]
 haveged                                          [  started  ]
 crond                                            [  started  ]
 qemu-guest-agent                                 [  started  ]
 sshd                                             [  started  ]
 acpid                                            [  started  ]
Dynamic Runlevel: hotplugged
Dynamic Runlevel: needed/wanted
 sysfs                                            [  started  ]
 udev                                             [  started  ]
 fsck                                             [  started  ]
 root                                             [  started  ]
 localmount                                       [  started  ]
 udev-trigger                                     [  started  ]
 udev-settle                                      [  started  ]
Dynamic Runlevel: manual
 iptables                                         [  started  ]
 one-lvs                                          [  started  ]
 one-sdnat4                                       [  started  ]
 one-dhcp4                                        [  started  ]
 one-dns                                          [  started  ]
 one-haproxy                                      [  started  ]
 kea-dhcp4                            [  started 00:12:34 (0) ]
 one-nat4                                         [  started  ]
 unbound                                          [  started  ]
 one-context-reconfigure                          [  started  ]
 one-router4                                      [  started  ]
 haproxy                                          [  started  ]
 one-context-reconfigure-delayed                  [  started  ]
```

To start/stop/restart a service:

```shell
$ rc-service one-feature stop
$ rc-service one-feature start
$ rc-service one-feature restart
```

| OpenRC Service | Type      | Runlevel  | Config Path (INPUT)        | Config Path (OUTPUT)              | Log Path                                  |
|----------------|-----------|-----------|----------------------------|-----------------------------------|-------------------------------------------|
| `keepalived`   | `daemon`  | `default` | `/etc/keepalived/` (dir)   |                                   | `/var/log/messages`                       |
| `one-failover` | `daemon`  | `default` | `/run/one-context/one_env` |                                   | `/var/log/one-appliance/one-failover.log` |
| `one-lvs`      | `daemon`  | `manual`  | `/run/one-context/one_env` | `/etc/keepalived/conf.d/lvs.conf` | `/var/log/one-appliance/one-lvs.log`      |
|                |           |           |                            |                                   |                                           |
| `one-router4`  | `oneshot` | `manual`  | `/run/one-context/one_env` | `/etc/sysctl.d/98-Router4.conf`   | `/var/log/one-appliance/one-router4.log`  |
|                |           |           |                            |                                   |                                           |
| `iptables`     | `oneshot` | `manual`  | `/etc/iptables/` (dir)     | `/etc/iptables/` (dir)            | `/var/log/messages`                       |
| `one-nat4`     | `oneshot` | `manual`  | `/run/one-context/one_env` | (iptables -t nat)                 | `/var/log/one-appliance/one-nat4.log`     |
| `one-sdnat4`   | `daemon`  | `manual`  | `/run/one-context/one_env` | (iptables -t nat)                 | `/var/log/one-appliance/one-sdnat4.log`   |
|                |           |           |                            |                                   |                                           |
| `haproxy`      | `daemon`  | `manual`  | `/etc/haproxy/` (dir)      |                                   | `/var/log/messages`                       |
| `one-haproxy`  | `daemon`  | `manual`  | `/run/one-context/one_env` | `/etc/haproxy/` (dir)             | `/var/log/one-appliance/one-haproxy.log`  |
|                |           |           |                            |                                   |                                           |
| `unbound`      | `daemon`  | `manual`  | `/etc/unbound/` (dir)      |                                   | `/var/log/unbound/` (dir)                 |
| `one-dns`      | `daemon`  | `manual`  | `/run/one-context/one_env` | `/etc/unbound/` (dir)             | `/var/log/one-appliance/one-dns.log`      |
|                |           |           |                            |                                   |                                           |
| `kea-dhcp4`    | `daemon`  | `manual`  | `/etc/kea/` (dir)          |                                   | `/var/log/kea/` (dir)                     |
| `one-dhcp4`    | `daemon`  | `manual`  | `/run/one-context/one_env` | `/etc/kea/` (dir)                 | `/var/log/one-appliance/one-dhcp4.log`    |

> [!NOTE]
> Services prefixed with **one-** have been designed to automatically manage their counterparts (if present), so for example stopping `one-haproxy` automatically stops the `haproxy` service as well, etc.

## Contextualization

Each feature of the VR goes through three lifecycle steps:

| Step        | Frequency   | Log Path                               | Description                                          |
|-------------|-------------|----------------------------------------|------------------------------------------------------|
| `install`   | `once`      | `/var/log/one-appliance/install.log`   | Install required software and render OpenRC scripts. |
| `configure` | `recurring` | `/var/log/one-appliance/configure.log` | Render **static** configuration files.               |
| `bootstrap` | `recurring` | `/var/log/one-appliance/bootstrap.log` | Apply final configuration (unused for the VR).       |

> [!NOTE]
> The `install` stage is executed during image build, only **once**.

> [!NOTE]
> The `configure` and `bootstrap` stages are executed every time (re)contextualization happens, i.e. on occasions like: initial deployment, reboot, context modification, NIC attach, etc.

> [!NOTE]
> During (re)contextualization the `one-contextd` daemon creates (among others) the `/run/one-context/one_env` file, which is then loaded for each of the OpenRC services as environment variables (configuration).

## Keepalived/Failover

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

VRRP in Keepalived requires a stable network (preferably private), at least one network interface (NIC) and at least one `virtual_router_id` to operate. You can create 0, 1 or multiple `Service Virtual Router` instances, they are all attached to exactly the same VNETs and have exactly the same VM template contents (including the `CONTEXT` section).

> [!NOTE]
> If you want to update multiple, existing VR instances, you have to do it one-by-one.

Upon instantiation OpenNebula (in addition to VM template contents) injects additional context variables:

- `VROUTER_ID` just the id in OpenNebula's database to identify the VR.
- `VROUTER_KEEPALIVED_ID` it's the corresponding `virtual_router_id` used by VRRP.
- `ETHx_VROUTER_IP` a "floating IP" attached (if requested) to a specific NIC.

> [!NOTE]
>  The "floating IP" can be attached by adding `FLOATING_IP = "YES"` to a NIC section inside the VR instance template (`NIC = [ ..., FLOATING_IP = "YES", ... ]`).

> [!NOTE]
> Since OpenNebula 6.8.2+ there is a related feature "floating only", i.e. `FLOATING_ONLY = "YES"` attached to a NIC section (`NIC = [ ..., FLOATING_ONLY = "YES", ... ]`). When enabled, VR gets the VIP, but no other IP addresses are taken from the AR (this is ideal for **public** VNETs).

## Router4

| Parameter                       | Default  | Description                              |
|---------------------------------|----------|------------------------------------------|
| `ONEAPP_VNF_ROUTER4_ENABLED`    | `YES`    | Enable/Disable Router feature (`YES/NO`) |
| `ONEAPP_VNF_ROUTER4_INTERFACES` | all NICs | List of routed NICs (`<[!]ethX> ...`)    |

This feature selectively controls IP forwarding via `sysctl`.

For exaxmple, when three NICs (`eth0`, `eth1`, `eth2`) are attached to a VR:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_ROUTER4_ENABLED    = "YES",
  ONEAPP_VNF_ROUTER4_INTERFACES = "eth0 eth1", # same as "!eth2"
  ...
]
```

Gives:

```shell
$ cat /etc/sysctl.d/98-Router4.conf
net.ipv4.ip_forward = 0
net.ipv4.conf.all.forwarding = 0
net.ipv4.conf.default.forwarding = 0
net.ipv4.conf.eth0.forwarding = 1
net.ipv4.conf.eth1.forwarding = 1
net.ipv4.conf.eth2.forwarding = 0
```

## NAT4

| Parameter                        | Default | Description                                            |
|----------------------------------|---------|--------------------------------------------------------|
| `ONEAPP_VNF_NAT4_ENABLED`        | `NO`    | Enable/Disable NAT feature (`YES/NO`)                  |
| `ONEAPP_VNF_NAT4_INTERFACES_OUT` | no NICs | **Mandatory**: Outgoing NICs for NAT (`<[!]ethX> ...`) |

This feature enables MASQUERADE in the POSTROUTING chain in `iptables`.

For example, when three NICs (`eth0`, `eth1`, `eth2`) are attached to a VR:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_NAT4_ENABLED        = "YES",
  ONEAPP_VNF_NAT4_INTERFACES_OUT = "eth0", # same as "!eth1 !eth2"
  ...
]
```

Gives:

```shell
$ iptables -t nat -vnL NAT4
Chain NAT4 (1 references)
 pkts bytes target     prot opt in     out     source               destination
12345 6789K MASQUERADE  0    --  *      eth0    0.0.0.0/0            0.0.0.0/0
```

## HAProxy

| Parameter                                     | Default  | Description                                                      |
|-----------------------------------------------|----------|------------------------------------------------------------------|
| `ONEAPP_VNF_HAPROXY_ENABLED`                  | `NO`     | Enable/Disable HAProxy feature (`YES/NO`)                        |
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

To define a **static** LB:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_HAPROXY_ENABLED         = "YES",
  ONEAPP_VNF_HAPROXY_ONEGATE_ENABLED = "NO", # Disable "dynamic" load-balancing.

  ONEAPP_VNF_HAPROXY_LB0_IP   = "<ONEAPP_VROUTER_ETH0_VIP0>", # Interpolate the first VIP (assuming `ETH0_VROUTER_IP` has been defined).
  ONEAPP_VNF_HAPROXY_LB0_PORT = "80",

  ONEGATE_VNF_HAPROXY_LB0_SERVER0_HOST = "172.20.0.104",
  ONEGATE_VNF_HAPROXY_LB0_SERVER0_PORT = "8080",
  ...
]
```

To define a **dynamic** LB:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_HAPROXY_ENABLED         = "YES",
  ONEAPP_VNF_HAPROXY_ONEGATE_ENABLED = "YES", # Enable "dynamic" load-balancing.

  ONEAPP_VNF_HAPROXY_LB0_IP   = "<ONEAPP_VROUTER_ETH0_VIP0>", # Interpolate the first VIP (assuming `ETH0_VROUTER_IP` has been defined).
  ONEAPP_VNF_HAPROXY_LB0_PORT = "80",
  ...
]
```

To dynamically add a backend, execute from inside of the backend VM:

```shell
$ onegate vm update --data "ONEGATE_HAPROXY_LB0_IP=<ONEAPP_VROUTER_ETH0_VIP0>" # Interpolate the first VIP.
$ onegate vm update --data "ONEGATE_HAPROXY_LB0_PORT=80"
$ onegate vm update --data "ONEGATE_HAPROXY_LB0_SERVER_HOST=172.20.0.104"
$ onegate vm update --data "ONEGATE_HAPROXY_LB0_SERVER_PORT=8080"
```

> [!NOTE]
> The `ONEGATE_HAPROXY_LB0_IP` / `ONEGATE_HAPROXY_LB0_PORT` pair **must** match `ONEAPP_VNF_HAPROXY_LB0_IP` / `ONEAPP_VNF_HAPROXY_LB0_PORT`, otherwise HAProxy will **not** be dynamically reconfigured.

> [!NOTE]
> Backend VMs **must** have the `CONTEXT = [ ..., BACKEND = "YES", ... ]` setting defined, otherwise HAProxy will **not** be reconfigured.

> [!NOTE]
> Both VR and backends **must** be attached to the same VNET, either **directly** or **nested** via a [`reservation`](https://docs.opennebula.io/stable/management_and_operations/network_management/self_provision.html#reservations).

> [!NOTE]
> You can define backends statically and dynamically at the same time, they will be merged together.

## Keepalived/LVS

| Parameter                               | Default        | Description                                                          |
|-----------------------------------------|----------------|----------------------------------------------------------------------|
| `ONEAPP_VNF_LB_ENABLED`                 | `NO`           | Enable/Disable LB feature (`YES/NO`)                                 |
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

To define a **static** LB:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_LB_ENABLED         = "YES",
  ONEAPP_VNF_LB_ONEGATE_ENABLED = "NO", # Disable "dynamic" load-balancing.

  ONEAPP_VNF_LB0_IP        = "<ONEAPP_VROUTER_ETH0_VIP0>", # Interpolate the first VIP (assuming `ETH0_VROUTER_IP` has been defined).
  ONEAPP_VNF_LB0_PORT      = "80",
  ONEAPP_VNF_LB0_PROTOCOL  = "TCP",
  ONEAPP_VNF_LB0_METHOD    = "NAT",
  ONEAPP_VNF_LB0_SCHEDULER = "rr", # "Round-robin".

  ONEGATE_VNF_LB0_SERVER0_HOST = "172.20.0.104",
  ONEGATE_VNF_LB0_SERVER0_PORT = "8080",
  ...
]
```

To define a **dynamic** LB:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_LB_ENABLED         = "YES",
  ONEAPP_VNF_LB_ONEGATE_ENABLED = "YES", # Enable "dynamic" load-balancing.

  ONEAPP_VNF_LB0_IP        = "<ONEAPP_VROUTER_ETH0_VIP0>", # Interpolate the first VIP (assuming `ETH0_VROUTER_IP` has been defined).
  ONEAPP_VNF_LB0_PORT      = "80",
  ONEAPP_VNF_LB0_PROTOCOL  = "TCP",
  ONEAPP_VNF_LB0_METHOD    = "NAT",
  ONEAPP_VNF_LB0_SCHEDULER = "rr", # "Round-robin".
  ...
]
```

To dynamically add a backend, execute from inside of the backend VM:

```shell
$ onegate vm update --data "ONEGATE_LB0_IP=<ONEAPP_VROUTER_ETH0_VIP0>" # Interpolate the first VIP.
$ onegate vm update --data "ONEGATE_LB0_PORT=80"
$ onegate vm update --data "ONEGATE_LB0_SERVER_HOST=172.20.0.104"
$ onegate vm update --data "ONEGATE_LB0_SERVER_PORT=8080"
```

> [!NOTE]
> The `ONEGATE_LB0_IP` / `ONEGATE_LB0_PORT` pair **must** match `ONEAPP_VNF_LB0_IP` / `ONEAPP_VNF_LB0_PORT`, otherwise LVS will **not** be dynamically reconfigured.

> [!NOTE]
> Backend VMs **must** have the `CONTEXT = [ ..., BACKEND = "YES", ... ]` setting defined, otherwise LVS will **not** be reconfigured.

> [!NOTE]
> Both VR and backends **must** be attached to the same VNET, either **directly** or **nested** via a [`reservation`](https://docs.opennebula.io/stable/management_and_operations/network_management/self_provision.html#reservations).

> [!NOTE]
> You can define backends statically and dynamically at the same time, they will be merged together.

## SDNAT4

| Parameter                        | Default | Description                                                                  |
|----------------------------------|---------|------------------------------------------------------------------------------|
| `ONEAPP_VNF_SDNAT4_ENABLED`      | `NO`    | Enable/Disable SNAT/DNAT feature (`YES/NO`)                                  |
| `ONEAPP_VNF_SDNAT4_INTERFACES`   | none    | **Mandatory**: List of NICs among which to detect mappings (`<[!]ethX> ...`) |
| `ONEAPP_VNF_SDNAT4_REFRESH_RATE` | `30`    | Refresh rate between updates of the mapping rules (`seconds`)                |

This feature maps (1:1) **public** IP addresses to **private** IP addresses, defining both SNAT and DNAT rules in `iptables`.

For example, when three NICs (`eth0`, `eth1`, `eth2`) are attached to a VR:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_SDNAT4_ENABLED    = "YES",
  ONEAPP_VNF_SDNAT4_INTERFACES = "eth0 eth1", # same as "!eth2"
  ...
]
```

And a special `NIC_ALIAS` section is added to the backend VM's template:

```shell
$ onevm nic-attach backend_VM_name_or_ID <<'EOF'
NIC_ALIAS = [
  NETWORK_ID = "0", # ID of the 10.2.11.0/24 VNET.
  PARENT     = "NIC0",
  EXTERNAL   = "YES" ] # Must be set to "YES" to enable SDNAT4 mapping.
EOF
```

Gives:

```shell
$ iptables -t nat -vnL DNAT4
Chain DNAT4 (1 references)
 pkts bytes target     prot opt in     out     source               destination
    1    12 DNAT       0    --  *      *       0.0.0.0/0            10.2.11.201          to:172.20.0.128
$ iptables -t nat -vnL SNAT4
Chain SNAT4 (1 references)
 pkts bytes target     prot opt in     out     source               destination
    1    34 SNAT       0    --  *      *       172.20.0.128         0.0.0.0/0            to:10.2.11.201
```

Where `10.2.11.201` is considered **public** and is defined on the **lo** NIC inside the master VR instance:

```shell
$ ip addr show lo
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 10.2.11.201/32 scope global SDNAT4
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
```

Connecting to `10.2.11.201` should forward all packets for all protocols, both ways:

```shell
$ ssh root@10.2.11.201 ip addr show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 02:00:ac:14:00:80 brd ff:ff:ff:ff:ff:ff
    inet 172.20.0.128/24 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::acff:fe14:80/64 scope link
       valid_lft forever preferred_lft forever
```

## DNS

| Parameter                         | Default  | Description                                                                      |
|-----------------------------------|----------|----------------------------------------------------------------------------------|
| `ONEAPP_VNF_DNS_ENABLED`          | `NO`     | Enable/Disable DNS feature (`YES/NO`)                                            |
| `ONEAPP_VNF_DNS_INTERFACES`       | all NICs | List of NICs to listen on (`<[!]ethX> ...`)                                      |
| `ONEAPP_VNF_DNS_MAX_CACHE_TTL`    | `3600`   | Maximum caching time (`seconds`)                                                 |
| `ONEAPP_VNF_DNS_USE_ROOTSERVERS`  | `YES`    | Use root name servers directly (`YES/NO`)                                        |
| `ONEAPP_VNF_DNS_NAMESERVERS`      | none     | List of upstream NSs to forward queries to (`<IP>[@<PORT>] ...`)                 |
| `ONEAPP_VNF_DNS_UPSTREAM_TIMEOUT` | `1128`   | Upstream NS connection timeout (`milliseconds`)                                  |
| `ONEAPP_VNF_DNS_ALLOWED_NETWORKS` | all SNs  | Client networks from which is allowed to make queries (`<network>/<prefix> ...`) |
| `ONEAPP_VNF_DNS_TCP_DISABLED`     | `NO`     | Enable/Disable service over TCP (`YES/NO`)                                       |
| `ONEAPP_VNF_DNS_UDP_DISABLED`     | `NO`     | Enable/Disable service over UDP (`YES/NO`)                                       |

This feature implements a DNS recursor, the main use case of it would be to provide DNS to VMs running inside an isolated (no Internet access), **private** VNET.

For example to enable the recursor on a `172.20.0.0/24` VNET:

```dosini
CONTEXT = [
  ...
  ONEAPP_VROUTER_ETH1_VIP0 = "172.20.0.123",
  ...
  ONEAPP_VNF_DNS_ENABLED         = "YES",
  ONEAPP_VNF_DNS_INTERFACES      = "eth1",
  ONEAPP_VNF_DNS_MAX_CACHE_TTL   = "",
  ONEAPP_VNF_DNS_USE_ROOTSERVERS = "YES",
  ...
]
```

The `172.20.0.0/24` VNET **should** have `DNS` parameter set to `172.20.0.123` (VIP).

```shell
$ onevnet show private -j | jq -r .VNET.TEMPLATE.DNS
172.20.0.123
```

The backend VM **should** inherit the DNS setting:

```dosini
CONTEXT = [
  ...
  ETH0_DNS = "172.20.0.123",
  ...
]
```

## DHCP4

| Parameter                           | Default  | Description                                                       |
|-------------------------------------|----------|-------------------------------------------------------------------|
| `ONEAPP_VNF_DHCP4_ENABLED`          | `NO`     | Enable/Disable DHCP4 feature (`YES/NO`)                           |
| `ONEAPP_VNF_DHCP4_INTERFACES`       | all NICs | List of NICs to listen on (`<[!]ethX> ...`)                       |
| `ONEAPP_VNF_DHCP4_AUTHORITATIVE`    | `YES`    | Server authoritativity (`YES/NO`)                                 |
| `ONEAPP_VNF_DHCP4_LEASE_TIME`       | `3600`   | DHCP lease time (`seconds`)                                       |
| `ONEAPP_VNF_DHCP4_DNS`              | none     | Default nameserver (`IP address`)                                 |
| `ONEAPP_VNF_DHCP4_GATEWAY`          | none     | Default gateway (`IP address`)                                    |
| `ONEAPP_VNF_DHCP4_MAC2IP_ENABLED`   | `YES`    | Enable/Disable MAC-to-IP translation (`YES/NO`)                   |
| `ONEAPP_VNF_DHCP4_MAC2IP_MACPREFIX` | `02:00`  | 2-bytes OpenNebula MAC prefix for MAC-to-IP translation           |
|                                     |          |                                                                   |
| `ONEAPP_VNF_DHCP4_ETHx`             | none     | Custom interface subnet/pool range (`<CIDR>:<start IP>-<end IP>`) |
| `ONEAPP_VNF_DHCP4_ETHx_DNS`         | none     | Custom interface pool DNS (`<IP> ...`)                            |
| `ONEAPP_VNF_DHCP4_ETHx_GATEWAY`     | none     | Custom interface pool gateway (`<IP> ...`)                        |
| `ONEAPP_VNF_DHCP4_ETHx_MTU`         | none     | Custom interface pool MTU option (`integer`)                      |

This feature implements [OpenNebula-compatible](https://github.com/OpenNebula/addon-kea-hook-onelease4) DHCP server.

```dosini
CONTEXT = [
  ...
  ONEAPP_VROUTER_ETH1_VIP0 = "172.20.0.123",
  ...
  ONEAPP_VNF_DHCP4_ENABLED    = "YES",
  ONEAPP_VNF_DHCP4_INTERFACES = "eth1",
  ONEAPP_VNF_DHCP4_DNS        = "172.20.0.123",
  ONEAPP_VNF_DHCP4_GATEWAY    = "172.20.0.123",
  ONEAPP_VNF_DHCP4_ETH1       = "172.20.0.0/24:172.20.0.200-172.20.0.250", # define a custom DHCP range
  ...
]
```

> [!NOTE]
> The MAC address for particular NIC is constructed as a concatenation of `02:00` (default) prefix followed by hexadecimal representation of the allocated IPv4 address `01:02:03:04` (e.g., for `1.2.3.4`). The assigned MAC address **must** match `ONEAPP_VNF_DHCP4_MAC2IP_MACPREFIX`, otherwise **no** IPv4 address will be assigned.

## Running inside OneFlow

The VR image can be also deployed as a normal VM or even inside an OneFlow service.

> [!NOTE]
> When running as a VM, variables `ONEAPP_VNF_KEEPALIVED_VRID` or `ONEAPP_VNF_KEEPALIVED_ETHx_VRID` **must** be provided manually.

> [!NOTE]
> When running inside OneFlow, both **dynamic** HAProxy / LVS features source their config from OneFlow (via OneGate) instead. In such case (unlike the VR mode), there is **no** requirement of setting `CONTEXT = [ ..., BACKEND = "YES", ... ]` for each backend VM.
