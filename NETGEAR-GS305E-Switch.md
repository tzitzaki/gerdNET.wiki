# Networking
* figure out assigned DHCP IP: from OpenWRT `cat /tmp/dhcp.leases`

## set to static ip/netmask & custom hostname
* log into switch web UI
* hostname: NETGERD
* DHCP mode: disabled
  * IP addr: 10.161.0.2
  * netmask: 255.255.255.0
  * gateway: 10.161.0.1

## VLAN
* VLAN -> 802.1Q -> Advanced -> Enable
  * Configuration
    * add VLAN 10, 69
  * Membership
    * VLAN 1 (internal)
      1. U
      2. U
      3. not a member (Guest LAN port)
      4. not a member (Bullet M2)
      5. T (OpenWRT router, part of multiple VLAN)
    * VLAN 10 (WAN for Bullet M2)
      1. not a member
      2. not a member
      3. not a member
      4. T (only untagged if not specified in Bullet M2 Network -> VLAN, then should accept untagged packages)
      5. T (OpenWRT router)
    * VLAN 69 (Guest LAN)
      1. not a member
      2. not a member
      3. U (no trunk, client only)
      4. not a member
      5. T (OpenWRT router)
  * Port PVID (primary Virtual ID)
    1. 1
    2. 1
    3. 69
    4. 10
    5. 1