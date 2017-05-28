# Smartmontools

`opkg update && opkg install smartmontools`

[https://www.smartmontools.org/](https://www.smartmontools.org/)

## Hdd storage reliability & health test

With this package you can test the hdd storage devices connected through the 2 router's usb 3.0 ports.

As default, the devices are named `/dev/sda` or `/dev/sdb` as well.

### Smartctl

Show health infos about your hdd like exercise temperature, hour of usage, damaged blocks, and more.

List of some common commands.

`smartctl -?` - help usage.

`smartctl -a /dev/sda`

`smartctl -a /dev/sdb` - show S.M.A.R.T. data.


`smartctl -H /dev/sda`

`smartctl -H /dev/sdb` - quick test.

`smartctl --test=short /dev/sda`

`smartctl --test=short /dev/sdb` - short data test.


`smartctl --test=long /dev/sda`

`smartctl --test=long /dev/sdb` - long data test.

`smartctl -l selftest /dev/sda`

`smartctl -l selftest /dev/sdb` - show test progresses and results.

`smartctl -X` - abort current test.

Man page:
[https://www.smartmontools.org/browser/trunk/smartmontools/smartctl.8.in](https://www.smartmontools.org/browser/trunk/smartmontools/smartctl.8.in)

