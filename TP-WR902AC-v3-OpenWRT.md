## reset
* after successful boot, push reset for min. 10s
* connect via LAN/WAN and open 192.168.1.1
* reset root password

## set up dynamic DNS (DDNS)
* install luci-app-ddns

## set up multi WAN
* install luci-app-mwan3

## set up E3372h
* [doku](https://gist.github.com/bjoern-r/1345e8a17f4acf41006330e688af1441)
* install kmod-usb-net-cdc-ether
* install usb-modeswitch
* create network instance with DHCP (can be accessed via 192.168.8.1 afterwards)

