# OpenWRT
## flash / debrick
https://openwrt.org/toh/tp-link/tl-wr902ac_v3

https://openwrt.org/toh/hwdata/gl.inet/gl.inet_gl-mt1300

## reset
* after successful boot, push reset for min. 10s
* connect cable via LAN/WAN and open 192.168.1.1
* reset root password
* update all packages
  * ```
       opkg update
       opkg list-upgradable | cut -f 1 -d ' ' | xargs opkg upgrade
    ```

# network 

## DHCP and DNS
* IPv4
  * 5.9.164.112 (digitalcourage.de)
  * 146.255.56.98 (applied-privacy.net)
  * 8.8.8.8 / 8.8.4.4 (google)
  * 1.1.1.1 / 1.0.0.1 (cloudfare)
* IPv6
  * 2a01:4f8:251:554::2 (digitalcourage.de)
  * 2a02:1b8:10:234::2 (applied-privacy.net)
  * 2001:4860:4860::8888 / 2001:4860:4860::8844 (google)
  * 2606:4700:4700::1111 / 2606:4700:4700::1001 (cloudfare)

## interfaces

### (re)configure lan interface
* General Settings
  * static IP: 10.161.0.1
  * subnet: 255.255.255.0
* Physical Settings
  * bridge over WiFis & eth0.1

### configure vLANs
* Network -> Switch ([good](https://openwrt.org/docs/guide-user/network/vlan/switch_configuration) [read](https://openwrt.org/docs/guide-user/network/vlan/managed_switch))
  * CPU should always be tagged? Port should be tagged if it is in multiple VLAN.
  * 1: CPU tagged , Port (LAN) tagged
  * 10: CPU tagged, LAN tagged
  * 69: CPU tagged, LAN tagged

### set up ethernet port (interface) for ubiquiti Bullet M2 HP
* General Settings
  * name: **bullet**
  * static IP: 10.161.1.1
  * subnet: 255.255.255.0
  * gateway: 10.161.1.2
* Physical Settings: **eth0.10**
* Advanced Settings:
  * Use gateway metric: 10
* Firewall Settings:
  * assign to **wan** zone

### set up Huawei E3372h USB-LTE dongle interface
* [doku](https://gist.github.com/bjoern-r/1345e8a17f4acf41006330e688af1441)
  * install kmod-usb-net-cdc-ether
  * install usb-modeswitch
* create network instance **lte** (physical: eth1) with DHCP (USB stick can be accessed via 192.168.8.1 afterwards)
  * Advanced Settings -> Use Gateway metric: 20
  * Firewall Settings -> assign to **wan**

## set up multi WAN
* install luci-app-mwan3

### Network -> Load Balancing
* Interfaces (delete everything present)
  * create two new interfaces with names of different WAN-adapter (e.g. **bullet** & **lte**)
  * enter addresses to ping to decide whether the interface is online, e.g. 8.8.8.8 / 8.8.4.4
  * assign the previously defined metrics (10/20)
* Members (delete everything present)
  * create two new members with the adapter names (e.g. **bullet_member** & **lte_member**)
  * metric defines the priority (smaller = higher priority, e.g. bullet_member **1** & lte_member **2**)
  * weight defines the desired load bancing for equal weight (set to **1** for 100%)
* Policies (delete everything present)
  * create new policy, e.g. **always_online** & assign members, last resort: unreachable (reject)
* Rules
  * assign newly created policy to the present rules

## set up dynamic DNS (DDNS)
* install luci-app-ddns

### Services -> Dynamic DNS -> basic settings
* lookup hostname: desired domain
* change to provider (e.g. namecheap)
* domain: desired domain (no subdomain here)
* username: @ (or subdomain)
* password: DynDNS password from namecheap.com -> advanced DNS -> DynDNS code

### Services -> Dynamic DNS -> advanced settings
* IP address source [IPv4]: URL
* URL to detect [IPv4]: http://checkip.dyndns.com
* Event Network [IPv4]: **lan** (do not use single WAN interface as it might be down, see [multi WAN](https://github.com/tzitzaki/gerdNET/wiki/TP-WR902AC-v3-OpenWRT#set-up-multi-wan)) 

## assign static IPs
* Network -> DHCP and DNS -> Static Leases

## Guest WiFi ([loosely](https://openwrt.org/docs/guide-user/network/wifi/guestwifi/start) [followed](https://openwrt.org/docs/guide-user/network/wifi/guestwifi/guestwifi_dumbap))
* Network - > Wireless -> Add
  * AP (ESSID, security), Network: **guest** (create)
* Network -> Interfaces > Edit **GUEST**
  * General Settings
    * switch protocol: static IP (192.168.178.1/24)
    * DNS server: 8.8.8.8, 8.8.4.4, 1.1.1.1, 1.0.0.1
  * DHCP Server: enable
  * Firewall
    * **guest** (create)
  * Physical Settings
    * bridge interfaces: eth0.69 + radio0.network2
* Network -> Firewall -> Edit **guest** zone
  * Input: reject, Output: accept, Forwarding: reject
  * **enable** Masquerading
  * Allow forward to destination zones: **wan**
* Network -> Firewall -> Traffic Rules (add three:)
  * GUEST DHCP
    * General Settings
      * Protocol: UDP
      * Source Zone: guest
      * Destination Zone: device input
      * Destination Port: 67-68
      * Action: accept
  * GUEST DNS
    * General Settings
      * Protocol: TCP & UDP
      * Source Zone: guest
      * Destination Zone: device input
      * Destination Port: 53
      * Action: accept
  * GUEST block LAN
    * General Settings
      * Protocol: any
      * Source Zone: guest
      * Destination Zone: lan
      * Action: reject

## assign buttons / slider see [docu](https://openwrt.org/docs/guide-user/hardware/hardware.button)
* install [slide-switch](https://github.com/jefferyto/openwrt-slide-switch)
* figure out wifi-interface: go to Wireless -> Overview -> edit Guest-Wifi -> change SSID -> Save (NOT apply) -> click on top right 'unsaved changes' to see the internal name (e.g. **wifinet2**)
  * create a file in /etc/hotplug.d/button/ eg. 10-guestwifi
```
#/bin/sh
if [ "$BUTTON" = "mode-clear" ] ; then
  if [ "$ACTION" = "pressed" ] ; then
    logger "Disabling guest wifi"
    uci set 'wireless.wifinet2.disabled=1'
  elif [ "$ACTION" = "released" ] ; then
    logger "Enabling guest wifi"
    uci set 'wireless.wifinet2.disabled=0'
  else
    logger "Unknown action: $ACTION"
    exit 1
  fi
  wifi
fi
```
