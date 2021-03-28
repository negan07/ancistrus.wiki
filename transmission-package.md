`opkg update && opkg install transmission`

Dependencies: `zlib, libiconv, libevent, ancistrus-core` ( >= **1.6.0** )

Binaries included: `transmission`

Config files: `/usr/transmission/settings.json` (copied into usb shared device `/mnt/shares/U|T|R|S/.Transmission/` config dir at first run or on settings reset only)

GUI section: `Storage`

Web Server: `default` included (no `QT`, no `GTK`)

## **Docs:** 
[**TRANSMISSION**](https://transmissionbt.com/)

[**TRANSMISSION Wiki**](https://github.com/transmission/transmission/wiki)

## **Usage**:

    rc_transmission < start restart startforced restartforced reloadconf stop fwup fwdown showlog clearlog reset > (<debug>)

**rc_transmission start|restart** - Stop, create environmental vars, dirs & files and start **transmission-daemon** if enabled. 

**rc_transmission startforced|restartforced** - Stop and start transmission anyway without checking `transmission_enable` nvram setting.

**rc_transmission reloadconf** - Used to reload `settings.json` config file (after making modifications) while running `transmission-daemon`.

**rc_transmission stop** - Stop `transmission-daemon`.

**rc_transmission fwup** - (Re)create peer port (tcp/udp) forward & inbound firewall nat rules.

**rc_transmission fwdown** - Delete peer port (tcp/udp) forward & inbound firewall nat rules.

**rc_transmission showlog** - Show transmission log events file.

**rc_transmission clearlog** - Clear transmission log events file.

**rc_transmission reset** - Stop `transmission-daemon` & restore the default nvram variables & settings.

### **Debug**
**rc_transmission start debug**

Run **transmission-daemon** in foreground mode showing all pedantic messages on console screen for debug purpose usage. Press _Ctrl+C_ to terminate.

### **Web GUI Buttons**
Click `Cancel` to discard changes.

Click `Reset` to stop daemon & restore the default settings (`rc transmission reset`).

Click `Open GUI` to open the main transmission webpage GUI server used to add/remove torrents, setup bandwidths, stats, peers connected and so on.

Click `Show Log` to show transmission log events file (`rc transmission showlog`).

Click `Delete Log` to clear transmission log events file (`rc transmission clearlog`).

Click `Apply` to save settings, apply changes & restart `transmission-daemon`. (`rc transmission start`)

## **Nvram variables:**
`transmission_enable = 0|1 (0)`

`transmission_nocert 0|1 (0)`

`transmission_rpc_port = <1-65534> (9091)`

`transmission_volumedir = (/mnt/shares/U|T|R|S)`

`transmission_dldir = (/mnt/shares/U|T|R|S/Download)`

`transmission_incdldir_enable = 0|1 (0)`

`transmission_watchdir_enable = 0|1 (0)`

