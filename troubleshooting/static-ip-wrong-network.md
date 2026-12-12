# PC with Static IP in the Wrong Network

## Symptom
A user reports that a PC (PC0) cannot reach the network. The PC cannot reach the router (`192.168.10.1`) or the printer, although the cable is connected and the link is up.

## Diagnosis
**1. Normal state.** Before the fault, PC0 gets its configuration from the router by DHCP: address `192.168.10.101`, gateway `192.168.10.1`, and `ping 192.168.10.1` works.

![ipconfig and ping in the normal state](../images/static-ip-ok.png)

*Figure 1: Normal state. PC0 has an address in the range 192.168.10.x and reaches the router.*

**2. Check the configuration** with `ipconfig /all`. PC0 shows the address `192.168.1.20`, the mask `255.255.255.0` and the default gateway `192.168.10.1`. The address and the gateway are in different networks.

**3. Test the gateway** with `ping 192.168.10.1`. The result is "Request timed out" (100% packet loss).

![ipconfig and ping with the fault](../images/static-ip-error.png)

*Figure 2: The PC has the address 192.168.1.20 and cannot reach the gateway 192.168.10.1.*

Note: The line "DHCP Servers" still shows the router because it is the last value received. The configuration is static now.

## Cause
The IP address was entered manually and belongs to the wrong network (`192.168.1.0/24` instead of `192.168.10.0/24`). With the mask `255.255.255.0`, the PC treats only `192.168.1.x` as its own network. The gateway `192.168.10.1` is not in that network, so the PC cannot reach it.

Rule: the IP address, the subnet mask and the default gateway must belong to the same network.

## Fix
1. Open the IP configuration of the PC.
2. Switch from **Static** to **DHCP**, so that the router assigns a correct address. (Alternatively, enter a manual address in the range `192.168.10.x`.)
3. Check with `ipconfig /all` that the address is in the range `192.168.10.x` and the gateway is `192.168.10.1`.
4. Test with `ping 192.168.10.1`.

![ipconfig and ping after the fix](../images/static-ip-fixed-ok.png)

*Figure 3: After the fix, PC0 has the address 192.168.10.101 and reaches the router.*
