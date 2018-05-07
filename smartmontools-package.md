`opkg update && opkg install smartmontools`

Dependencies: `none`

Binaries included: `smartctl, smartd`

Config files: `/usr/etc/smartd.conf`

Database: `smart_drivedb.h`

GUI section: `Storage`

Usage: `rc_smontools < start restart startforced restartforced stop updatedb > (<debug>)`

## **Nvram variables:**
`smartd_enable = 0|1 (0)`

## **Docs:** 
[https://www.smartmontools.org/](https://www.smartmontools.org/)

## **Hdd storage reliability & Health Test**
With this package it's possibile to test the hdd storage devices connected through the 2 router's usb 3.0 ports.

As default, the devices are named `/dev/sda` or `/dev/sdb` as well.

### **Smartd**
To Enable service type:

`nvram set smartd_enable=1`

Then restart daemon typing:

`rc smontools start`

To Disable service type:

`nvram set smartd_enable=0`

`rc smontools stop`

Man page:
[https://www.smartmontools.org/browser/trunk/smartmontools/smartd.8.in](https://www.smartmontools.org/browser/trunk/smartmontools/smartd.8.in)

### **Smartctl**
Show health infos about your hdd like exercise temperature, hour of usage, damaged blocks, and more.

List of some common commands. 

Note: commands used for `sda` device can be used for `sdb` too.

`smartctl -?` - help usage.

`smartctl -a /dev/sda` - show S.M.A.R.T. data.

`smartctl -H /dev/sda` - quick test.

`smartctl --test=short /dev/sda` - short data test.

`smartctl --test=long /dev/sda` - long data test.

`smartctl -l selftest /dev/sda` - show test progresses and results.

`smartctl -X` - abort current test.

Man page:
[https://www.smartmontools.org/browser/trunk/smartmontools/smartctl.8.in](https://www.smartmontools.org/browser/trunk/smartmontools/smartctl.8.in)