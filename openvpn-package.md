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

## **Openvpn**
To Enable service type:

`nvram set openvpn_enable=1`

Then restart daemon typing:

`rc openvpn restart`

To Disable service type:

`nvram set openvpn_enable=0`

`rc openvpn stop`

## **Advanced Configurations**

### **TAP mode service Port**

### **TUN mode service Port**

### **Access Type**

### **Cipher Algorithm**

### **Digest Algorithm**

### **Show Config files**

### **Personal Server Options**

### **Personal Server Options List**

### **Personal Client Options**

### **Personal Client Options List**