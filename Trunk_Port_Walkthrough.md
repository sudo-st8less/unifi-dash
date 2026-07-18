# Trunk Port Walkthrough: getting the data VLAN to a downstream switch

You reached this from **Chapter 1 of [WALKTHROUGH.md](WALKTHROUGH.md)**. You only
need it if the Pi hangs off a second, *downstream* switch — one that isn't your
core/distribution switch or the gateway. In that case the Pi's data VLAN has to
cross the switch-to-switch link to reach the switch the Pi sits on, and that link
has to be an 802.1Q trunk.

If the Pi plugs straight into your core/distribution switch or the gateway, you
don't need any of this — go back to WALKTHROUGH.md and continue.

This sets up two things:

1. An empty **parking VLAN (VLAN 999)**, with no gateway, no DHCP, and no hosts,
   to serve as the trunk's untagged native so no real data VLAN ever rides
   untagged.
2. The **802.1Q trunk** that carries the Pi's data VLAN (and any others) between
   the switches, with native VLAN 999.

**The native VLAN (999) must match on BOTH ends of the trunk.** A native-VLAN
mismatch silently drops traffic, and with CDP/LLDP off you get no warning.

Placeholders (same as WALKTHROUGH.md): **VLAN 2** is the data VLAN the Pi lives
on, **VLAN 999** is the empty parking VLAN, and **VLAN 4** is a second VLAN this
build happens to carry across the same trunk (drop it if you don't have one).
Both paths below are shown for a UniFi switch (USW) and a Cisco Catalyst;
interface names and hostnames are placeholders — substitute your own.

## Build the parking VLAN and the inter-switch trunk

### On a UniFi switch (USW)

In the UniFi Network app:

- **Create the parking VLAN:** Settings → Networks → New → **VLAN 999** as a
  **VLAN-only** network (no gateway IP, DHCP = None). It must show a blank subnet
  and DHCP range. Keep it empty forever: no devices, no DHCP.
- **Build the trunk:** open the uplink port to the other switch, set **Native
  VLAN/Network = VLAN 999** and **Tagged VLAN Management = Custom**, then add the
  data VLAN (VLAN 2) and any others that must cross (this build also carries
  VLAN 4). → native 999, tagged 2/4.
- Set the **same native (999)** on the matching port at the far end.

### On a Cisco (Catalyst)

```
conf term

vlan 999
 name NATIVE-UNUSED
exit
```

Uplink trunk to the other switch: native 999, carry only 2 and 4:

```
int Gi0/X
 sw trunk native vlan 999
 sw trunk allowed vlan 2,4
 sw mode trunk
 ip dhcp snooping trust
 ip arp inspection trust
exit

end
write memory
```

Verify the trunk:
(native should read 999, allowed 2,4)

```
show int Gi0/X trunk
```

## Verify, then head back

Because the trunk now carries live VLANs, confirm your **other** hosts on those
trunked VLANs still have connectivity before you move on: a native-VLAN mismatch
drops traffic silently. (A quick ping to a known host on each trunked VLAN is
enough.)

Once that's clean, **return to [WALKTHROUGH.md](WALKTHROUGH.md) and continue at
"1.3 Verify before moving on."** That step confirms the Pi itself pulls a VLAN 2
address and reaches the controller across the trunk you just built.
