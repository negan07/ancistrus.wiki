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
If enabled it is run post `rc usb_service` execution.
 
To Enable service type:

`nvram set smartd_enable=1`

Then restart daemon typing:

`rc smontools start`

To Disable service type:

`nvram set smartd_enable=0`

`rc smontools stop`

(**GUI Tick/Untick: _Turn S.M.A.R.T. Daemon On_ then Click: _Apply_**).

Man page:
[https://www.smartmontools.org/browser/trunk/smartmontools/smartd.8.in](https://www.smartmontools.org/browser/trunk/smartmontools/smartd.8.in)

### **smartd.conf**
The config file includes many settings: for a further knowledge read the [**man page tutorial**](https://linux.die.net/man/5/smartd.conf) .

Config file is located & stored in `/usr/etc/smartd.conf` .

To make modifications, `vi /usr/etc/smartd.conf` then save it and reload ssh with: `rc_smontools start` .

**GUI Click: _Modify S.M.A.R.T. Daemon Config_ , edit text then Click: _Save_ then Click: _Apply_** .

The config file won't be mantained after package removal/upgrade and after firmware upgrade too.

### **Smartctl**
Show health infos about storage devices like exercise temperature, hours of usage, damaged blocks, and more.

List of some common commands. 

Note: commands used for `/dev/sda` device can be used for `/dev/sdb` too.

`smartctl -?` - help usage.

`smartctl -a /dev/sda` - show S.M.A.R.T. data.

`smartctl -H /dev/sda` - quick test.

`smartctl --test=short /dev/sda` - short data test.

`smartctl --test=long /dev/sda` - long data test.

`smartctl -l selftest /dev/sda` - show test progresses and results.

`smartctl -X` /dev/sda - abort current test.

Man page:
[https://www.smartmontools.org/browser/trunk/smartmontools/smartctl.8.in](https://www.smartmontools.org/browser/trunk/smartmontools/smartctl.8.in)

**GUI**

**Select the Device to Test and choose one of the test command then Click: _Run Test_ .**

**To show Test progresses and results Click: _Show Test_ .**

**To abort running Test Click: _Abort Test_ .**

### **Update Devices Database**
Devices database is located & stored in `/usr/etc/drivedb.h` .

Type: `rc_smontools updatedb` to renew/regenerate the devices database (**GUI Click: _Update Database_**).