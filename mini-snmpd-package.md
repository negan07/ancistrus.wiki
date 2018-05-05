`opkg update && opkg install mini-snmpd`

Dependencies: `ancistrus-core`

Binaries included: `mini_snmpd`

GUI section: `General`

Usage: `rc_snmp < start restart startforced restartforced stop fwup remoteup fwdown remotedown > (<debug>)`

## **Nvram variables:**

`minisnmpd_enable = 0|1 (0)`

`minisnmpd_port (161)`

`minisnmpd_prot = udp|tcp (udp)`

`minisnmpd_remote_enable = 0|1 (0)`

`minisnmpd_remote_port = 1-65534 (161)`

`minisnmpd_remote_prot = udp|tcp (udp)`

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

Then restart daemon typing:

`rc snmp start`

To Disable service type:

`nvram set minisnmpd_enable=0`

`rc snmp stop`

## **Connection Protocol**
Select connection protocol typing:

`nvram set minisnmpd_prot=<udp|tcp>`

Then restart daemon typing:

`rc snmp start`

## **Connection Port**
Select connection port typing:

`nvram set minisnmpd_port=<1 - 65534>`

Then restart daemon typing:

`rc snmp start`

## **Community**
Select community typing:

`nvram set minisnmpd_community=<name>`

Then restart daemon typing:

`rc snmp start`

## **Description**
Write a description typing:

`nvram set minisnmpd_description=<description>`

Then restart daemon typing:

`rc snmp start`

## **Vendor**
Setup the Vendor code typing:

`nvram set minisnmpd_vendor=<vendorcode>`

Then restart daemon typing:

`rc snmp start`

## **Location**
Write the location typing:
`nvram set minisnmpd_location=<locationname>`

Then restart daemon typing:

`rc snmp start`

## **Contact**
Write contact informations (email) typing:

`nvram set minisnmpd_contact=<emailcontact>`

Then restart daemon typing:

`rc snmp start`

## **Activate Remote Access**
Activate snmp remote access typing:

`nvram set minisnmpd_remote_enable=1`


Then restart daemon typing:

`rc snmp start`