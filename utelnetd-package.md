`opkg update && opkg install utelnetd`

Dependencies: `ancistrus-core`

Binaries included: `utelnetd`

Usage: `rc_debug_mode < start restart startforced restartforced stop >`

## **Nvram variables:**

`telnet_enable = 0|1 (0)`

## **Tested clients**

Unix: `telnet` (all)

Windows: `putty 0.70`, `microsoft telnet`, ...

IOS: `Termius`, `Iterminal` .

# **Usage**

This is the utelnetd daemon used to establish console connection to the router: it substitutes the useless `telnetenabled` originally run by `rc_debug_mode` service.

According to the router login settings the telnet connection **username** is always: **admin** while **password** is the same of web intf.

Utelnetd is activated as default setting.

To deactivate it, type:

`nvram set telnet_enable=0`

`rc debug_mode stop`

To activate it type:

`nvram set telnet_enable=1`

`rc debug_mode start`

No remote access possible because the connection would be not encrypted and unsafe.