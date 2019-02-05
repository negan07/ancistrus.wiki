`opkg update && opkg install openvpn`

Dependencies: `ancistrus-core`

Binaries included: `openvpn`

KO modules included: `tun.ko`

GUI section: `Management`

Usage: `rc openvpn < start restart stop >`

## **Nvram variables:**
`openvpn_enable = 0|1 (0)`

`openvpn_type = 0|1|2 (0)`

`openvpn_protocol = udp|tcp (udp)`

`openvpn_port = 1-65534 (12974)`

`openvpn_tun_protocol = udp|tcp (udp)`

`openvpn_tun_port = 1-65534 (12973)`

`openvpn_cipher = <various> (AES-256-CBC)`

`openvpn_auth = <various> (sha256)`

`openvpn_server_opt = <various> (void)`

`openvpn_client_opt = <various> (void)`

## **Docs:**
[**OPENVPN ONLINE QUICK DOCS**](http://openvpn.net/index.php/open-source/documentation/howto.html#quick)

## **Web GUI**
The `openvpn.htm` web GUI page is an extension of the original `openvpn.html` adding some security and flexibility choice options.

## **Web GUI Buttons**
Press `Cancel` to discard changes.

Press `Show Log` to show detailed openvpn service log.

Press `Delete Log` to delete openvpn service log.

Press `Apply` to save settings, restart service & apply changes.

## **Openvpn**
To Enable service type:

`nvram set openvpn_enable=1`

Then restart openvpn service typing:

`rc openvpn restart`

To Disable service type:

`nvram set openvpn_enable=0`

`rc openvpn stop`

## **Advanced Configurations**
Here's possible to setup some advanced settings: these settings are not mandatory and the defaults should match the common purposes.

### **TAP mode service Port**
Select the port and the protocol for TAP driver VPN connection typing:

`nvram set openvpn_protocol=<udp|tcp>`

`nvram set openvpn_port=<1-65534>`

Make sure the port used is different from TUN port.

Restart openvpn service with: 

`rc openvpn restart`

**GUI**: select TAP port and protocol then press **Apply**

### **TUN mode service Port**
Select the port and the protocol for TUN driver VPN connection (smartphone) typing:

`nvram set openvpn_tun_protocol=<udp|tcp>`

`nvram set openvpn_tun_port=<1-65534>`

Make sure the port used is different from TAP port.

Restart openvpn service with: 

`rc openvpn restart`

**GUI**: select TUN port and protocol then press **Apply**

### **Access Type**
Here it's possible to select the clients connection mode: 

_All sites on the Internet & Home Network_ : if, for example, the clients have to bypass some geographic limitations when abroad. Note that in this mode the vpn clients will use the router wan connection increasing bandwidth overhead.

_Home Network only_ : if the clients need to connect to local network from outside only;

_Auto_ : in this mode the router will decide itself which one of the above modes to choose basing on some embedded algorithm;

Select the VPN connection access type typing:

`nvram set openvpn_type=<0|1|2>`

_0_ = Auto

_1_ = All sites on the Internet & Home Network

_2_ = Home Network only

Restart openvpn service with: 

`rc openvpn restart`

### **Cipher Algorithm**

### **Digest Algorithm**

### **Show Config files**

### **Personal Server Options**

### **Personal Server Options List**

### **Personal Client Options**

### **Personal Client Options List**