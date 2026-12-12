# Small Office Network – Cisco Packet Tracer Lab

A simple small-office network built in Cisco Packet Tracer.
The router works as the gateway and the DHCP server for all clients.
The lab is used to practise basic IT-Support troubleshooting.

## Topology

![Topology](images/topology.png)


## Devices and IP addresses

| Device    | Model | Port  | IP address            | Role                  |
|-----------|-------|-------|-----------------------|-----------------------|
| R-Office  | 2911  | Gi0/0 | 192.168.10.1 /24      | Gateway, DHCP server  |
| SW-Office | 2960  | –     | –                     | Access switch         |
| PC0       | PC    | Fa0   | DHCP (192.168.10.100+) | Client               |
| PC1       | PC    | Fa0   | DHCP (192.168.10.100+) | Client               |
| Printer0  | Printer | Fa0 | 192.168.10.50 (static) | Network printer      |

## DHCP settings

- Network: 192.168.10.0/24
- Default gateway: 192.168.10.1
- DNS server: 8.8.8.8
- Excluded range: 192.168.10.1 – 192.168.10.99 (reserved for gateway, printer and other static devices)

The full router configuration is in [configs/router-config.txt](configs/router-config.txt).

## Tests

| Test | Command | Expected result |
|------|---------|-----------------|
| PC gets an IP address | `ipconfig` on PC0 | IP 192.168.10.100+, gateway 192.168.10.1 |
| Gateway is reachable | `ping 192.168.10.1` | Reply |
| Printer is reachable | `ping 192.168.10.50` | Reply |
| DHCP leases | `show ip dhcp binding` on router | PC0 and PC1 listed |

## Troubleshooting scenarios

| # | Fault | Status |
|---|-------|--------|
| 1 | [Router interface shut down – clients get no IP](troubleshooting/fault-1-interface-shutdown.md) | Done |
| 2 | [PC with static IP in the wrong network](troubleshooting/static-ip-wrong-network.md) | Done |
| 3 | [Printer with wrong default gateway](troubleshooting/printer-wrong-gateway.md) | Done |

Each scenario will be documented with: symptom, diagnosis (commands used), cause and fix.

## Skills shown

- Basic Cisco IOS configuration (interfaces, hostname, saving config)
- DHCP server configuration on a router
- Static vs. dynamic IP addressing
- Network testing with `ping`, `ipconfig` and `show` commands
- Structured troubleshooting (symptom → diagnosis → fix)
