`opkg update && opkg install mini-snmpd`

Dependencies: `ancistrus-core`

Binaries included: `mini_snmpd`

GUI section: `General`

Usage: `rc_snmp < start restart startforced restartforced stop fwup remoteup fwdown remotedown > (<debug>)`

## **Nvram variables:**

`minisnmpd_enable = 0|1 (0)`

`minisnmpd_port` (161)

`minisnmpd_prot = udp|tcp` (udp)

`minisnmpd_remote_enable = 0|1 (0)`

`minisnmpd_remote_port = 1-65534 (161)`

`minisnmpd_remote_prot = udp|tcp` (udp)

`minisnmpd_description (router)`

`minisnmpd_vendor (.1.3.6.1.4.1)`

`minisnmpd_location (here)`

`minisnmpd_contact (void)`

`minisnmpd_community = public|private (public)`

## **Tested clients**

Unix: `net-snmp`

Windows: `net-snmp` .

## **Docs:**

[**MINI-SNMPD**](http://troglobit.com/projects/mini-snmpd/)

## **mini_snmpd**
To Enable service type:

`nvram set minisnmpd_enable=1`

`rc snmp start`

To Disable service type:

`nvram set minisnmpd_enable=0`

`rc snmp stop`

