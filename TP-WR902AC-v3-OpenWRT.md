## reset
* after successful boot, push reset for min. 10s
* connect cable via LAN/WAN and open 192.168.1.1
* reset root password

## (re)configure lan interface
* General Settings
  * static IP: 10.161.0.1
  * subnet: 255.255.255.0
* Physical Settings
  * span over both wifi: bridge

## set up ethernet port (interface) for ubiquiti Bullet M2 HP
* General Settings
  * name: **bullet**
  * static IP: 10.161.1.1
  * subnet: 255.255.255.0
  * gateway: 10.161.1.2
* Physical Settings: **eth0.1**
* Advanced Settings:
  * Use gateway metric: 10
* Firewall Settings:
  * assign to **wan** zone

## set up Huawei E3372h USB-LTE dongle
* [doku](https://gist.github.com/bjoern-r/1345e8a17f4acf41006330e688af1441)
  * install kmod-usb-net-cdc-ether
  * install usb-modeswitch
* create network instance **lte** (physical: eth1) with DHCP (can be accessed via 192.168.8.1 afterwards)
  * Advanced Settings -> Use Gateway metric: 20
  * Firewall Settings -> assign to **wan**

## set up multi WAN
* install luci-app-mwan3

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
* Event Network [IPv4]: lan (do not use single WAN interface as it might be down, see multi WAN) 



