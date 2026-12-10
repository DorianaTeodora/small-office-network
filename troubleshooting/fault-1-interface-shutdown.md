# Fault 1 – Router interface shut down: clients get no IP address

## Ticket

> "My PC has no network. I can't open anything."
> – User at PC0

## Symptom

- `ipconfig /renew` on PC0 returns **DHCP request failed**.
- `ipconfig` shows an **APIPA address** (169.254.x.x), mask 255.255.0.0 and **no default gateway** (0.0.0.0).
- The link between the router and the switch is **red** in the topology.

![Symptom – ipconfig](../images/fault1-02-symptom-ipconfig.png)

## Diagnosis

**1. Check the PC's IP configuration**

```
C:\> ipconfig /renew
DHCP request failed.

C:\> ipconfig
Autoconfiguration IPv4 Address..: 169.254.131.26
Subnet Mask.....................: 255.255.0.0
Default Gateway.................: 0.0.0.0
```

A 169.254.x.x address means the PC found **no DHCP server**. The problem is between the PC and the DHCP server, not in the browser or the website.

**2. Test connectivity**

```
C:\> ping 192.168.10.1     → fails (gateway not reachable)
C:\> ping 192.168.10.50    → fails
```

The printer ping also fails, even though the printer is on the same switch. PC0 (169.254.x.x) and the printer (192.168.10.x) are now in **different networks**, and PC0 has no gateway.

**3. Check the router interface**

```
R-Office# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.10.1    YES manual administratively down down
```

![Diagnosis – show ip interface brief](../images/fault1-03-diagnosis.png)

## Cause

The router's LAN interface **Gi0/0** was disabled with the `shutdown` command.
The router is also the DHCP server, so the clients' DHCP requests never reach it.

**"administratively down"** = an administrator switched the port off on purpose.
(Plain **"down"** would point to a physical problem, such as an unplugged or broken cable.)

![Cause – shutdown](../images/fault1-01-shutdown.png)

## Fix

```
R-Office> enable
R-Office# configure terminal
R-Office(config)# interface g0/0
R-Office(config-if)# no shutdown
R-Office(config-if)# end
R-Office# write memory
```

Then on the PC:

```
C:\> ipconfig /renew
```

## Verification

- `show ip interface brief` → Gi0/0 is **up / up**
- PC0 receives an IP from the DHCP pool (192.168.10.101) with gateway 192.168.10.1
- `ping 192.168.10.1` succeeds (4/4 replies, 0% loss)

![Fixed](../images/fault1-04-fixed.png)

## Lessons learned

- **169.254.x.x on a client = DHCP is not working.** Check the path to the DHCP server first.
- `show ip interface brief` is the fastest way to see the state of all router ports.
- `shutdown` does not delete the IP configuration; `no shutdown` brings the port back.
- Always check the prompt (`>`, `#`, `(config)#`) before typing a command.
