`opkg update && opkg install mini-snmpd`

`opkg update && opkg install openssh`

Dependencies: `ancistrus-core`

Binaries included: `mini_snmpd`

GUI section: `General`

Usage: `rc_snmp < start restart startforced restartforced stop fwup remoteup fwdown remotedown > (<debug>)`

## **Nvram variables:**

`minisnmpd_enable = 0|1 (0)`

`minisnmpd_remote_enable = 0|1 (0)`

`minisnmpd_remote_port = 1-65534 (?)`

## **Tested clients**

Unix: `net-snmp`

Windows: `net-snmp` .

## **Docs:**

[**MINI-SNMPD**](http://troglobit.com/projects/mini-snmpd/)

## **mini_snmpd**