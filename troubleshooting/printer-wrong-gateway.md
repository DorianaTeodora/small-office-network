# Printer with Wrong Default Gateway

## Symptom
Users in one network can print, but users in another network cannot. A `ping` from PC2 (`192.168.20.x`) to the printer (`192.168.10.50`) fails, while the same `ping` from PC0 (`192.168.10.x`) works. The printer is switched on and its link is up.

## Diagnosis
**1. Normal state.** PC2 is in a separate network (`192.168.20.0/24`) and reaches the printer through the router. `ping 192.168.10.50` works. TTL 127 shows that the packet passed one router.

![ping from PC2 in the normal state](../images/printer-gateway-ok.png)

*Figure 1: Normal state. PC2 reaches the printer (TTL 127 = one router hop).*

**2. Check the printer configuration** (`Config > Settings`). The default gateway is `192.168.10.254`, but the router is `192.168.10.1`.

![printer with the wrong gateway](../images/printer-gateway-config-error.png)

*Figure 2: The printer has the wrong default gateway 192.168.10.254.*

**3. Test from both networks.** From PC2 the ping fails. From PC0 (same network as the printer) the ping works.

![ping from PC2 fails](../images/printer-gateway-ping-error.png)

*Figure 3: PC2 (other network): `ping 192.168.10.50` times out.*

![ping from PC0 works](../images/printer-gateway-pc0-ok.png)

*Figure 4: PC0 (same network): `ping 192.168.10.50` works (TTL 128, no router).*

## Cause
The default gateway on the printer was entered wrongly. A device only uses its gateway to answer devices in other networks. PC2's request reaches the printer through the router, but the printer sends its answer to the non-existing gateway `192.168.10.254`, so the answer is lost. PC0 is in the same network, so the printer answers it directly, without a gateway.

Rule: a wrong gateway does not break communication inside the own network, only communication with other networks.

## Fix
1. Open the printer configuration (`Config > GLOBAL > Settings`).
2. Set the default gateway to the router address `192.168.10.1`.
3. Test again from the other network with `ping 192.168.10.50`.

![ping from PC2 after the fix](../images/printer-gateway-fixed-ok.png)

*Figure 5: After the fix, PC2 reaches the printer again (TTL 127).*
